---
layout: post
title: "STM32WB55 Stop mode with second core"
date: 2026-10-10
description: "STM32WB55xxx"
---

In [this post](https://capng1.substack.com/p/low-power-modes-in-stm32), I went through the low power modes of the STM32WB55. This post is the follow-up, and it covers the part that confused me the most: how the two cores agree on entering Stop mode.

The STM32WB55 has two cores. The Cortex-M4 (CPU1) runs your application. The Cortex-M0+ (CPU2) runs the radio firmware, which only ST provides. The two talk through IPCC and share a single system clock. Each core handles its own low power mode, but entering Stop touches clock registers that both cores can reach. If they do it at the same moment, they can step on each other. ST’s answer is a pair of hardware semaphores, Sem3 and Sem4, and a fairly specific algorithm that CPU1 follows.

For this post I ran BLE firmware on CPU2 and a CubeMX-generated BLE test application on CPU1, using Stop 2. The main source is AN5289 and a few ST community answers. CPU2’s firmware is closed, so everything I say about its side is inferred from those sources. I’ll mark which parts are inference.

Each processor has near identical algorithm of entering low power mode, but entry of each core is asynchronous. So, going to low power mode with active CPU2 becomes trickier because when not handled properly, there may be clock race problem or improperly configured CPU2 application may constantly interrupt CPU1.

#### **Clock configuration of CPU2:**

The clock provided to CPU2 must always be 32 MHz. In the clock tree below, there is a CPU2 clock prescaler on the HCLK2 bus (AHB2 domain). Although that prescaler allows a division of 1, which would make supplying CPU2 with a 64 MHz clock possible, the bus itself is capped at 32 MHz. Also, the clock source of the RF block (in the APB3 domain) is connected directly to HSE, without allowing any division. The reason for this strict requirement is shown in the figure representing the RF system: the clock source of the radio PLL is an oscillator with a frequency of 32 MHz.

Any clock source may be configured for CPU2. CPU2 can execute its startup sequence until it reports the System ready event without an external HSE or LSE oscillator. But if the wireless stack (or any other stack using the RF) is used, HSE is required, since the clock to the radio PLL is provided by the external crystal oscillator. LSE can be used for wake-ups and lower power operation of the wireless stack.

Despite the 32 MHz requirement, the low power modes can lower the clock frequency or disable the clocks completely.

![](https://substackcdn.com/image/fetch/$s_!OT5h!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fb2361989-8573-4b0c-8446-9caf2c4e65d3_941x787.png)

![](https://substackcdn.com/image/fetch/$s_!J_rD!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F084e849a-902b-4d30-8940-e851b979932a_782x736.png)

Each CPU subsystem on the STM32WB has its own low power management and each one only takes care of its own low power mode ([ST community thread](https://community.st.com/stm32-mcus-wireless-35/how-to-enter-sleep-stop-mode-on-stm32wb-device-62526)). Once CPU2 is started, CPU1 has nothing to do to control CPU2’s low power mode. So we should imagine each CPU operating independently and going to low power mode on its own. A core should not switch the system clock to HSI while the other core is running, because CPU2 needs a 32 MHz clock.

Since CPU2 is more autonomous and handles its own power management, we can only modify CPU1’s part and control when it enters low power mode. Hence, the algorithm a programmer designs to enter low power mode on this MCU is focused entirely on CPU1’s access to the low power control blocks. The best-case scenario for the programmer is detecting that CPU2 is already in low power mode when CPU1 attempts to enter it.

### Fundamental truths

1. **Two CPU cores and one system clock:** A clock switch by either core changes the clock for both. CPU2 needs a 32 MHz clock while it runs. [this post](https://community.st.com/stm32-mcus-wireless-35/how-to-enter-sleep-stop-mode-on-stm32wb-device-62526/index1.html)

2. **Each core manages only its own low power mode:** Once CPU2 is started, CPU1 should never write CPU2’s power registers with the LL_C2 functions. The one exception is configuring CPU2’s power mode before it boots. [this post](https://community.st.com/stm32-mcus-wireless-35/how-to-enter-sleep-stop-mode-on-stm32wb-device-62526/index1.html)

3. **CStop vs Stop.** CStop is one core’s own stop state where the CPU is not running and its clock tree is gated. Stop applies to the whole system, when both cores are in CStop with no RF activity, and the system clock is off. [this post](https://community.st.com/stm32-mcus-wireless-35/how-to-enter-sleep-stop-mode-on-stm32wb-device-62526/index1.html)

4. **Semaphores are just conventions.** A hardware semaphore is just a flag. Nothing in hardware stops CPU1 from writing the clock registers without holding Sem3, and CPU2’s clock would change immediately.

5. **Entry and exit run in a critical section.**

6. **Sem3 should be polled for 500us and Sem4 does not have such requirement.**

   1. Sem3 is held for microseconds around RCC register accesses, and AN5289 limits CPU1 to 500 µs when there is RF activity.

   2. Sem4 can be held for the whole Stop period and is released by its owner on exit.

7. **Failure case.** If CPU2 never releases Sem3, CPU1 wakes up and spins in its exit.

8. **Enable HSI before entering stop mode.**

   1. The last core to go to sleep switches the system clock to HSI.

   2. The first core must leave it alone because the other core may still be running.

   3. ST says the HSI switch was mandatory on Cut 2.0, fixed in Cut 2.1, and kept for safety because validation was run with it. [this post](https://community.st.com/stm32-mcus-wireless-35/how-to-enter-sleep-stop-mode-on-stm32wb-device-62526/index1.html)

9. **Perspective.** Figures 6 and 7 of AN5289 are drawn from CPU1’s point of view. Anything about CPU2’s side is inference.

#### Hardware Semaphores

STOP mode configuration for both CPUs is done using hardware semaphores. Specifically, SEM3 (for RCC) and SEM4 (for STOP mode) semaphores are required for negotiating stop modes between two CPUs.

![](https://substackcdn.com/image/fetch/$s_!NFjS!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fc1839d92-61c5-495b-abd0-327c5bb6839a_1083x677.png)

#### **Semaphore 3**

Semaphore 3 controls access to the RCC registers that both cores can reach. Specifically these four:

1. **RCC_CR** (clock control register): its main purpose is to control which oscillators and PLLs are enabled. It also holds the clock-ready flags and the control of the Clock Security System (CSS).

2. **RCC_EXTCFGR** (extended clock recovery register): it holds C2HPRE, the CPU2 prescaler that sets HCLK2, and SHDHPRE, the shared prescaler for AHB4, flash and SRAM2. Once CPU2 has been started, only CPU2 can modify C2HPRE. If CPU2 is not started, CPU1 can modify it. To change C2HPRE after CPU2 has started, CPU1 must request it with the SHCI_C2_SetSystemClock() command.

3. **RCC_CFGR** (clock configuration register): it holds some of the prescalers, the system clock switch (SW), the switch status (SWS) and the STOPWUCK bit, which selects the clock used to wake up from stop modes.

4. **RCC_SMPSCR** (SMPS step-down converter control register): it controls the SMPS clock. It holds SMPSDIV (the prescaler) and SMPSSEL (the source). The Stop entry in AN5289 sets SMPSSEL to HSI, so it is part of the sequence.

Semaphore 3 is used for low power modes because these registers are in general, responsible for switching, recovering and scaling clocks and handling clocks is one of the most important parts of low power operation. While one CPU holds Sem3, the other CPU is not supposed to modify these registers. Sem3 is released as soon as the access is done, which lets the other CPU use the registers without being affected.

On Stop mode entry, Sem3 is taken to switch the system clock to HSI, which is pretty anticlimactic given the explanations above. That switch is a workaround for a silicon bug in Stop 2 mode on Cut 2.0. The bug was fixed in Cut 2.1, but ST kept the workaround because it does no harm and all its validation was run with it, so it recommends keeping it. Sem3 also covers restoring the clock (HSE/PLL) on exit, so it prevents either CPU from changing the system clock source while the other one is doing so. [this post](https://community.st.com/stm32-mcus-wireless-35/how-to-enter-sleep-stop-mode-on-stm32wb-device-62526/index1.html)

One important rule: CPU1 must not hold Sem3 for more than 500 µs during BLE RF activity, because CPU2 may be waiting for it. The Stop entry and exit routines run inside a critical section where interrupts are masked, so a semaphore free interrupt can’t be used. Instead the semaphore is polled, and the polling loops have no timeout. That is why whoever holds Sem3 has to be quick.

#### **Semaphore 4**

AN5289 only says that Sem4 handles a race on the system clock switch, when one CPU exits low power mode while the other is entering it. ST’s engineer describes the corner case: both CPUs run nearly the same algorithm, so if both check the other’s deep sleep bit at the same moment, neither would switch to HSI, even though both are heading into Stop. Sem4 is there to break that tie. [this post](https://community.st.com/stm32-mcus-wireless-35/how-to-enter-sleep-stop-mode-on-stm32wb-device-62526/index1.html)

Sem4 is used by each CPU to indicate that it has entered stop mode without enabling HSI. “Entered stop mode” can mean two things here- the CPU is fully in Stop or it is in the middle of waking up. If a CPU enters stop mode while the other CPU is active, it takes the semaphore. A CPU that enters later checks Sem4. If it is not available, it concludes that the other CPU is already in stop mode and did not switch to HSI. So it does that itself.

Each CPU releases the Sem4 it took when it exits stop mode.

#### **Algorithm to enter stop mode**

Before discussing the algorithms to enter and exit stop modes, it should be clear that the execution at both CPUs and its path, can be altered at any instant due to interrupts. So a stop mode exit can happen at any point in the flow chart below but each step accounts for this possibility. A CPU being in stop mode can mean that it is in the middle of stop mode or just about to exit it.

![](https://substackcdn.com/image/fetch/$s_!2OEi!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F691b4926-744c-4347-af4e-dbbc0107be71_870x792.png)

The stop mode implementation is described by the flow chart above. This algorithm is from CPU1’s perspective and it provides very little description of what CPU2 does on its side. Stop mode is entered from a critical section where maskable interrupts are disabled. It should be noted that the algorithm above revolves around deciding whether switching on HSI is feasible. This is described [here](https://community.st.com/stm32-mcus-wireless-35/how-to-enter-sleep-stop-mode-on-stm32wb-device-62526).

In the critical section, CPU1 polls semaphore 3. Semaphore 3 is used to control access to some of the RCC control register. In stop mode, clocks are required to be modified before entry and this semaphore is used to control each CPU’s access to those registers. Availability of semaphore 3 means clocks are modifiable for the stop mode entry of the CPU that took the semaphore. If semaphore 3 is available, CPU1 checks semaphore 4.

Whichever CPU enters stop mode last should make sure that HSI is enabled. Only the CPU entering last is required to enable HSI because enabling HSI from the CPU that entered first would change the clock of the other CPU.

Semaphore 4 is interesting. It is occupied by whichever CPU is already in stop mode but has not enabled HSI. At this point, semaphore 3 is occupied by CPU1. If CPU2 is already in stop mode before CPU1, CPU2 takes the semaphore, occupies it (and leaves HSI untouched), and releases it after it exits stop mode. If CPU1 detects that it is already occupied, it switches on HSI and executes its stop mode entry. Otherwise, there are two possibilities:

1. CPU2 has not entered stop mode from higher modes (C2DS bit is not set), or it has just exited from stop mode to higher modes. It does not have its clock initialized and must wait for CPU1 to release Sem3 to modify its clock.

2. CPU2 has entered stop mode (C2DS bit is set) just after CPU1 detected that semaphore 4 was not occupied.

In both cases, CPU1 takes semaphore 4. Case 1 means CPU1 should not modify clocks, so CPU1 takes the semaphore and executes its own stop mode process without enabling HSI. Case 2 means CPU2 is also in stop mode, but it has not switched on HSI because it made its entry into stop mode at nearly the same time as CPU1. So CPU1 releases the semaphore, starts the HSI clock and enters stop mode.

CPU2 may need to wake up after CPU1 polls Sem3 and before it polls Sem4 (or even after Sem4 is granted). In such a case, it cannot take semaphore 3 because it is already occupied. So if CPU2 is exiting stop mode, it has to wait for the semaphore to be free (at the end of the algorithm) and can wake only after that. CPU1 releases semaphore 3 just before entering its own stop mode (CStop). CPU2 can then take semaphore 3 and modify its clock for run mode.

#### **Algorithm to exit stop mode**

![](https://substackcdn.com/image/fetch/$s_!xs3U!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F49ba5f74-cadc-4cfd-8e2f-3867b62d71da_813x664.png)

Just like entry, exiting stop mode also happens inside a critical section. At entry, Sem4 is taken by the CPU that entered stop mode first, and exiting requires releasing it. If CPU1 took Sem4 at its stop mode entry, it releases it as the first step of exiting.

After releasing Sem4, the CPU needs to configure its clock. We already know that configuring clocks requires the clock control registers whose access is guarded by Sem3. So Sem3 has to be taken. CPU1 has already woken up at this point but it stays in this polling loop and cannot finish the exit until Sem3 is granted. If CPU2 keeps occupying Sem3, CPU1 stays stuck there forever.

After Sem3 is granted, CPU1 continues to modify its clock for stop mode exit. It checks the system clock switch status (SWS). If HSI is being used as the system clock, it configures the clock as required for its operation. While configuring, it must commit CPU2 to 32 MHz, which is critical for CPU2’s operation.

The “no” path means SWS does not report HSI, so the system clock is something else. HSI is the wake-up clock (when STOPWUCK is configured that way), and it is what everything runs on after waking up, even this flow chart. An active clock that is not HSI can only happen if CPU2 already exited stop mode before CPU1 and restored its own clock which would be HSE. In that case, any clock configuration CPU1 wants (if another clock is used instead of HSE) should be done after this exit process is complete. Completing the exit process requires releasing Sem3 and leaving the critical section.

#### Useful links

[Community discussion](https://community.st.com/stm32-mcus-wireless-35/how-to-enter-sleep-stop-mode-on-stm32wb-device-62526) - A very interesting discussion already cited above. Worth checking out if you haven’t read it.

[Communication discussion 2](https://community.st.com/stm32-mcus-wireless-35/is-it-possible-to-run-at-64-mhz-in-rf-application-stm32wb55-35469)

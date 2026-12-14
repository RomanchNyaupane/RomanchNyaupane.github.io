---
layout: post
title: "Low power modes in STM32WB55"
date: 2026-07-08
description: "(For STM32WB55REVx MCUs)"
---

STM32 provides a variety of power modes, each designed for a specific use case. The available power modes include:

1. Run mode

2. Sleep mode

3. Low-power Run mode

4. Low-power Sleep mode

5. Stop modes: Stop0, Stop1, and Stop2

6. Standby mode

7. Shutdown mode

In this article, I will explain each of these modes and the hardware components involved in implementing them.

## 1. Components Involved in Power Modes

Before discussing each power mode, it is helpful to understand the hardware components responsible for power management. These components work together to reduce power consumption while preserving the required functionality.

The major components are:

1. Low-Dropout Regulators (LDOs)

2. Switch-Mode Power Supply (SMPS)

3. Clock gates

4. Brown-Out Reset (BOR) circuit

5. ARM power-management instructions and control registers

### 1.1 Low-Dropout Regulators (LDOs)

STM32 devices use two linear low-dropout (LDO) regulators: the Main Regulator (MR) and the Low-Power Regulator (LPR). Both are linear regulators that maintain the required output voltage by dissipating the excess voltage as heat.

The Main Regulator can operate in two voltage ranges depending on the required operating frequency and Flash latency:

1. Range 1: 1.2 V

2. Range 2: 1.0 V

The selected voltage range determines the supply voltage of the internal core circuitry, including the Voltage-Controlled Oscillators (VCOs). As a result, it directly affects the maximum CPU frequency and the Flash access latency.

During Run, Sleep, and Stop modes, the Main Regulator powers the VCORE domain. Although both the Main Regulator and the Low-Power Regulator remain enabled, only the Main Regulator actively supplies the core.

The Main Regulator is typically powered by the on-chip SMPS, whereas the Low-Power Regulator can also be supplied externally, depending on the device configuration. Only the Low-Power Regulator is capable of supplying the VCORE domain in Low-power Run and Low-power Sleep modes, which is one of the reasons these modes achieve significantly lower power consumption.

In low-power run and low-power sleep mode, MR is inactive, and LPR supplies low power to the Vcore domain. This is the reason why low power run mode requires a lower clock frequency - the regulator cannot supply enough power required for high frequency operation. The case is different for stop modes. Stop0 mode cannot be achieved in low-power run mode. Stop1 can be achieved from both run and low power run mode, and stop2 can only be achieved from run mode. This will be explained in the stop mode section.

In stop1 and stop2 modes, only LPR supplies to the Vcore domain. In standby mode, only LPR supplies voltage to the SRAM2a. CPU, SRAM1 and SRAM2b are not supplied in this mode. In Shutdown mode, both regulators are powered off. When exiting from Shutdown mode, a power-on reset is generated.

#### 1.2 SMPS

SMPS is also a type of regulator present inside the power circuitry of STM32 MCUs. Unlike LDOs, SMPS are not linear and uses switching based regulation. SMPS are optional components provided and add more variety in design choice. SMPS can be configured to be used or left unused. The options are described in detail in the datasheet. If used, it can provide a supply voltage to the MR. This configuration improves the efficiency of MR, which operates at a voltage range higher than LPR.

SMPS cannot be directly connected to the core despite its efficiency because its output is not clean and contains ripple due to high-frequency switching. This behaviour should be noted while using ADC along with SMPS, as high frequency region can induce noise at neighboring regions of the chip.

#### 1.3 Clock Gating

AHB and APB clocks have an option to be disabled by software. Sleep and low-power sleep disable the clock to the CPU. The memory interface clocks (SRAM and Flash) can be disabled in sleep mode through software. Also, the AHB to APB bridge clocks are disabled by hardware when it is detected that none of the peripherals connected to APB is using the clock.

To implement stop modes, most of the clocks in the Vcore domain are disabled. The Vcore domain includes the CPU, SRAM, digital peripherals, and flash. For flash, the Vcore and the Vdd domain is involved in supplying power and clock. The digital peripheral in the Vcore domain includes digital parts of GPIO, timers, ADC, USART, I2C, SPI, etc. It also includes DMA controllers, bus controllers, and portions of power regulators. The clocks not disabled in the Vcore domain include clocks for regulators, interrupt controllers, watchdogs, etc.

The MSI, HSE, and PLL clocks are disabled and cannot be used. After waking up, it can be selected which of the MSI and HSI16 clock is to be used after exiting wakeup (using the STOPWUCK bit), but before wakeup, only HSI16 can be used by peripherals if required at stop modes.

#### 1.4 Brown Out Reset (BOR)

Brown-out reset is a circuit that prevents the effects of voltage fluctuation in a system. Each component in the MCU is designed to run at a given range of supply voltage and power. When this condition is not met, the logic state might get corrupted and the behaviour of the component can become unpredictable. This can lead to a cascade of failures. To address this issue, a BOR circuit is used. A BOR circuit continuously monitors the status of the supply voltage, and as soon as it gets out of operating range, BOR holds the system under reset to prevent significant damage.

BOR can be programmed with different values. The circuit uses these values to set up its reference voltage and comparison thresholds. For different values, the bias current required to generate an accurate and tighter reference differs. This contributes to the device's power consumption.

#### 1.5 ARM instructions and features for low power mode

Check the Cortex M4 generic user guide. The documentation provided by ARM is the most reliable and complete source of information. [Cortex-M4 Generic User Guide](https://developer.arm.com/documentation/dui0553/b)

1. Events and interrupts

   Events and interrupts are different methods to interfere with the execution of the CPU. Interrupts have the capability of temporarily changing the thread of execution. Interrupts contain vector table, priority, and preemption rules. It has its own execution flow - arrival, pending, ready, CPU context change, execute isr and go back to the main program. This allows a programmer to implement a unique response to each interrupt.

   Events, on the other hands are connected directly to the CPU. An event does absolutely nothing in changing the thread of execution. To utilise an event, a program should wait for it by polling on the event bits of cpu (WFE() instruction). Unlike interrupts, they cannot jump to the handler program and come back to the main program. Event bits can be set by SEV instruction, external wire directly to the event register or flip-flop, and many other ways.

   [Check this discussion](https://stackoverflow.com/questions/16351431/whats-the-difference-between-an-event-and-an-interrupt-in-arm-cortex)

2. SLEEPONEXIT

   SLEEPONEXIT is a control bit in the Cortex-M System Control Register (SCR) that provides an option to either go back to sleep or resume the main program from an ISR. The Sleep-On-Exit feature is ideal for interrupt-driven applications. When it is enabled, the processor can enter sleep as soon as it completes an [exception handler](https://www.sciencedirect.com/topics/engineering/exception-handler) and returns to thread mode. This bit should be carefully set because if the application needs to go to the main thread from an ISR, a wrong bit might prevent the application from doing that.

   [Check this link](https://www.sciencedirect.com/topics/engineering/sleep-on-exit)

3. SLEEPDEEP

   SLEEPDEEP is another control bit in the Cortex-M System Control Register (SCR) that can be used to choose the sleep or deep sleep mode of the processor. Each mode is implementation-specific and provides a different amount of power saving. For example, sleep mode stops the processor clock, and deep sleep stops the processor clock, disables the PLL and flash memory.

   ARM provides this option in CPU side and ensures this signal is asserted on request, but leaves the implementation to the vendor, hence each mode is implementation-specific. The MCU vendor decides what to do when this signal is asserted to the vendor’s power control domain. In case of STM32, the SLEEPDEEP bit is used to implement stop, shutdown and standby modes.

   [Helpful link](https://docs.nxp.com/bundle/AN14736/page/topics/arm_cortex-m4_and_m0_power_modes_implementation.html)

4. SEVONPEND

   SEVONPEND is the fourth bit in the Cortex-M SCR. As we discussed earlier in the events and interrupts section, an event can have multiple sources. We also discussed that an interrupt requires a series of steps to be served - arrive, pending, ready, CPU context change, execute isr and go back to the main thread. While being robust and reliable, there is an alternative way to make this more power-efficient - SEVONPEND bit.

   SEVONPEND allows for generating an event when an interrupt is at pending state. It adds one more source to event generation. We can prevent the interrupt context switch and directly run the service routine of the interrupt by waiting on the event generated when the GPIO interrupt is pending. This method is faster, consumes less power and is reliable for a small number of interrupts.

   [Helpful link](https://www.sciencedirect.com/topics/engineering/sleep-mode)

5. WFI and WFE

   WFI stands for Wait For Interrupt. The name explains the action of the instruction - wait for an interrupt. WFE stands for Wait For Event. This instruction causes the CPU to wait for an event. WFE waits for events, not interrupts; hence, the interrupt system is not required. This gives WFE a much lower power profile than WFI. Apart from waiting for an interrupt, WFI and WFE instruction asserts sleep signals to internal and vendor-defined power control and clock-gating regions, which is the reason why these instructions are used to enter low-power modes.  
   However, WFE focuses on multi-core coordination by waiting for events from other cores and is not widely used in single-core systems.

   [Also check this link](https://www.systemonchips.com/arm-sleep-mode-entry-and-exit-differences-wfe-vs-wfi/)

### 2. Power modes

#### 2.1 Run mode

Run mode is what we all use most of the time. The board is configured with general purpose regulator, and there is no consideration of power and clock frequency. Run mode operation is supplied by the main regulator (MR). So the device can operate at any clock frequency in this mode.

#### 2.2 Sleep mode

Sleep mode has two types: sleep in run mode, sleep in low power mode. But the device undergoes both types of sleep on the same command: WFI( ) or WFE( ). The difference between them only exists because of these two contexts from which sleep mode is entered.

#### 2.3 Low power run mode

Low power run mode uses a low power regulator (LPR) to regulate Vcore. In low power run mode, ST recommends not exceeding 2MHz frequency at SYSCLK. Peripherals with independent clocks can be clocked by HSI16. In this mode, the RF core is not available. ST only tests low power mode up to this frequency ([check the discussion at this link](https://community.st.com/stm32-mcus-products-25/low-power-run-mode-lpr-frequency-and-power-consumption-123094)). This is consistent with behavior of CMOS. As the supply voltage drops, gate propagation delay increases. So it is difficult to afford high-frequency operation at a lower voltage.

Additionally, when LDO is configured for low-power mode, its output may be unstable at higher frequencies. So there needs to be a limit to max frequency to maintain output stability.

#### 2.4 Low power sleep mode

In low-power sleep mode, the device enters sleep mode when the low-power regulator powers the system. The entry is preceded by the WFI or WFE command executed at low power mode.

#### 2.5 Stop modes

In stop mode, most of the clocks in the Vcore domain are stopped. The PLLs, MSI and HSE oscillators are disabled. The peripherals that cause wakeup can use HSI16 to wake the system from stop mode. This mode is based on the SLEEPDEEP feature of the cortex CPU. In the cortex system control register (SCR), there is a bit called SLEEPDEEP, which, when set to 1, causes the CPU to undergo a deeper low-power state than the regular low-power state. The contents of CPU registers, peripheral registers and SRAM are preserved. STM builds sleep, stop, and standby modes on top of this feature. Depending on the type of stop mode, there are variations in the regulator used, peripherals available for wakeup and the type of transition required.

1. Stop 0

   In this mode, the main regulator is used to supply Vcore while the clock to the Vcore domain is turned off. Some peripherals with wakeup capability can be used (I2C1, I2C3, LPUART1, USART1) to receive a frame to either wake up or maintain stop mode after receiving a frame. Stop 0 can be entered from normal run mode only. This is because stop 0 uses the main regulator, which is not used in modes other than normal mode.

   Stop 0 has the largest number of active peripherals and the fastest wakeup time as well as the highest consumption, compared to other stop modes.

2. Stop 1

   In stop1, low power regulator is used to supply Vcore while clock to the Vcore domain is turned off. Other than that, almost everything about stop1 and stop0 modes is similar. Stop mode can be entered either from low power run or normal run mode. The wake-up latency of stop1 is higher than that of stop0. This might be because a lower voltage is used to supply, which limits max operating frequency of the system.

   Although both modes use low power regulator, entry to stop1 and stop2 is different. Stop 2 can only be entered from normal run mode. Stop 1 can be entered from either low-power run mode or normal run mode. Also, if low power run mode is enabled but not entered (WFI or WFE not called after enabling low power run in the control register), any attempt to change power state with consumption lower than stop1 will result in the system transitioning to stop1. So if LPR bit = 1 and mode change is attempted to reach stop2, mode change won’t occur, and the system enters stop1 instead.

3. Stop 2

   In stop2, low power regulator is used to supply Vcore. Clock to the Vcore domain is turned off. Stop2 also puts most of the Vcore domain in a lower leakage mode. ST does not provide documentation stating exactly what happens at the implementation level, but we can derive logical reasons about the design choice. Power leakage occurs at the off state or at any state, causing reverse bias of the PN junction or tunnelling of electrons in MOS. Lower leakage mode performs power gating of submodules to mitigate this effect. This might also be the reason why fewer peripherals are available in stop2. When power gated, no dynamic activity (switching, high frequency operation) can occur, which limits the number of peripherals usable and results in lower power consumption.

   All the peripherals that cannot be put in stop mode must be disabled either by clearing the Enable bit in the peripheral, by using RCC reset or by disabling the clock to that peripheral. Wake-up from stop2 mode can occur from EXTI interrupts and from the peripherals capable of generating wakeup interrupts (LPTIM, RTC, LPUART, Comparator, USART1, IPCC, HSEM, FLASH, etc). The list of peripherals capable of generating wakeup interrupts is provided at NVIC section of the reference manuals. The MCU wakes up in run mode.

In stop mode, I/O retain their state just like sleep, run and low power run and low power sleep mode.

#### 2.6 Standby mode

Standby mode allows to achieve power consumption lower than stop mode. The Brown Out Reset (BOR) circuit is not disabled. This is the lowest power consumption mode possible with the BOR circuit active.

The Vcore is completely turned off instead of disabling clocks like in stop mode. PLL, the HSI, the MSI and the HSE oscillators are disabled. LSE and LSI are the only clocks available. This mode is entered by setting LPMS bits in PWR_CR1 to 011. An option is provided to keep SRAM2 enabled using low power regulator to preserve data. CPU registers and SRAM1 completely lose their contents. After waking up, all registers are at their reset state. I/Os can be selected to be either pulled up or down or at analog state.

Standby mode differs from other modes described earlier in terms of its wakeup sources. It can only be woken by RTC wakeup, Clock Security System for LSE, external reset or from edges WKUPx pins. There are numerous wakeup-capable peripherals available, and they can be assigned to a few WKUPx pins.

#### 2.7 Shutdown mode

Shutdown mode allows the lowest power consumption among all other modes. All clocks except LSE are disabled, Vcore voltage and clocks are disabled, and SRAM and CPU lose their contents. IWDG is also unusable since it can be powered only through LSI. BOR is also disabled in this mode. I/Os can be selected to be either pulled up or down. But I/Os configuration is lost because when exiting from shutdown mode, a power-on reset (POR) occurs. Shutdown mode is exited from WKUPx pins, external reset or from RTC wakeup.

In this mode, there is no way to compare the supply voltage Vdd and backup domain voltage Vbat. So if there is a voltage fluctuation, the comparison of Vdd with Vbat does not occur, which results in the backup domain not being able to use Vbat even when no Vdd is present. The monitoring circuit is disabled in shutdown mode, so switching from the Vdd domain to the backup domain is not possible.

## Useful links

[LPM\_article](https://wiki.st.com/stm32mcu/wiki/Connectivity:STM32CubeWB0_Low_Power_Management)

[LPM\_error\_discussion](https://community.st.com/stm32-mcus-products-25/high-current-absorption-issue-in-low-power-sleep-and-stop-mode-5161)

[Precautions to entering LPM](https://community.st.com/stm32-mcus-embedded-software-32/how-to-enter-standby-or-shutdown-mode-on-stm32-22788)
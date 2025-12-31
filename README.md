# STM32 Projects – STM32F407G

This repository contains multiple embedded systems projects developed on the
STM32F407G (ARM Cortex-M4) microcontroller.  
The projects demonstrate GPIO control, external interrupt handling (EXTI),
and NVIC interrupt priority management using both HAL and register-level programming.

---

## 🔹 Projects Overview

### 1️⃣ GPIO External Interrupt Using HAL
- Configured GPIO pins in EXTI mode with rising/falling edge triggers
- Implemented `HAL_GPIO_EXTI_Callback()` for event-driven input handling
- Controlled output peripherals without polling or blocking delays

**Technologies:** STM32 HAL, GPIO, EXTI, NVIC, Embedded C

📂 `HAL_GPIO_EXTI/`

---

### 2️⃣ Register-Level GPIO Switch & LED Interface
- Bare-metal GPIO configuration without HAL or CubeMX
- Manual RCC clock enable and GPIO register setup
- Switch state detection using IDR and LED control via ODR

**Technologies:** STM32F407G, Embedded C, GPIO, RCC, Register-Level Programming

📂 `Register_Level_GPIO/`

---

### 3️⃣ NVIC Interrupt Priority & Sub-Priority Configuration
- Configured priority grouping using AIRCR register
- Assigned preemption and sub-priority via NVIC IPR
- Enabled and triggered interrupts using ISER and ISPR

**Technologies:** NVIC, AIRCR, IPR, Embedded C

📂 `NVIC_Priority_SubPriority/`

---

### 4️⃣ NVIC Interrupt Priority & Preemption Chain
- Implemented nested interrupt execution with priority-based preemption
- Demonstrated ISR chaining between TIM6, USART, and USB interrupts
- Verified interrupt execution order without HAL or CMSIS APIs

**Technologies:** NVIC, Interrupt Nesting, Register-Level Programming

📂 `NVIC_Priority_Preemption_Chain/`

---

## 🛠️ Development Environment
- STM32CubeIDE
- STM32F407G Discovery / Nucleo Board
- ARM GCC Toolchain

---

## 📌 Key Skills Demonstrated
- GPIO & EXTI configuration
- NVIC priority, sub-priority, and preemption
- Bare-metal embedded programming
- HAL vs register-level development
- ARM Cortex-M4 interrupt architecture

---


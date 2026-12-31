# STM32_SDCard_RW

A custom SD card read/write implementation for the **STM32F429I-DISCO** board using STM32 HAL.

### Features
- Reads the internal temperature sensor using ADC.
- Converts ADC readings into temperature values.
- Serializes floating-point values into bytes and stores them on an SD card.
- Supports single-block and multi-block SD card read/write operations.
- Reads the stored data back and reconstructs the original floating-point values.

The project implements SD card communication at a low level using GPIO to manually handle SPI communication, including card initialization and data transfer.

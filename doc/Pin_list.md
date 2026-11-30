Pines de la FPGA
=================

    *Pines J3:
        IO_F8
        IO_C12
        IO_E10
        IO_F9
        IO_E8
        IO_E7
        IO_D7
        IO_C5
        IO_E6
        IO_A10
        IO_D9
        IO_B6
        IO_B5
        IO_B4
        IO_B12
        IO_E11
        IO_D10
        IO_E9
        IO_D8
        IO_C7
        IO_D6
        IO_C4
        IO_F7
        IO_B9
        IO_B7
        IO_A5
        IO_A4
        IO_A3

    *Pines J4:
        STM32H750_LCD_SPARE3
        STM32H750_PD0
        STM32H750_PD2
        STM32H750_PD4
        STM32H750_LCD_B7
        IO_K14
        IO_K15
        PCLKT1_0
        IO_J16
        IO_H16
        IO_G16
        IO_F16
        IO_E16
        R_GPLLT_IN
        IO_D14
        IO_G14
        IO_K13
        IO_N14
        STM32H750_PD1
        IO_M16
        STM32H750_LCD_B2
        STM32H750_PD5
        IO_J14
        IO_J15
        IO_H15
        IO_G15
        IO_F15
        IO_E15
        IO_E14
        IO_C15
        IO_F14
        IO_B16

    *Pines J6:
        IO_T12
        USB_TTL_TX
        NOR_FLASH_2_C\E\
        NOR_FLASH_2_DO
        NOR_FLASH_2_W\P\
        NOR_FLASH_2_DI
        PCLKT2_1
        NOR_FLASH_2_CLK
        STM32H750_PA15
        STM32H750_PA9
        STM32H750_LCD_SPARE1
        STM32H750_LCD_G6
        STM32H750_PD15
        STM32H750_PD13
        STM32H750_PD11
        STM32H750_PD9
        USB_TTL_DTR
        USB_TTL_RX
        NOR_FLASH_1_C\E\
        NOR_FLASH_1_DO
        NOR_FLASH_1_W\P\
        NOR_FLASH_1_DI
        NOR_FLASH_1_CLK
        STM32H750_PA10
        IO_L8
        IO_M6
        IO_R8
        STM32H750_PD14
        PCLKT2_0
        STM32H750_PD12
        STM32H750_LCD_B3
        STM32H750_PD8

    *Pines J8:
        STM32F411_NOR_FLASH_C\E\
        STM32F411_SPI_MISO
        PCLKT3_0
        STM32F411_SPI_MOSI
        STM32F411_NOR_FLASH_W\P\
        STM32F411_PA9
        STM32F411_PA10
        STM32F411_PA15
        IO_G2
        STM32F411_PB5
        L_GPLLT_IN
        STM32F411_PB6
        STM32F411_PB7
        STM32F411_PB8
        IO_E3
        IO_F5
        FPGA_buzzer
        STM32F411_SPI_SCK
        IO_L1
        IO_L5
        PCLKT4_0
        IO_J2
        IO_H3
        IO_H1
        IO_G1
        IO_F1
        IO_E1
        IO_D1
        IO_C2
        IO_G3
        STM32F411_PB9
        IO_F3

Los siguientes pines de la FPGA pueden conectarse a la SRAM o al MCU STM32H750
===============================================================================

    *Conectar FPGA a la SRAM (Puentes entre P18 y P19):
        IO_F8 --> SRAM_C\E\
        IO_B12 --> SRAM_O\E\
        IO_C12 --> SRAM_W\E\
        IO_E11 --> SRAM_A18
        IO_E10 --> SRAM_A17
        IO_D10 --> SRAM_A16
        IO_F9 --> SRAM_A15
        IO_E8 --> SRAM_A14
        IO_E9 --> SRAM_A13
        IO_E7 --> SRAM_A12
        IO_D8 --> SRAM_A11
        IO_D7 --> SRAM_A10
        IO_C7 --> SRAM_A9
        IO_C5 --> SRAM_A8
        IO_D6 --> SRAM_A7
        IO_E6 --> SRAM_A6
        IO_C4 --> SRAM_A5
        IO_A10 --> SRAM_A4
        IO_F7 --> SRAM_A3
        IO_D9 --> SRAM_A2
        IO_B9 --> SRAM_A1
        IO_B6 --> SRAM_A0
        IO_B7 --> SRAM_D7
        IO_B5 --> SRAM_D6
        IO_A5 --> SRAM_D5
        IO_B4 --> SRAM_D4
        IO_A4 --> SRAM_D3
        IO_A3 --> SRAM_D2
        IO_G14 --> SRAM_D1
        IO_B16 --> SRAM_D0

    *Conectar FPGA al MCU STM32H750 (Puentes entre P19 y P20):
        IO_F8 --> STM32H750_PE4
        IO_B12 --> STM32H750_PE3
        IO_C12 --> STM32H750_PE6
        IO_E11 --> STM32H750_PE5
        IO_E10 --> STM32H750_PC13
        IO_D10 --> STM32H750_PC1
        IO_F9 --> STM32H750_PC2
        IO_E8 --> STM32H750_PC3
        IO_E9 --> STM32H750_PA0
        IO_E7 --> STM32H750_PA2
        IO_D8 --> STM32H750_PC4
        IO_D7 --> STM32H750_PA7
        IO_C7 --> STM32H750_PC5
        IO_C5 --> STM32H750_PB2
        IO_D6 --> STM32H750_PE7
        IO_E6 --> STM32H750_PE8
        IO_C4 --> STM32H750_PE9
        IO_A10 --> STM32H750_PE10
        IO_F7 --> STM32H750_PB12
        IO_D9 --> STM32H750_PB13
        IO_B9 --> STM32H750_PB14
        IO_B6 --> STM32H750_PB15
        IO_B7 --> STM32H750_PE0
        IO_B5 --> STM32H750_PE1
        IO_A5 --> STM32H750_PB6
        IO_B4 --> STM32H750_PB7
        IO_A4 --> STM32H750_PB4
        IO_A3 --> STM32H750_PB5
        IO_G14 --> STM32H750_PD7
        IO_B16 --> STM32H750_PB3

Los siguientes pines de la FPGA pueden conectarse a la parallel NOR FLASH o al MCU STM32H750
=============================================================================================

    *Conectar FPGA a la parallel NOR FLASH (Puentes entre P38 y P40):
        IO_M6 --> PAR_NOR_A14
        IO_H15 --> PAR_NOR_A13
        IO_L8 --> PAR_NOR_A8
        IO_J15 --> PAR_NOR_A9
        IO_K13 --> PAR_NOR_A11
        IO_J16 --> PAR_NOR_OE
        IO_N14 --> PAR_NOR_A10
        IO_H16 --> PAR_NOR_CE
        IO_M16 --> PAR_NOR_D7
        IO_G16 --> PAR_NOR_D6
        IO_J14 --> PAR_NOR_D5
        IO_F16 --> PAR_NOR_D4
        IO_K15 --> PAR_NOR_D3
        IO_E16 --> PAR_NOR_D2
        IO_K14 --> PAR_NOR_D1
        IO_D14 --> PAR_NOR_A17
        IO_L1 --> PAR_NOR_WE
        IO_L5 --> PAR_NOR_A18
        IO_J2 --> PAR_NOR_A16
        IO_H3 --> PAR_NOR_A15
        IO_H1 --> PAR_NOR_A12
        IO_G1 --> PAR_NOR_A7
        IO_F1 --> PAR_NOR_A6
        IO_E1 --> PAR_NOR_A5
        IO_D1 --> PAR_NOR_A4
        IO_C2 --> PAR_NOR_A3
        IO_G3 --> PAR_NOR_A2
        IO_F3 --> PAR_NOR_A1
        IO_E3 --> PAR_NOR_A0
        IO_F5 --> PAR_NOR_D0

    *Conectar FPGA a los MCU STM32H750 y STM32F411 (Puentes entre P38 y P39):
        IO_M6 --> STM32H750_LCD_SPARE2
        IO_H15 --> STM32H750_LCD_CLK
        IO_L8 --> LCD_BACKLIGHT_PWM
        IO_J15 --> STM32H750_LCD_G4
        IO_K13 --> STM32H750_LCD_SPARE4
        IO_J16 --> STM32H750_LCD_DE
        IO_N14 --> STM32H750_LCD_SPARE5
        IO_H16 --> STM32H750_LCD_G3
        IO_M16 --> STM32H750_LCD_G7
        IO_G16 --> STM32H750_LCD_R6
        IO_J14 --> STM32H750_LCD_B6
        IO_F16 --> STM32H750_LCD_R4
        IO_K15 --> STM32H750_LCD_R7
        IO_E16 --> STM32H750_LCD_B5
        IO_K14 --> STM32H750_LCD_G5
        IO_D14 --> STM32H750_LCD_R2
        IO_L1 --> STM32F411_PB10
        IO_L5 --> STM32F411_PB1
        IO_J2 --> STM32F411_PB0
        IO_H3 --> STM32F411_PA7
        IO_H1 --> STM32F411_PA6
        IO_G1 --> STM32F411_PA5
        IO_F1 --> STM32F411_PA4
        IO_E1 --> STM32F411_PA3
        IO_D1 --> STM32F411_PA2
        IO_C2 --> STM32F411_PA1
        IO_G3 --> STM32F411_PA0
        IO_F3 --> STM32F411_PC15
        IO_E3 --> STM32F411_PC14
        IO_F5 --> STM32F411_PC13

Los chips memorias serial NOR flash tiene estos pines dedicados en la PFGA.
Se pueden conectar uno a la vez al MCU STM32F411 para poder programarlos 
mediante puentes en P26 - P27 o P29 - P30.
============================================================================

    NOR_FLASH_2_C\E\
    NOR_FLASH_2_DO
    NOR_FLASH_2_W\P\
    NOR_FLASH_2_DI
    NOR_FLASH_2_CLK

    NOR_FLASH_1_C\E\
    NOR_FLASH_1_DO
    NOR_FLASH_1_W\P\
    NOR_FLASH_1_DI
    NOR_FLASH_1_CLK

Se conectan a estos pines del STM32F411:
    -STM32F411_NOR_FLASH_C\E\
    -STM32F411_SPI_MISO
    -STM32F411_NOR_FLASH_W\P\
    -STM32F411_SPI_MOSI
    -STM32F411_SPI_SCK


El convertidor USB a TTL tiene estos pines dedicados en la PFGA, no se puede conectar a los MCU
================================================================================================

    USB_TTL_DTR
    USB_TTL_RX
    USB_TTL_TX

El buzzer puede ser accionado por cualquiera de estos pines seleccionandolos mediante P23
==========================================================================================

    STM32F411_buzzer
    STM32H750_buzzer
    FPGA_buzzer

Los siguientes pines de la FPGA pueden conectarse a la MicroSD o al MCU STM32H750
==================================================================================

    *Conectar FPGA a la MicroSD (Puentes entre P34 y P35):
        IO_G15 --> MicroSD_CS
        IO_F15 --> MicroSD_MOSI
        IO_E15 --> MicroSD_CLK
        IO_C15 --> MicroSD_MISO
        IO_F14 --> MicroSD_card_detect

    *Conectar FPGA al MCU STM32H750 (Puentes entre P33 y P34):
        IO_G15 --> STM32H750_LCD_G2
        IO_F15 --> STM32H750_LCD_VSYNC
        IO_E15 --> STM32H750_LCD_R3
        IO_C15 --> STM32H750_LCD_HSYNC
        IO_F14 --> STM32H750_LCD_R5

Pines de la placa DevEBox con MCU STM32H750
============================================

    *Pines J2:
        STM32H750_PD9
        STM32H750_PD8
        STM32H750_PD11
        STM32H750_LCD_B3
        STM32H750_PD13
        STM32H750_PD12
        STM32H750_PD15
        STM32H750_PD14
        STM32H750_LCD_G6
        STM32H750_LCD_HSYNC
        STM32H750_LCD_SPARE1
        STM32H750_LCD_SPARE2
        STM32H750_PA9
        LCD_BACKLIGHT_PWM
        STM32H750_PA10
        STM32H750_PA15
        STM32H750_LCD_SPARE3
        STM32H750_LCD_SPARE4
        STM32H750_PD0
        STM32H750_LCD_SPARE5
        STM32H750_PD2
        STM32H750_PD1
        STM32H750_PD4
        STM32H750_LCD_G7
        STM32H750_LCD_B2
        STM32H750_PD5
        STM32H750_PB3
        STM32H750_PD7
        STM32H750_PB5
        STM32H750_PB4
        STM32H750_PB7
        STM32H750_PB6
        STM32H750_LCD_B7
        STM32H750_LCD_B6
        STM32H750_PE1
        STM32H750_PE0

    *Pines J3:
        STM32H750_PB15
        STM32H750_PB14
        STM32H750_PB13
        STM32H750_PB12
        STM32H750_LCD_G5
        STM32H750_LCD_G4
        STM32H750_LCD_R7
        STM32H750_LCD_CLK
        STM32H750_LCD_DE
        STM32H750_LCD_B4
        STM32H750_LCD_G3
        STM32H750_PE10
        STM32H750_PE9
        STM32H750_PE8
        STM32H750_PE7
        STM32H750_PB2
        STM32H750_LCD_R6
        STM32H750_LCD_R3
        STM32H750_PC5
        STM32H750_PC4
        STM32H750_PA7
        STM32H750_LCD_G2
        STM32H750_LCD_R4
        STM32H750_LCD_VSYNC
        STM32H750_LCD_B5
        STM32H750_PA2
        STM32H750_LCD_R2
        STM32H750_PA0
        STM32H750_PC3
        STM32H750_PC2
        STM32H750_PC1
        STM32H750_LCD_R5
        STM32H750_PC13
        STM32H750_PE6
        STM32H750_PE5
        STM32H750_PE4
        STM32H750_PE3
        STM32H750_buzzer

Pines de la placa BlackPill con MCU STM32F411
==============================================

    STM32F411_PA9
    STM32F411_PB10
    STM32F411_PA10
    STM32F411_buzzer
    STM32F411_PA15
    STM32F411_PB1
    STM32F411_PB3
    STM32F411_PB0
    STM32F411_PB4
    STM32F411_PA7
    STM32F411_PB5
    STM32F411_PA6
    STM32F411_PB6
    STM32F411_PA5
    STM32F411_PB7
    STM32F411_PA4
    STM32F411_PB8
    STM32F411_PA3
    STM32F411_PB9
    STM32F411_PA2
    STM32F411_PA1
    STM32F411_PA0
    STM32F411_PC15
    STM32F411_PC14
    STM32F411_PC13

    Los siguientes pines se utilizan únicamente para programar las memorias serial NOR FLASH conectando los puentes en P32:
        BP12 --> STM32F411_NOR_FLASH_C\E\
        BP13 --> STM32F411_SPI_SCK
        BP14 --> STM32F411_SPI_MISO
        BP15 --> STM32F411_SPI_MOSI
        PA8  --> STM32F411_NOR_FLASH_W\P\

        TODO: Revisar los puentes en P32 creo que no hacen falta porque hay puentes en el lado de las NOR flash serie.
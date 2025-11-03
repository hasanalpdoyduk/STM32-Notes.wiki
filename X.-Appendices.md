## X.I. Format Specifiers

| Data Type | Specifier | Description |
| --- | --- | --- |
| int | %d | Signed decimal integer |
| unsigned int | %u | Unsigned decimal integer |
| unsigned int | %o | Octal number |
| unsigned int | %x or %X | Hexadecimal number |
| long  | %ld | Signed long integer |
| unsigned long | %lu | Unsigned long integer |
| long long | %lld | Signed long long integer |
| unsigned long long | %llu | Unsigned long long integer |
| pointer | %p | Memory address in hexadecimal |
| character | %c | Single character  |
| float | %f | Decimal floating point |
| double | %lf | Double precision floating point |
| string | %s | String (character array) |
| scientific notation | %e or %le | Real numbers in scientific notations |

To print certain amount of decimal places you should use `0.n` indicator.

```c
float x = 45.7897654321;
printf("Number = %0.2f\n", x);

>>> 45.78
```

If you want to print each data in x spaces you should do like the example below:

```c
printf("%4d\t", number);
```

## X.II. sizeof()

```c
sizeof(X);
```

## X.III. Debugging Shortcuts

- Type the first letter of the function and press left Ctrl + space to get the proposals.
- Press Ctrl + o to see the various functions and global variables.
- To reset the struct you can use this line of code:

```c
#include <string.h>

memset(&GpioLed, 0, sizeof(GpioLed));
```

## X.IV. Creating Drivers

Use proper documentation for each file.

### X.IV.I MCU Specific Header File

Do not forget to add standard libraries.

1. FLASH and SRAM
    
    ```c
    #define FLASH_BASEADDR   				0x08000000U     /*!< Start address of Flash memory (program code) */
    #define SRAM1_BASEADDR   				0x20000000U     /*!< Start address of main SRAM1 (stack, heap, globals) */
    #define SRAM2_BASEADDR   				0x2001C000U     /*!< Start address of secondary SRAM2 (extra RAM block) */
    #define ROM_BASEADDR     				0x1FFF0000U     /*!< Start address of system memory (built-in bootloader located here) */
    #define SRAM             				SRAM1_BASEADDR	/*!< Alias for SRAM1 base address */
    ```
    
2. Bus domains
    
    ```c
    #define PERIPH_BASEADDR 				0x40000000U
    #define APB1PERIPH_BASEADDR			PERIPH_BASEADDR
    #define APB2PERIPH_BASEADDR			0x40010000U
    #define AHB1PERIPH_BASEADDR			0x40020000U
    #define AHB2PERIPH_BASEADDR			0x50000000U
    ```
    
3. Bus peripherals
    
    ```c
    #define GPIOA_BASEADDR          (AHB1PERIPH_BASEADDR + 0x0000)
    #define GPIOB_BASEADDR          (AHB1PERIPH_BASEADDR + 0x0400)
    #define GPIOC_BASEADDR 					(AHB1PERIPH_BASEADDR + 0x0800)
    #define GPIOD_BASEADDR 					(AHB1PERIPH_BASEADDR + 0x0C00)
    #define GPIOE_BASEADDR 					(AHB1PERIPH_BASEADDR + 0x1000)
    #define GPIOF_BASEADDR 					(AHB1PERIPH_BASEADDR + 0x1400)
    #define GPIOG_BASEADDR 					(AHB1PERIPH_BASEADDR + 0x1800)
    #define GPIOH_BASEADDR 					(AHB1PERIPH_BASEADDR + 0x1C00)
    #define GPIOI_BASEADDR 					(AHB1PERIPH_BASEADDR + 0x2000)
    #define RCC_BASEADDR            (AHB1PERIPH_BASEADDR + 0x3800)
    
    #define I2C1_BASEADDR					  (APB1PERIPH_BASEADDR + 0x5400)
    #define I2C2_BASEADDR					  (APB1PERIPH_BASEADDR + 0x5800)
    #define I2C3_BASEADDR				    (APB1PERIPH_BASEADDR + 0x5C00)
    
    #define SPI2_BASEADDR				  	(APB1PERIPH_BASEADDR + 0x3800)
    #define SPI3_BASEADDR				 	  (APB1PERIPH_BASEADDR + 0x3C00)
    
    #define USART2_BASEADDR				  (APB1PERIPH_BASEADDR + 0x4400)
    #define USART3_BASEADDR				  (APB1PERIPH_BASEADDR + 0x4800)
    #define UART4_BASEADDR				  (APB1PERIPH_BASEADDR + 0x4C00)
    #define UART5_BASEADDR				  (APB1PERIPH_BASEADDR + 0x5000)
    
    #define EXTI_BASEADDR					  (APB2PERIPH_BASEADDR + 0x3C00)
    #define SPI1_BASEADDR					  (APB2PERIPH_BASEADDR + 0x3000)
    #define SYSCFG_BASEADDR      	  (APB2PERIPH_BASEADDR + 0x3800)
    #define USART1_BASEADDR				  (APB2PERIPH_BASEADDR + 0x1000)
    #define USART6_BASEADDR				  (APB2PERIPH_BASEADDR + 0x1400)
    ```
    
4. Each peripheral register
    
    ```c
    typedef struct
    {
    	volatile uint32_t MODER;    /*!< Pin mode, 00=Input, 01=Output, 10=AF, 11=Analog, 						        Offset: 0x00 */
    	volatile uint32_t OTYPER;   /*!< Output type: 0=Push-pull, 1=Open-drain, 								              Offset: 0x04 */
    	volatile uint32_t OSPEEDR;  /*!< Output speed: 00=Low, 01=Med, 10=High, 11=Very-high, 				        Offset: 0x08 */
    	volatile uint32_t PUPDR;    /*!< Pull-up/pull-down: 00=None, 01=PU, 10=PD, 								            Offset: 0x0C */
    	volatile uint32_t IDR;      /*!< Input data: reads input values from the pins, 							          Offset: 0x10 */
    	volatile uint32_t ODR;      /*!< Output data: writes output values to the pins,                  	 	  Offset: 0x14 */
    	volatile uint32_t BSRR;     /*!< Bit set/reset: atomic set/reset operations on pins,			 		        Offset: 0x18 */
    	volatile uint32_t LCKR;     /*!< Configuration lock: locks pin configuration until reset,        		  Offset: 0x1C */
    	volatile uint32_t AFR[2];   /*!< Alternate function: AFR[0]=low (pins 0–7), AFR[1]=high (pins 8–15),	Offsets: 0x20–0x24 */
    } GPIO_RegDef_t;
    
    typedef struct
    {
      volatile uint32_t CR;           /*!< Clock control register: HSI, HSE, PLL on/off, ready flags              Offset: 0x00 */
      volatile uint32_t PLLCFGR;      /*!< PLL configuration register: PLL multipliers, dividers, clock source    Offset: 0x04 */
      volatile uint32_t CFGR;         /*!< Clock configuration register: system clock switch, prescalers          Offset: 0x08 */
      volatile uint32_t CIR;          /*!< Clock interrupt register: clock ready interrupt enables/flags          Offset: 0x0C */
      volatile uint32_t AHB1RSTR;     /*!< AHB1 peripheral reset register: reset GPIO, DMA, CRC, etc.             Offset: 0x10 */
      volatile uint32_t AHB2RSTR;     /*!< AHB2 peripheral reset register: reset USB OTG, RNG, camera, etc.       Offset: 0x14 */
      volatile uint32_t AHB3RSTR;     /*!< AHB3 peripheral reset register: reset FSMC/FMC controller              Offset: 0x18 */
      uint32_t RESERVED0;             /*!< Reserved                                                               Offset: 0x1C */
      volatile uint32_t APB1RSTR;     /*!< APB1 peripheral reset register: reset TIM2–TIM14, I2C, USART2, etc.    Offset: 0x20 */
      volatile uint32_t APB2RSTR;     /*!< APB2 peripheral reset register: reset TIM1, USART1, ADC, SPI1, etc.    Offset: 0x24 */
      uint32_t RESERVED1[2];          /*!< Reserved                                                               Offsets: 0x28–0x2C */
      volatile uint32_t AHB1ENR;      /*!< AHB1 clock enable register: enable GPIO, DMA, CRC clocks               Offset: 0x30 */
      volatile uint32_t AHB2ENR;      /*!< AHB2 clock enable register: enable USB OTG, RNG, camera clocks         Offset: 0x34 */
      volatile uint32_t AHB3ENR;      /*!< AHB3 clock enable register: enable FMC/FSMC clock                      Offset: 0x38 */
      uint32_t RESERVED2;             /*!< Reserved                                                               Offset: 0x3C */
      volatile uint32_t APB1ENR;      /*!< APB1 clock enable register: enable TIM, USART2–5, I2C, PWR clocks      Offset: 0x40 */
      volatile uint32_t APB2ENR;      /*!< APB2 clock enable register: enable TIM1, USART1, ADC, SPI1 clocks      Offset: 0x44 */
      uint32_t RESERVED3[2];          /*!< Reserved                                                               Offsets: 0x48–0x4C */
      volatile uint32_t AHB1LPENR;    /*!< AHB1 low-power enable register: keep AHB1 clocks in sleep mode         Offset: 0x50 */
      volatile uint32_t AHB2LPENR;    /*!< AHB2 low-power enable register: keep AHB2 clocks in sleep mode         Offset: 0x54 */
      volatile uint32_t AHB3LPENR;    /*!< AHB3 low-power enable register: keep AHB3 clocks in sleep mode         Offset: 0x58 */
      uint32_t RESERVED4;             /*!< Reserved                                                               Offset: 0x5C */
      volatile uint32_t APB1LPENR;    /*!< APB1 low-power enable register: keep APB1 clocks in sleep mode         Offset: 0x60 */
      volatile uint32_t APB2LPENR;    /*!< APB2 low-power enable register: keep APB2 clocks in sleep mode         Offset: 0x64 */
      uint32_t RESERVED5[2];          /*!< Reserved                                                               Offsets: 0x68–0x6C */
      volatile uint32_t BDCR;         /*!< Backup domain control register: RTC, LSE oscillator, backup reset      Offset: 0x70 */
      volatile uint32_t CSR;          /*!< Control/status register: LSI oscillator, reset flags                   Offset: 0x74 */
      uint32_t RESERVED6[2];          /*!< Reserved                                                               Offsets: 0x78–0x7C */
      volatile uint32_t SSCGR;        /*!< Spread spectrum clock generation register: reduce EMI                  Offset: 0x80 */
      volatile uint32_t PLLI2SCFGR;   /*!< PLLI2S configuration register: for I2S clock generation                Offset: 0x84 */
      volatile uint32_t PLLSAICFGR;   /*!< PLLSAI configuration register: for SAI/LCD clock generation            Offset: 0x88 */
      volatile uint32_t DCKCFGR;      /*!< Dedicated clocks configuration register: select I2S, SAI, etc.         Offset: 0x8C */
      volatile uint32_t CKGATENR;     /*!< Clocks gated enable register: gate debug and peripheral clocks         Offset: 0x90 */
      volatile uint32_t DCKCFGR2;     /*!< Dedicated clocks configuration register 2: additional clock options    Offset: 0x94 */
    } RCC_RegDef_t;
    
    typedef struct
    {
    	volatile uint32_t IMR;    /*!< Interrupt mask register                 Offset: 0x00 */
    	volatile uint32_t EMR;    /*!< Event mask register                     Offset: 0x04 */
    	volatile uint32_t RTSR;   /*!< Rising trigger selection register       Offset: 0x08 */
    	volatile uint32_t FTSR;   /*!< Falling trigger selection register      Offset: 0x0C */
    	volatile uint32_t SWIER;  /*!< Software interrupt event register       Offset: 0x10 */
    	volatile uint32_t PR;     /*!< Pending register                        Offset: 0x14 */
    } EXTI_RegDef_t;
    
    typedef struct
    {
    	volatile uint32_t CR1;        /*!< Control register 1                  Offset: 0x00 */
    	volatile uint32_t CR2;        /*!< Control register 2                  Offset: 0x04 */
    	volatile uint32_t SR;         /*!< Status register                     Offset: 0x08 */
    	volatile uint32_t DR;         /*!< Data register                       Offset: 0x0C */
    	volatile uint32_t CRCPR;      /*!< CRC polynomial register             Offset: 0x10 */
    	volatile uint32_t RXCRCR;     /*!< RX CRC register                     Offset: 0x14 */
    	volatile uint32_t TXCRCR;     /*!< TX CRC register                     Offset: 0x18 */
    	volatile uint32_t I2SCFGR;    /*!< I2S configuration register          Offset: 0x1C */
    	volatile uint32_t I2SPR;      /*!< I2S prescaler register              Offset: 0x20 */
    } SPI_RegDef_t;
    
    typedef struct
    {
    	volatile uint32_t MEMRMP;       /*!< Memory remap register                   Offset: 0x00 */
    	volatile uint32_t PMC;          /*!< Peripheral mode configuration register  Offset: 0x04 */
    	volatile uint32_t EXTICR[4];    /*!< External interrupt config registers     Offset: 0x08–0x14 */
    	uint32_t      RESERVED1[2];     /*!< Reserved                                Offset: 0x18–0x1C */
    	volatile uint32_t CMPCR;        /*!< Compensation cell control register      Offset: 0x20 */
    	uint32_t      RESERVED2[2];     /*!< Reserved                                Offset: 0x24–0x28 */
    	volatile uint32_t CFGR;         /*!< Configuration register                  Offset: 0x2C */
    } SYSCFG_RegDef_t;
    
    typedef struct
    {
    	volatile uint32_t CR1;        /*!< Control register 1                 Offset: 0x00 */
    	volatile uint32_t CR2;        /*!< Control register 2                 Offset: 0x04 */
    	volatile uint32_t OAR1;       /*!< Own address register 1             Offset: 0x08 */
    	volatile uint32_t OAR2;       /*!< Own address register 2             Offset: 0x0C */
    	volatile uint32_t DR;         /*!< Data register                      Offset: 0x10 */
    	volatile uint32_t SR1;        /*!< Status register 1                  Offset: 0x14 */
    	volatile uint32_t SR2;        /*!< Status register 2                  Offset: 0x18 */
    	volatile uint32_t CCR;        /*!< Clock control register             Offset: 0x1C */
    	volatile uint32_t TRISE;      /*!< TRISE register (max rise time)     Offset: 0x20 */
    	volatile uint32_t FLTR;       /*!< Filter register                    Offset: 0x24 */
    } I2C_RegDef_t;
    
    typedef struct
    {
    	volatile uint32_t SR;         /*!< Status register                    Offset: 0x00 */
    	volatile uint32_t DR;         /*!< Data register                      Offset: 0x04 */
    	volatile uint32_t BRR;        /*!< Baud rate register                 Offset: 0x08 */
    	volatile uint32_t CR1;        /*!< Control register 1                 Offset: 0x0C */
    	volatile uint32_t CR2;        /*!< Control register 2                 Offset: 0x10 */
    	volatile uint32_t CR3;        /*!< Control register 3                 Offset: 0x14 */
    	volatile uint32_t GTPR;       /*!< Guard time and prescaler register  Offset: 0x18 */
    } USART_RegDef_t;
    ```
    
5. Peripheral definitions (Peripheral base addresses typecasted to xxx_RegDef_t)
    
    ```c
    #define GPIOA  				((GPIO_RegDef_t*)GPIOA_BASEADDR)
    #define GPIOB  				((GPIO_RegDef_t*)GPIOB_BASEADDR)
    #define GPIOC  				((GPIO_RegDef_t*)GPIOC_BASEADDR)
    #define GPIOD  				((GPIO_RegDef_t*)GPIOD_BASEADDR)
    #define GPIOE  				((GPIO_RegDef_t*)GPIOE_BASEADDR)
    #define GPIOF  				((GPIO_RegDef_t*)GPIOF_BASEADDR)
    #define GPIOG  				((GPIO_RegDef_t*)GPIOG_BASEADDR)
    #define GPIOH  				((GPIO_RegDef_t*)GPIOH_BASEADDR)
    #define GPIOI  				((GPIO_RegDef_t*)GPIOI_BASEADDR)
    
    #define RCC 				  ((RCC_RegDef_t*)RCC_BASEADDR)
    #define EXTI				  ((EXTI_RegDef_t*)EXTI_BASEADDR)
    #define SYSCFG				((SYSCFG_RegDef_t*)SYSCFG_BASEADDR)
    
    #define SPI1  				((SPI_RegDef_t*)SPI1_BASEADDR)
    #define SPI2  				((SPI_RegDef_t*)SPI2_BASEADDR)
    #define SPI3  				((SPI_RegDef_t*)SPI3_BASEADDR)
    
    #define I2C1  				((I2C_RegDef_t*)I2C1_BASEADDR)
    #define I2C2  				((I2C_RegDef_t*)I2C2_BASEADDR)
    #define I2C3  				((I2C_RegDef_t*)I2C3_BASEADDR)
    
    #define USART1  			((USART_RegDef_t*)USART1_BASEADDR)
    #define USART2  			((USART_RegDef_t*)USART2_BASEADDR)
    #define USART3  			((USART_RegDef_t*)USART3_BASEADDR)
    #define UART4  				((USART_RegDef_t*)UART4_BASEADDR)
    #define UART5  				((USART_RegDef_t*)UART5_BASEADDR)
    #define USART6  			((USART_RegDef_t*)USART6_BASEADDR)
    ```
    
6. Clock enable/disable macros
    
    ```c
    #define GPIOA_PCLK_EN()  	(RCC->AHB1ENR |= (1 << 0))
    #define GPIOB_PCLK_EN()		(RCC->AHB1ENR |= (1 << 1))
    #define GPIOC_PCLK_EN()		(RCC->AHB1ENR |= (1 << 2))
    #define GPIOD_PCLK_EN()		(RCC->AHB1ENR |= (1 << 3))
    #define GPIOE_PCLK_EN()		(RCC->AHB1ENR |= (1 << 4))
    #define GPIOF_PCLK_EN()		(RCC->AHB1ENR |= (1 << 5))
    #define GPIOG_PCLK_EN()		(RCC->AHB1ENR |= (1 << 6))
    #define GPIOH_PCLK_EN()		(RCC->AHB1ENR |= (1 << 7))
    #define GPIOI_PCLK_EN()		(RCC->AHB1ENR |= (1 << 8))
    
    #define I2C1_PCLK_EN() 		(RCC->APB1ENR |= (1 << 21))
    #define I2C2_PCLK_EN() 		(RCC->APB1ENR |= (1 << 22))
    #define I2C3_PCLK_EN() 		(RCC->APB1ENR |= (1 << 23))
    
    #define SPI1_PCLK_EN() 		(RCC->APB2ENR |= (1 << 12))
    #define SPI2_PCLK_EN() 		(RCC->APB1ENR |= (1 << 14))
    #define SPI3_PCLK_EN() 		(RCC->APB1ENR |= (1 << 15))
    #define SPI4_PCLK_EN() 		(RCC->APB2ENR |= (1 << 13))
    
    #define USART1_PCCK_EN() 	(RCC->APB2ENR |= (1 << 4))
    #define USART2_PCCK_EN() 	(RCC->APB1ENR |= (1 << 17))
    #define USART3_PCCK_EN() 	(RCC->APB1ENR |= (1 << 18))
    #define UART4_PCCK_EN()  	(RCC->APB1ENR |= (1 << 19))
    #define UART5_PCCK_EN()  	(RCC->APB1ENR |= (1 << 20))
    #define USART6_PCCK_EN() 	(RCC->APB1ENR |= (1 << 5))
    
    #define SYSCFG_PCLK_EN() 	(RCC->APB2ENR |= (1 << 14))
    
    #define GPIOA_PCLK_DI()
    ...
    ```
    
7. Useful macros for all files
    
    ```c
    #define ENABLE 				    1
    #define DISABLE 			    0
    #define SET 				      ENABLE
    #define RESET 				    DISABLE
    #define GPIO_PIN_SET      SET
    #define GPIO_PIN_RESET    RESET
    #define FLAG_RESET        RESET
    #define FLAG_SET 			    SET
    ```
    
8. GPIO reset macros
    
    ```c
    #define GPIOA_REG_RESET()               do{ (RCC->AHB1RSTR |= (1 << 0)); (RCC->AHB1RSTR &= ~(1 << 0)); }while(0)
    #define GPIOB_REG_RESET()               do{ (RCC->AHB1RSTR |= (1 << 1)); (RCC->AHB1RSTR &= ~(1 << 1)); }while(0)
    #define GPIOC_REG_RESET()               do{ (RCC->AHB1RSTR |= (1 << 2)); (RCC->AHB1RSTR &= ~(1 << 2)); }while(0)
    #define GPIOD_REG_RESET()               do{ (RCC->AHB1RSTR |= (1 << 3)); (RCC->AHB1RSTR &= ~(1 << 3)); }while(0)
    #define GPIOE_REG_RESET()               do{ (RCC->AHB1RSTR |= (1 << 4)); (RCC->AHB1RSTR &= ~(1 << 4)); }while(0)
    #define GPIOF_REG_RESET()               do{ (RCC->AHB1RSTR |= (1 << 5)); (RCC->AHB1RSTR &= ~(1 << 5)); }while(0)
    #define GPIOG_REG_RESET()               do{ (RCC->AHB1RSTR |= (1 << 6)); (RCC->AHB1RSTR &= ~(1 << 6)); }while(0)
    #define GPIOH_REG_RESET()               do{ (RCC->AHB1RSTR |= (1 << 7)); (RCC->AHB1RSTR &= ~(1 << 7)); }while(0)
    #define GPIOI_REG_RESET()               do{ (RCC->AHB1RSTR |= (1 << 8)); (RCC->AHB1RSTR &= ~(1 << 8)); }while(0)
    ```
    

### X.IV.II Driver Header File

This is an example driver file for GPIOs.

1. Handler structure
    
    ```c
    typedef struct
    {
    	GPIO_RegDef_t *pGPIOx;       		    /*!< This holds the base address of the GPIO port to which the pin belongs >*/
    	GPIO_PinConfig_t GPIO_PinConfig;    /*!< This holds GPIO pin configuration settings >*/
    } GPIO_Handle_t;
    ```
    
2. Pin configuration structure
    
    ```c
    typedef struct
    {
    	uint8_t GPIO_PinNumber;
    	uint8_t GPIO_PinMode;			/*!< possible values from @GPIO_PIN_MODES >*/
    	uint8_t GPIO_PinSpeed;			/*!< possible values from @GPIO_PIN_SPEED >*/
    	uint8_t GPIO_PinPuPdControl;
    	uint8_t GPIO_PinOPType;
    	uint8_t GPIO_PinAltFunMode;
    } GPIO_PinConfig_t;
    ```
    
3. API function prototypes
    
    ```c
    void GPIO_PeriClockControl(GPIO_RegDef_t *pGPIOx, uint8_t EnorDi);
    
    void GPIO_Init(GPIO_Handle_t *pGPIOHandle);
    void GPIO_DeInit(GPIO_RegDef_t *pGPIOx);
    
    uint8_t GPIO_ReadFromInputPin(GPIO_RegDef_t *pGPIOx, uint8_t PinNumber);
    uint16_t GPIO_ReadFromInputPort(GPIO_RegDef_t *pGPIOx);
    void GPIO_WriteToOutputPin(GPIO_RegDef_t *pGPIOx, uint8_t PinNumber, uint8_t Value);
    void GPIO_WriteToOutputPort(GPIO_RegDef_t *pGPIOx, uint16_t Value);
    void GPIO_ToggleOutputPin(GPIO_RegDef_t *pGPIOx, uint8_t PinNumber);
    
    void GPIO_IRQInterruptConfig(uint8_t IRQNumber, uint8_t EnorDi);
    void GPIO_IRQPriorityConfig(uint8_t IRQNumber, uint32_t IRQPriority);
    void GPIO_IRQHandling(uint8_t PinNumber);
    ```
    
4. File specific macros
    
    ```c
    #define GPIO_PIN_NO_0  				0
    #define GPIO_PIN_NO_1  				1
    #define GPIO_PIN_NO_2  				2
    #define GPIO_PIN_NO_3  				3
    #define GPIO_PIN_NO_4  				4
    #define GPIO_PIN_NO_5  				5
    #define GPIO_PIN_NO_6  				6
    #define GPIO_PIN_NO_7  				7
    #define GPIO_PIN_NO_8  				8
    #define GPIO_PIN_NO_9  				9
    #define GPIO_PIN_NO_10  			10
    #define GPIO_PIN_NO_11 				11
    #define GPIO_PIN_NO_12  			12
    #define GPIO_PIN_NO_13 				13
    #define GPIO_PIN_NO_14 				14
    #define GPIO_PIN_NO_15 				15
    
    #define GPIO_MODE_IN 		0
    #define GPIO_MODE_OUT 		1
    #define GPIO_MODE_ALTFN 	2
    #define GPIO_MODE_ANALOG 	3
    #define GPIO_MODE_IT_FT     4
    #define GPIO_MODE_IT_RT     5
    #define GPIO_MODE_IT_RFT    6
    
    #define GPIO_OP_TYPE_PP   0
    #define GPIO_OP_TYPE_OD   1
    
    #define GPIO_SPEED_LOW			0
    #define GPIO_SPEED_MEDIUM		1
    #define GPIO_SPEED_FAST			2
    #define GPOI_SPEED_HIGH			3
    
    #define GPIO_NO_PUPD   		0
    #define GPIO_PIN_PU			1
    #define GPIO_PIN_PD			2
    ```
    

### X.IV.III Driver Source File

Function definition documentation can be used like that:

```c
/*********************************************************************
 * @fn      		  - GPIO_PeriClockControl
 *
 * @brief             - This function enables or disables peripheral clock for the given GPIO port
 *
 * @param[in]         - base address of the gpio peripheral
 * @param[in]         - ENABLE or DISABLE macros
 * @param[in]         -
 *
 * @return            -  none
 *
 * @Note              -  none

 */
```

1. API function initializations

```c
void GPIO_PeriClockControl(GPIO_RegDef_t *pGPIOx, uint8_t EnorDi)
{
	if(EnorDi == ENABLE)
	{
		if(pGPIOx == GPIOA)
		{
			GPIOA_PCLK_EN();
		}else if (pGPIOx == GPIOB)
		{
			GPIOB_PCLK_EN();
		}else if (pGPIOx == GPIOC)
		{
			GPIOC_PCLK_EN();
		}else if (pGPIOx == GPIOD)
		{
			GPIOD_PCLK_EN();
		}else if (pGPIOx == GPIOE)
		{
			GPIOE_PCLK_EN();
		}else if (pGPIOx == GPIOF)
		{
			GPIOF_PCLK_EN();
		}else if (pGPIOx == GPIOG)
		{
			GPIOG_PCLK_EN();
		}else if (pGPIOx == GPIOH)
		{
			GPIOH_PCLK_EN();
		}else if (pGPIOx == GPIOI)
		{
			GPIOI_PCLK_EN();
		}
	}
	else
	{
		//TODO
	}
}

void GPIO_Init(GPIO_Handle_t *pGPIOHandle)
{
	 uint32_t temp=0; //temp. register

	 //enable the peripheral clock

	 GPIO_PeriClockControl(pGPIOHandle->pGPIOx, ENABLE);

	//1 . configure the mode of gpio pin

	if(pGPIOHandle->GPIO_PinConfig.GPIO_PinMode <= GPIO_MODE_ANALOG)
	{
		//the non interrupt mode
		temp = (pGPIOHandle->GPIO_PinConfig.GPIO_PinMode << (2 * pGPIOHandle->GPIO_PinConfig.GPIO_PinNumber ) );
		pGPIOHandle->pGPIOx->MODER &= ~( 0x3 << (2 * pGPIOHandle->GPIO_PinConfig.GPIO_PinNumber)); //clearing
		pGPIOHandle->pGPIOx->MODER |= temp; //setting

	}else
	{
		//this part will code later . ( interrupt mode)
		if(pGPIOHandle->GPIO_PinConfig.GPIO_PinMode ==GPIO_MODE_IT_FT )
		{
			//1. configure the FTSR
			EXTI->FTSR |= ( 1 << pGPIOHandle->GPIO_PinConfig.GPIO_PinNumber);
			//Clear the corresponding RTSR bit
			EXTI->RTSR &= ~( 1 << pGPIOHandle->GPIO_PinConfig.GPIO_PinNumber);

		}else if (pGPIOHandle->GPIO_PinConfig.GPIO_PinMode ==GPIO_MODE_IT_RT )
		{
			//1 . configure the RTSR
			EXTI->RTSR |= ( 1 << pGPIOHandle->GPIO_PinConfig.GPIO_PinNumber);
			//Clear the corresponding RTSR bit
			EXTI->FTSR &= ~( 1 << pGPIOHandle->GPIO_PinConfig.GPIO_PinNumber);

		}else if (pGPIOHandle->GPIO_PinConfig.GPIO_PinMode == GPIO_MODE_IT_RFT )
		{
			//1. configure both FTSR and RTSR
			EXTI->RTSR |= ( 1 << pGPIOHandle->GPIO_PinConfig.GPIO_PinNumber);
			//Clear the corresponding RTSR bit
			EXTI->FTSR |= ( 1 << pGPIOHandle->GPIO_PinConfig.GPIO_PinNumber);
		}

		//2. configure the GPIO port selection in SYSCFG_EXTICR
		uint8_t temp1 = pGPIOHandle->GPIO_PinConfig.GPIO_PinNumber / 4 ;
		uint8_t temp2 = pGPIOHandle->GPIO_PinConfig.GPIO_PinNumber % 4;
		uint8_t portcode = GPIO_BASEADDR_TO_CODE(pGPIOHandle->pGPIOx);
		SYSCFG_PCLK_EN();
		SYSCFG->EXTICR[temp1] = portcode << ( temp2 * 4);

		//3 . enable the exti interrupt delivery using IMR
		EXTI->IMR |= 1 << pGPIOHandle->GPIO_PinConfig.GPIO_PinNumber;
	}

	//2. configure the speed
	temp = (pGPIOHandle->GPIO_PinConfig.GPIO_PinSpeed << ( 2 * pGPIOHandle->GPIO_PinConfig.GPIO_PinNumber) );
	pGPIOHandle->pGPIOx->OSPEEDR &= ~( 0x3 << ( 2 * pGPIOHandle->GPIO_PinConfig.GPIO_PinNumber)); //clearing
	pGPIOHandle->pGPIOx->OSPEEDR |= temp;

	//3. configure the pupd settings
	temp = (pGPIOHandle->GPIO_PinConfig.GPIO_PinPuPdControl << ( 2 * pGPIOHandle->GPIO_PinConfig.GPIO_PinNumber) );
	pGPIOHandle->pGPIOx->PUPDR &= ~( 0x3 << ( 2 * pGPIOHandle->GPIO_PinConfig.GPIO_PinNumber)); //clearing
	pGPIOHandle->pGPIOx->PUPDR |= temp;

	//4. configure the optype
	temp = (pGPIOHandle->GPIO_PinConfig.GPIO_PinOPType << pGPIOHandle->GPIO_PinConfig.GPIO_PinNumber );
	pGPIOHandle->pGPIOx->OTYPER &= ~( 0x1 << pGPIOHandle->GPIO_PinConfig.GPIO_PinNumber); //clearing
	pGPIOHandle->pGPIOx->OTYPER |= temp;

	//5. configure the alt functionality
	if(pGPIOHandle->GPIO_PinConfig.GPIO_PinMode == GPIO_MODE_ALTFN)
	{
		//configure the alt function registers.
		uint8_t temp1, temp2;

		temp1 = pGPIOHandle->GPIO_PinConfig.GPIO_PinNumber / 8;
		temp2 = pGPIOHandle->GPIO_PinConfig.GPIO_PinNumber  % 8;
		pGPIOHandle->pGPIOx->AFR[temp1] &= ~(0xF << ( 4 * temp2 ) ); //clearing
		pGPIOHandle->pGPIOx->AFR[temp1] |= (pGPIOHandle->GPIO_PinConfig.GPIO_PinAltFunMode << ( 4 * temp2 ) );
	}
}

void GPIO_DeInit(GPIO_RegDef_t *pGPIOx)
{
	if(pGPIOx == GPIOA)
	{
		GPIOA_REG_RESET();
	}else if (pGPIOx == GPIOB)
	{
		GPIOB_REG_RESET();
	}else if (pGPIOx == GPIOC)
	{
		GPIOC_REG_RESET();
	}else if (pGPIOx == GPIOD)
	{
		GPIOD_REG_RESET();
	}else if (pGPIOx == GPIOE)
	{
		GPIOE_REG_RESET();
	}else if (pGPIOx == GPIOF)
	{
		GPIOF_REG_RESET();
	}else if (pGPIOx == GPIOG)
	{
		GPIOG_REG_RESET();
	}else if (pGPIOx == GPIOH)
	{
		GPIOH_REG_RESET();
	}else if (pGPIOx == GPIOI)
	{
		GPIOI_REG_RESET();
	}
}

uint8_t GPIO_ReadFromInputPin(GPIO_RegDef_t *pGPIOx, uint8_t PinNumber)
{
   uint8_t value;

   value = (uint8_t )((pGPIOx->IDR  >> PinNumber) & 0x00000001 ) ;

   return value;
}

uint16_t GPIO_ReadFromInputPort(GPIO_RegDef_t *pGPIOx)
{
	uint16_t value;

	value = (uint16_t)pGPIOx->IDR;

	return value;
}

void GPIO_WriteToOutputPin(GPIO_RegDef_t *pGPIOx, uint8_t PinNumber, uint8_t Value)
{

	if(Value == GPIO_PIN_SET)
	{
		//write 1 to the output data register at the bit field corresponding to the pin number
		pGPIOx->ODR |= ( 1 << PinNumber);
	}else
	{
		//write 0
		pGPIOx->ODR &= ~( 1 << PinNumber);
	}
}

void GPIO_WriteToOutputPort(GPIO_RegDef_t *pGPIOx, uint16_t Value)
{
	pGPIOx->ODR  = Value;
}

void GPIO_ToggleOutputPin(GPIO_RegDef_t *pGPIOx, uint8_t PinNumber)
{
	pGPIOx->ODR  ^= ( 1 << PinNumber);
}

void GPIO_IRQInterruptConfig(uint8_t IRQNumber, uint8_t EnorDi)
{

	if(EnorDi == ENABLE)
	{
		if(IRQNumber <= 31)
		{
			//program ISER0 register
			*NVIC_ISER0 |= ( 1 << IRQNumber );

		}else if(IRQNumber > 31 && IRQNumber < 64 ) //32 to 63
		{
			//program ISER1 register
			*NVIC_ISER1 |= ( 1 << (IRQNumber % 32) );
		}
		else if(IRQNumber >= 64 && IRQNumber < 96 )
		{
			//program ISER2 register //64 to 95
			*NVIC_ISER2 |= ( 1 << (IRQNumber % 64) );
		}
	}else
	{
		if(IRQNumber <= 31)
		{
			//program ICER0 register
			*NVIC_ICER0 |= ( 1 << IRQNumber );
		}else if(IRQNumber > 31 && IRQNumber < 64 )
		{
			//program ICER1 register
			*NVIC_ICER1 |= ( 1 << (IRQNumber % 32) );
		}
		else if(IRQNumber >= 64 && IRQNumber < 96 )
		{
			//program ICER2 register
			*NVIC_ICER2 |= ( 1 << (IRQNumber % 64) );
		}
	}
}

void GPIO_IRQPriorityConfig(uint8_t IRQNumber,uint32_t IRQPriority)
{
	//1. first lets find out the ipr register
	uint8_t iprx = IRQNumber / 4;
	uint8_t iprx_section  = IRQNumber %4 ;

	uint8_t shift_amount = ( 8 * iprx_section) + ( 8 - NO_PR_BITS_IMPLEMENTED) ;

	*(  NVIC_PR_BASE_ADDR + iprx ) |=  ( IRQPriority << shift_amount );

}

void GPIO_IRQHandling(uint8_t PinNumber)
{
	//clear the exti pr register corresponding to the pin number
	if(EXTI->PR & ( 1 << PinNumber))
	{
		//clear
		EXTI->PR |= ( 1 << PinNumber);
	}

}
```
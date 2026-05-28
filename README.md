# uart — USART1 基础工程模板

基于 STM32F103C8T6（Blue Pill）的 USART1 初始化模板工程，由 STM32CubeMX 生成。

## 硬件平台

- **MCU:** STM32F103C8T6 (Cortex-M3, LQFP48)
- **开发板:** Blue Pill
- **时钟:** 8MHz HSI（无 PLL）
- **开发环境:** Keil MDK-ARM V5.32

## 外设使用

| 外设 | 配置 | 引脚 |
|------|------|------|
| USART1 | 115200 8N1 | PA9 (TX) / PA10 (RX) |

## 功能说明

CubeMX 生成的 USART1 初始化工程，主循环为空。适合作为 STM32F1 系列 UART 相关项目的起始模板。

## 用途

- UART 项目起始模板
- 验证开发环境与烧录流程
- 在此基础上添加自定义串口通信逻辑

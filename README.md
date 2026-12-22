# ADC scan of three channels with DMA

Converts three analog inputs again and again and lets DMA copy the results into an array, with no CPU work
after start-up.

| | |
|---|---|
| Board | STM32F407G-DISC1 (STM32F407VG), 168 MHz |
| ADC | ADC1 channels 1, 2 and 3 in scan mode, 8-bit, continuous conversion, 480-cycle sampling time |
| DMA | DMA2 stream 0, circular, byte to byte |
| Pins | PA1, PA2, PA3 (analog inputs, 0 to 3.3 V) |
| Tools | STM32CubeIDE, CubeMX 6.14, STM32Cube FW_F4 1.28.2 |

## How it works

`HAL_ADC_Start_DMA(&hadc1, (uint32_t *) adc_value, 3)` is called once. The ADC converts channel 1, 2 and 3 in
turn, and the circular DMA stream writes the three 8-bit results into `adc_value[0]`, `[1]` and `[2]`, then
starts over at `[0]`. The main loop is empty.

## Run it

1. In STM32CubeIDE: File › Import › Existing Projects into Workspace, and select this folder.
2. Connect voltages between 0 and 3.3 V to PA1, PA2 and PA3.
3. Build, debug, and add `adc_value` to Live Expressions (0 to 255 for 0 to 3.3 V).

Previous step: [continuous mode with an interrupt](https://github.com/EaindrayMFU26/ADC_single-conv-continuous_interrupt).

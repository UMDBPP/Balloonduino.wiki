| Device          | Function           | Interface | Address |
|-----------------|--------------------|-----------|---------|
| MCP9808         | Temperature 1      | i2c       | 0x1A    |
| MCP9808         | Temperature 2      | i2c       | 0x1B    |
| ADS1015         | Analog-to-Digital  | i2c       | 0x4A    |
| TCA9535         | IO Expander        | i2c       | 0x27    |
| SSCMNNN030PA2A3 | Pressure Sensor    | i2c       | 0x28    |
| BNO055          | Orientation and IMU| i2c       | 0x29    |
| DS1307          | Real Time Clock    | i2c       | 0x68    |
| BME280          | Pressure Sensor    | i2c       | 0x76    |


| Device   | Signal       | Expander channel |
|----------|--------------|------------------|
| LTC3111  | PWM/SYNC     | P00              |
| Micro SD | SD_CD        | P01              |
| BNO055   | BNO055_INT   | P02              |
| BNO055   | BNO055_RESET | P03              |
| XBEE     | XBEE_RESET   | P04              |
| XBEE     | XBEE_DTR     | P05              |
| XBEE     | XBEE_CTS     | P06              |
| XBEE     | XBEE_RTS     | P07              |
| ADS1015  | ADC_ALRT     | P10              |
| MCP9808  | T1_ALRT      | P11              |
| MCP9808  | T2_ALRT      | P12              |


| Signal      | Pin |
|-------------|-----|
| 5V          | 1   |
| GND         | 3   |
| Ext Therm 1 | 2   |
| Ext Therm 2 | 4   |
| PWR Switch  | 5   |
| VIN         |     |
| LED L       |     |
| SDA         |     |
| SCL         |     |
| INPUT       |     |
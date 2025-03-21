DShot has special commands. For more info, visit [DShot - the missing Handbook](https://brushlesswhoop.com/dshot-and-bidirectional-dshot/#frame-structure).

To send these commands, there are two functions: `sendRaw11Bit` and `sendRaw12Bit`. In X1 mode, they require a uint16_t to be passed, in X4 mode, they need a 4-element uint16_t array, one value for each ESC (4 elements regardless of the actual assigned pin count!). `sendRaw11Bit` always sets the telemetry bit, because that is required for some commands. When you use `sendRaw12Bit`, you can decide that yourself by shifting the data one bit to the left, and then appending the telemetry bit (xxxx dddd dddd dddt where d is data, t is telemetry request bit and x is ignored).

You can access the special commands using the DSHOT_CMD_ prefixed constants. Available values are:
 * DSHOT_CMD_MOTOR_STOP = 0
 * DSHOT_CMD_BEACON1
 * DSHOT_CMD_BEACON2
 * DSHOT_CMD_BEACON3
 * DSHOT_CMD_BEACON4
 * DSHOT_CMD_BEACON5
 * DSHOT_CMD_ESC_INFO
 * DSHOT_CMD_SPIN_DIRECTION_1
 * DSHOT_CMD_SPIN_DIRECTION_2
 * DSHOT_CMD_3D_MODE_OFF
 * DSHOT_CMD_3D_MODE_ON
 * DSHOT_CMD_SETTINGS_REQUEST
 * DSHOT_CMD_SAVE_SETTINGS
 * DSHOT_CMD_EXTENDED_TELEMETRY_ENABLE
 * DSHOT_CMD_EXTENDED_TELEMETRY_DISABLE = 14
 * DSHOT_CMD_SPIN_DIRECTION_NORMAL = 20
 * DSHOT_CMD_SPIN_DIRECTION_REVERSED
 * DSHOT_CMD_LED0_ON
 * DSHOT_CMD_LED1_ON
 * DSHOT_CMD_LED2_ON
 * DSHOT_CMD_LED3_ON
 * DSHOT_CMD_LED0_OFF
 * DSHOT_CMD_LED1_OFF
 * DSHOT_CMD_LED2_OFF
 * DSHOT_CMD_LED3_OFF
 * DSHOT_CMD_AUDIO_STREAM_MODE_ON_OFF
 * DSHOT_CMD_SILENT_MODE_ON_OFF = 31
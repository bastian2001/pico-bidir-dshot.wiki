The library uses completely asynchronous functions. That means, when you use `sendThrottle(s)`, `sendRaw11Bit` or `sendRaw12Bit`, the data is sent to the PIO, and from then on the PIO is completely self-contained: No CPU interrupt or supervision needed. The PIO sends the data with the correct bit timings automatically, no need for the CPU to wait for it to complete. In case of bidirectional DShot, the return packet (eRPM telemetry, and also EDT frames) is also received completely automatically and buffered in the PIO buffer. That means that you need to wait manually (or do other operations) between the packets. How long? Let's find out.

## Normal DShot

For normal DShot the calculation is pretty simple. One frame is always 16 bit, and one bit is e.g. 3.33µs for DShot300. I.e. one frame is 53.3µs. Add some safety margin (let's say 25%), so you should have about 67µs between each DShot300 `sendXyz` command. When you send data back to back, the signal will be corrupted because the ESC cannot find out when packets start or end. Take the following table as a guidance.

| DShot-Speed | Bit time (µs) | Frame time (µs) | Recommended min time between function calls (µs) | Recommended maximum update rate (Hz) |
|-------------|---------------|-----------------|--------------------------------------------------|--------------------------------------|
| 150         | 6.67          | 106.7           | 134                                              | 7500                                 |
| 300         | 3.33          | 53.3            | 67                                               | 15000                                |
| 600         | 1.67          | 26.7            | 33                                               | 30000                                |
| 1200        | 0.83          | 13.3            | 17                                               | 60000                                |

For more info, visit [DShot - the missing Handbook](https://brushlesswhoop.com/dshot-and-bidirectional-dshot/#frame-structure)

## Bidirectional DShot

### Time between sending packets

Bidirectional DShot is a bit more tricky. The return packet (eRPM, voltage etc.) is sent on the same line as the initial packet. The return packet has the same duration as the initial packet, and there is a ~30µs (regardless of DShot speed) break between the TX and the RX packet. This break exists so the ESC has time to switch from RX to TX, and the flight controller has time to switch from TX to RX. While the RP2040 with PIO can switch in less than 1µs, we cannot exploit that potential here, because the protocol is defined differently :(

Furthermore, the ESC is not ready to receive a packet right after it sent out the eRPM packet. So we need to wait another ~30µs for the ESC to reliably switch over to receiving a packet again.

To wrap up: Each frame has a flexible part (2x frame time), and a fixed part (2x 30µs), before we can send the next packet. That results in these timings:

| DShot-Speed | Frame time | Min spacing (2x frame + 2x 30µs) | Recommended maximum update rate |
|-------------|------------|----------------------------------|---------------------------------|
| 300         | 53.3 µs    | 167 µs                           | 6000 Hz                         |
| 600         | 26.7 µs    | 113 µs                           | 8850 Hz                         |
| 1200        | 13.3 µs    | 87 µs                            | 11500 Hz                        |

You can notice two things:
- DShot150 is no longer there. That is because Bidirectional DShot does not support 150kBaud. The library allows this, but it is strongly discouraged and will not work on most ESCs.
- The gains from higher frequencies are not as strong. Because of the fixed 60µs that we have to wait in total (that are independent of the DShot speed), the gains by increasing the speed are not as strong. DShot1200 is not even twice as fast as DShot300. There's nothing we can do about it, as the protocol is defined this way. The RP2040/RP2350 supports faster sending and receiving, but it is just forbidden. If the ESC somehow responds to the packet earlier though, the library will still accept that (and it also allows you to send quicker).

For more info, visit [DShot - the missing Handbook](https://brushlesswhoop.com/dshot-and-bidirectional-dshot/#frame-structure)

### Time from sending to telemetry available

The telemetry will be available roughly 30µs (time between ESC's RX and TX) + 2x frame time (once for the packet, and once for the eRPM data). That means, when using DShot300, you can expect the telemetry packet to be available roughly 137µs, for DShot600 it's roughly 83µs and for DShot1200 it's roughly 57µs after you have called `sendXyz`.

You can check whether telemetry is available using the `checkTelemetryAvailable()` function. This function does not indicate a healthy packet, but it shows you _that_ a return packet was received. Be reminded though that in case the throttle packet was delivered corrupted to the ESC (e.g. electrical noise), you may not return a telemetry packet. Same goes when you send throttle packets in too quick succession, or when the ESC is not powered up yet. So you should not stall your code using this function, and you should always have a timeout.

You can also just use the `getTelemetryErpm`, `getTelemetryPacket` or `getTelemetryRaw` functions to get the return packet. It is safe to call them when no packet is available, or when the packet is corrupted (CRC bad). They all return a `BidirDshotTelemetryType` to tell you whether there was a packet, if it was healthy and which packet type (RPM, voltage etc.)
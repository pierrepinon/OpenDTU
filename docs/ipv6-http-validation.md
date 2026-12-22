# HTTP over IPv6 validation

This branch adds a validation procedure only. It does not change the web server or claim that an on-device test has passed.

## Source inspection

The firmware build uses ESPAsyncWebServer 3.12.1 with AsyncTCP 3.5.0. OpenDTU constructs the server with `AsyncWebServer(HTTP_PORT)` in `src/WebApi.cpp`. ESPAsyncWebServer delegates that constructor to `AsyncServer(uint16_t)`.

In AsyncTCP 3.5.0, the default constructor sets `IPADDR_TYPE_ANY` when lwIP has both IPv4 and IPv6 enabled. `AsyncServer::begin()` passes that type to `tcp_new_ip_type()` before `tcp_bind()` and `tcp_listen_with_backlog()`. In lwIP, `IPADDR_TYPE_ANY` means dual-stack IPv4 and IPv6. The ESP32 SDK used by this build also has `CONFIG_LWIP_IPV6=1` and `CONFIG_LWIP_IPV6_AUTOCONFIG=1`.

This is evidence that the existing listener is intended to accept both address families. It is not a substitute for testing the firmware on an ESP32. Do not replace the default bind with an IPv6-only `::` bind without preserving and testing IPv4.

## Test procedure

1. Build and flash the firmware only with the device owner's approval. Connect the ESP32 to a network that advertises an IPv6 prefix with the autonomous flag set for SLAAC.
2. Read the serial log. The `WiFi got IPv6:` message can appear once for the link-local address and again for the SLAAC address. Use the global or unique-local SLAAC address for the HTTP test; a link-local address also requires an interface zone on the client.
3. From a client allowed by the network firewall to reach the ESP32, replace `<address>` with that SLAAC address and run:

   ```sh
   ping -6 -c 3 '<address>'
   curl -6 --noproxy '*' -v --connect-timeout 5 "http://[<address>]/"
   ```

   An HTTP 401 response is sufficient to prove that the web server accepted the IPv6 connection; authentication is a separate check.

4. Repeat the request over IPv4 to check that the change has not regressed the existing listener:

   ```sh
   curl -4 --noproxy '*' -v --connect-timeout 5 'http://<ipv4-address>/'
   ```

5. If ping succeeds but HTTP fails, capture the client and AP/router traffic for TCP port 80 and record whether the IPv6 SYN receives a SYN-ACK. Check the exact AsyncTCP version and listener configuration before changing application code. MQTT is outside the scope of this procedure.

## Result

- Build reviewed: `generic_esp32` with the IPv6 SLAAC changes.
- On-device SLAAC address: not tested here.
- HTTP over IPv6: not tested here.
- HTTP over IPv4 after the change: not tested here.
- Firewall and routing: must be checked on the target network; a local ULA address does not provide Internet exposure by itself.

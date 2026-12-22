# HTTP over IPv6 validation

This document provides validation procedures for HTTP and the WebUI SLAAC field. It does not change the TCP listener bind or claim that an on-device test has passed.

## Source inspection

The firmware build uses ESPAsyncWebServer 3.12.1 with AsyncTCP 3.5.0. OpenDTU constructs the server with `AsyncWebServer(HTTP_PORT)` in `src/WebApi.cpp`. ESPAsyncWebServer delegates that constructor to `AsyncServer(uint16_t)`.

In AsyncTCP 3.5.0, the default constructor sets `IPADDR_TYPE_ANY` when lwIP has both IPv4 and IPv6 enabled. `AsyncServer::begin()` passes that type to `tcp_new_ip_type()` before `tcp_bind()` and `tcp_listen_with_backlog()`. In lwIP, `IPADDR_TYPE_ANY` means dual-stack IPv4 and IPv6. The ESP32 SDK used by this build also has `CONFIG_LWIP_IPV6=1` and `CONFIG_LWIP_IPV6_AUTOCONFIG=1`.

The cumulative firmware also stores global and unique-local addresses received in `GOT_IP6` events and exposes the latest one as `network_ipv6` in `/api/network/status`. The WebUI displays it as **IPv6 Address (SLAAC)**, or `—` when no address is available. The value is cleared on Wi-Fi disconnection.

### IPv6 diagnostic fields

`/api/network/status` also exposes the following fields to distinguish activation failures from missing SLAAC responses:

- `ipv6_enable_result`: the result of the most recent activation attempt: `-1` when activation has not been attempted, `0` when it failed, and `1` when it succeeded.
- `ipv6_linklocal`: the current Wi-Fi STA link-local address, or an empty string when unavailable.
- `network_ipv6`: the latest global or unique-local address received through `GOT_IP6`, or an empty string when unavailable.
- `last_got_ip6_ms`: the `millis()` timestamp of the latest `GOT_IP6` event of any address type, or `0` when no event has occurred since boot.

IPv6 activation is event-driven: `tryEnableIpv6()` runs on `STA_CONNECTED` and retries on `GOT_IP`, because `esp_netif_create_ip6_linklocal()` requires `netif_is_up()`. `applyConfig()` no longer attempts activation while the netif is down.

IPv6 text is formatted according to RFC 5952: leading zeros in each group are removed, and the first longest run of at least two zero groups is replaced by `::`. For example, `fd7a:0001:0001:0003:2a05:a5ff:fee1:d0a8` is displayed as `fd7a:1:1:3:2a05:a5ff:fee1:d0a8`, and `fe80:0000:0000:0000:2a05:a5ff:fee1:d0a8` as `fe80::2a05:a5ff:fee1:d0a8`.

| Observed state | Interpretation |
| --- | --- |
| `ipv6_enable_result = 0` | IPv6 activation failed |
| `last_got_ip6_ms = 0` | No `GOT_IP6` event since boot: check activation, netif state and event delivery |
| Activation succeeded but `ipv6_linklocal` is empty (outside Ethernet / WiFi NULL mode) | Link-local/netif creation failed |
| Link-local present but `network_ipv6` is empty (outside a disconnection) | RA reception or SLAAC is failing |
| `network_ipv6` is present but the WebUI is empty | Storage or API presentation issue |

A nonzero `last_got_ip6_ms` with only a link-local address points toward RA reception or SLAAC rather than activation. Always interpret it together with the current connection state, because `network_ipv6` is cleared on disconnection.

This is evidence that the existing listener is intended to accept both address families. It is not a substitute for testing the firmware on an ESP32. Do not replace the default bind with an IPv6-only `::` bind without preserving and testing IPv4.

## Test procedure

1. Build and flash the firmware only with the device owner's approval. Connect the ESP32 to a network that advertises an IPv6 prefix with the autonomous flag set for SLAAC.
2. Read the serial log. The `WiFi got IPv6:` message can appear once for the link-local address and again for the SLAAC address. Use the global or unique-local SLAAC address for the HTTP test; a link-local address also requires an interface zone on the client.
3. Open **Network Information** in the WebUI and reload it. Confirm that **IPv6 Address (SLAAC)** matches the global or unique-local address from the serial log, and that `/api/network/status` contains the same `network_ipv6` value. Before an address is received, or after a disconnection, the field must be empty in the API and display `—` in the WebUI.
4. From a client allowed by the network firewall to reach the ESP32, replace `<address>` with that SLAAC address and run:

   ```sh
   ping -6 -c 3 '<address>'
   curl -6 --noproxy '*' -v --connect-timeout 5 "http://[<address>]/"
   ```

   An HTTP 401 response is sufficient to prove that the web server accepted the IPv6 connection; authentication is a separate check.

5. Repeat the request over IPv4 to check that the change has not regressed the existing listener:

   ```sh
   curl -4 --noproxy '*' -v --connect-timeout 5 'http://<ipv4-address>/'
   ```

6. If ping succeeds but HTTP fails, capture the client and AP/router traffic for TCP port 80 and record whether the IPv6 SYN receives a SYN-ACK. Check the exact AsyncTCP version and listener configuration before changing application code. MQTT is outside the scope of this procedure.

## Result

- Build reviewed: `generic_esp32` with the cumulative changes.
- On-device SLAAC address and WebUI field: not tested here.
- HTTP over IPv6: not tested here.
- HTTP over IPv4 after the change: not tested here.
- Firewall and routing: must be checked on the target network; a local ULA address does not provide Internet exposure by itself.

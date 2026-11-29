# LwESP — Lightweight ESP-AT parser for embedded systems

[![Release](https://img.shields.io/github/v/release/MaJerle/lwesp)](https://github.com/MaJerle/lwesp/releases)
[![PlatformIO Registry](https://badges.registry.platformio.org/packages/majerle/library/LwESP.svg)](https://registry.platformio.org/libraries/majerle/LwESP)
[![License: MIT](https://img.shields.io/github/license/MaJerle/lwesp)](LICENSE)
[![Documentation](https://img.shields.io/badge/docs-docs.majerle.eu-blue)](https://docs.majerle.eu/projects/lwesp/)

LwESP is a lightweight library that adds Wi-Fi to any microcontroller by talking to an Espressif ESP8266, ESP32 or ESP32-series (C2/C3/C6) module
over UART (or SPI) using AT commands. The module runs the official [AT commands (esp-at)](https://github.com/espressif/esp-at) firmware from Espressif Systems,
while LwESP, written in C11, gives the host a clean API for Wi-Fi station and access point, TCP/UDP/SSL connections, DNS, SNTP, MQTT and an HTTP server.
Its main targets are embedded devices like ARM Cortex-M, AVR and PIC, but it works under Windows, Linux and macOS too.

**[📖 Documentation](https://docs.majerle.eu/projects/lwesp/)** · **[Changelog](CHANGELOG.md)** · **[Releases](https://github.com/MaJerle/lwesp/releases)**

## Features

- Written in C (C11), compatible with `stdint.h` data types
- Supports latest ESP32, ESP32-C2, ESP32-C3, ESP32-C6 & ESP8266 AT software from Espressif Systems
- Platform independent and easy to port
  - Library is developed under Win32 platform
  - Available examples for ARM Cortex-M, Win32 or POSIX (mostly Linux) platforms
- Allows different configurations to optimize user requirements
- Supports operating-system implementations with advanced inter-thread communication (or RTOS)
  - Currently only OS mode is supported
  - Uses `2` different threads to process user input and received data
    - Producer thread collects user commands from application threads and starts command execution
    - Process thread processes received data from the ESP device
- Netconn-based sequential API for connections in client and server mode
- Includes several applications built on top of the library
  - HTTP server with dynamic files (file system) support
  - MQTT client
- Embeds other AT features, such as WPS management, custom DNS setup, hostname for DHCP, and ping
- Optional IPv6 support
- mDNS, SNTP time sync and SmartConfig provisioning modules
- System flash and manufacturing NVS read/write/erase access
- Optional CLI module with ready-made commands for common operations
- User friendly MIT license

## Quick start

```c
#include <stdio.h>
#include "lwesp/lwesp.h"
#include "lwesp/lwesp_netconn.h"

/* Global event callback */
static lwespr_t
prv_lwesp_evt(lwesp_evt_t* evt) {
    switch (lwesp_evt_get_type(evt)) {
        case LWESP_EVT_WIFI_GOT_IP: printf("Wi-Fi connected, IP assigned\r\n"); break;
        default: break;
    }
    return lwespOK;
}

/* Application thread */
void
app_thread(void const* arg) {
    lwesp_netconn_p client;
    (void)arg;

    /* Initialize library and connect to access point, blocking mode */
    lwesp_init(prv_lwesp_evt, 1);
    lwesp_sta_join("my_ssid", "my_password", NULL, NULL, NULL, 1);

    /* Connect to a server and send data with the sequential netconn API */
    client = lwesp_netconn_new(LWESP_NETCONN_TYPE_TCP);
    if (lwesp_netconn_connect(client, "example.com", 80) == lwespOK) {
        static const char req[] = "GET / HTTP/1.1\r\nHost: example.com\r\nConnection: close\r\n\r\n";
        lwesp_netconn_write(client, req, sizeof(req) - 1);
        lwesp_netconn_flush(client);
        /* Use lwesp_netconn_receive() to read the response */
        lwesp_netconn_close(client);
    }
    lwesp_netconn_delete(client);
}
```

The netconn API requires `LWESP_CFG_NETCONN` to be enabled in the configuration.
Complete examples for Win32, POSIX and STM32 are in [examples](examples), with shared application code in [snippets](snippets).

## Porting

LwESP needs two platform-specific parts:

- **Low-level driver**: sends AT commands to the ESP device and passes received data to the library, typically over UART with DMA
- **System functions**: threads, mutexes, semaphores and message queues of your operating system

Ready-made implementations are in [lwesp/src/system](lwesp/src/system): low-level drivers for STM32, Win32 and POSIX,
and system ports for CMSIS-OS, FreeRTOS, ThreadX, POSIX and Win32. See _Porting guide_ in the [documentation](https://docs.majerle.eu/projects/lwesp/) for details.

## Configuration

Enabled modules (netconn, MQTT, HTTP server, IPv6, ...), buffer sizes and timeouts are configured in the `lwesp_opts.h` file.
Copy [lwesp/src/include/lwesp/lwesp_opts_template.h](lwesp/src/include/lwesp/lwesp_opts_template.h) to your project, rename it to `lwesp_opts.h`,
and override the defaults listed in [lwesp_opt.h](lwesp/src/include/lwesp/lwesp_opt.h).
See _Getting started_ in the [documentation](https://docs.majerle.eu/projects/lwesp/) for details.

## Add to your project

### CMake

```cmake
set(LWESP_OPTS_FILE ${CMAKE_CURRENT_LIST_DIR}/lwesp_opts.h) # Optional, default options are used otherwise
set(LWESP_SYS_PORT "cmsis_os")                              # One of: cmsis_os, freertos, posix, threadx, win32
add_subdirectory(path/to/lwesp/lwesp)
target_link_libraries(${PROJECT_NAME} PRIVATE lwesp lwesp_api lwesp_apps)
```

`lwesp_api` adds the netconn API and `lwesp_apps` adds the applications (HTTP server, MQTT client, CLI). Both can be left out if not needed.
Add a low-level driver from `lwesp/src/system/`, or your own, to your project sources.
Optional compiler options and definitions can be set with `LWESP_COMPILE_OPTIONS` and `LWESP_COMPILE_DEFINITIONS`, see [lwesp/library.cmake](lwesp/library.cmake).

### Any other build system

1. Copy the `lwesp` folder to your project
2. Add `lwesp/src/include` and the system port folder `lwesp/src/include/system/port/<port>` to the include path
3. Add the source files from `lwesp/src/lwesp/` to the build, and optionally `lwesp/src/api/` and `lwesp/src/apps/`
4. Add a low-level driver and a system port from `lwesp/src/system/`, or write your own
5. Create `lwesp_opts.h` in a folder on the include path (see [Configuration](#configuration))

### PlatformIO

LwESP is available in the [PlatformIO Registry](https://registry.platformio.org/libraries/majerle/LwESP). Add it to your `platformio.ini`:

```ini
lib_deps =
    majerle/LwESP
```

## Contribute

Fresh contributions are always welcome. Simple instructions to proceed:

1. Fork Github repository
2. Follow [C style & coding rules](https://github.com/MaJerle/c-code-style) and use `clang-format` to format the code
3. Create a pull request to `develop` branch with new features or bug fixes

Alternatively you may:

1. Report a bug
2. Ask for a feature request

## License

LwESP is released under the [MIT license](LICENSE).

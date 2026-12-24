# C++ and firmware refresher

Keep this brief while Go is your starting point. Learn enough embedded terminology to discuss the boundary between hardware and a cloud or mobile service. C++ came up in the meeting, and the specific devices, toolchains, and firmware assignments are open.

- **Lifetime and ownership.** RAII ties resource cleanup to an object's lifetime. Use values and references where possible, and `std::unique_ptr` for exclusive dynamic ownership. An owning object may hold a device handle that it releases on destruction.
- **Memory and timing.** Embedded environments can have small memory budgets and deadlines. Understand stack size, heap allocations, fixed-size buffers, and the time a handler can block.
- **Device I/O.** Learn the roles of a driver, interrupts, and an event loop or RTOS task. Keep interrupt handling short and hand longer work to a task. The target determines which operations are safe.
- **Device lifecycle.** Walk through boot, connectivity, health reporting, update, and recovery. A watchdog can recover a stuck process or device. A robust update procedure accounts for loss of power and a failed boot.
- **Testing.** Isolate hardware behind an interface so most logic can run with fakes on a host, then validate timing and peripheral behavior on the device.

[C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines) · [FreeRTOS documentation](https://www.freertos.org/Documentation/00-Overview)

## Exercise

Model a fictional badge printer as `offline`, `ready`, `printing`, or `paper_out`. Test connectivity loss and retry using a fake device, and identify which behavior needs real hardware. Explain what the UI should display when a visit was approved but the badge could not print.

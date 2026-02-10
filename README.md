# Qt C++ CPU Usage Monitor

Console app that prints CPU usage every 30 seconds (Windows).

## Build

From the `QtCppCpuusage` folder:

```bash
qmake
make
```

Or with Qt Creator: open `QtCppCpuusage.pro` and build (Ctrl+B).

## Run

```bash
./QtCppCpuusage
# or on Windows:
QtCppCpuusage.exe
```

Press **Ctrl+C** to exit.

## Requirements

- Qt 5 or Qt 6 (Core module only, no GUI)
- Windows (CPU usage uses `GetSystemTimes`; other platforms need a different implementation)

# IoTUtilities

Utility library for Arduino / ESP8266 IoT projects.  
Provides a lightweight elapsed-time timer, an execution-time profiler, and string/JSON formatting helpers.

---

## Contents

| Class / Namespace | File | Description |
|---|---|---|
| `Timer` | `src/Timer.h` / `.cpp` | Configurable elapsed-time check with auto-restart |
| `MeasureTime` | `src/Timer.h` | Lightweight profiling helper — measures code-section duration |
| `StringUtil` | `src/StringUtil.h` / `.cpp` | Number, date/time, and JSON property formatting |

---

## Timer

```cpp
#include <Timer.h>

Timer sensorTimer(5000);  // fires every 5 s

void loop()
{
    if (sensorTimer.elapsed())
    {
        // runs once every 5 000 ms
    }
}
```

### API

| Method | Description |
|---|---|
| `Timer(unsigned long defaultTimeSpan)` | Constructor — sets the default interval in ms |
| `bool elapsed(unsigned long timeSpan = 0)` | Returns `true` (and auto-restarts) when the interval has passed; pass a non-zero `timeSpan` to override the default for that call only |
| `void restart()` | Manually reset the start point to `millis()` |
| `unsigned long lastUpdateTime() const` | Returns the `millis()` value of the last restart |
| `void setDefaultTimeSpan(unsigned long ms)` | Change the default interval at runtime |

---

## MeasureTime

```cpp
#include <Timer.h>

MeasureTime mt;
doSomethingExpensive();
Serial.println(mt.stop());  // prints elapsed ms
```

### API

| Method | Description |
|---|---|
| `MeasureTime()` | Captures `millis()` on construction |
| `void start()` | Re-captures the start timestamp |
| `unsigned long stop() const` | Returns milliseconds elapsed since the last `start()` / construction |

---

## StringUtil

```cpp
#include <StringUtil.h>

String s;
StringUtil::formatTime(s, now());   // "14:05:09"
StringUtil::formatDate(s, now());   // "14:05:09 07.05.2025"
```

### Formatting functions

| Function | Description |
|---|---|
| `format(str, number, digits=2)` | Append an integer with leading-zero padding |
| `formatTime(str, t)` | Append `HH:MM:SS` from a `time_t` |
| `formatDate(str, t)` | Append `DD.MM.YYYY` from a `time_t` |
| `formatDate(str, day, month, year)` | Append `DD.MM.YYYY` from explicit integers |
| `formatValue(str, value, pgm_units[], count, digit=2)` | Scale a float against a PROGMEM `UnitData` table and append best-fit value + unit |
| `printTime(pr, t)` | Write `HH:MM:SS` to any `Print` instance |
| `printDate(pr, t)` | Write `DD.MM.YYYY` to any `Print` instance |

### JSON helpers

Six overloads of `addJSONObjProp()` append a `"key":value` pair to a `String`.  
A leading comma is added automatically unless `isFirst` is `true`.

```cpp
String json = "{";
StringUtil::addJSONObjProp(json, F("temp"),  22.5,  1, true);
StringUtil::addJSONObjProp(json, F("humid"), 60);
json += "}";
// {"temp":22.5,"humid":60}
```

Supported value types: `const String&`, `double`, `int`, `unsigned int`, `long`, `unsigned long`.

### UnitData (formatValue)

```cpp
static const StringUtil::UnitData PROGMEM kUnits[] = {
    { F(" kB"), 1024.0f },
    { F(" B"),  0.0f    },   // fallback — must be last
};
StringUtil::formatValue(str, bytes, kUnits, 2);
```

---

## License

MIT — see [LICENSE](LICENSE).

# FreeRTOS auf dem Raspberry Pi Pico
### Ein praktischer Einstieg in Echtzeit-Multitasking mit dem RP2040

Dieses Buch führt dich Schritt für Schritt in die Welt von FreeRTOS auf dem Raspberry Pi Pico ein. Du lernst, wie du mehrere Aufgaben parallel ablaufen lässt, sie sicher miteinander kommunizieren lässt und dabei beide Kerne des RP2040 effizient nutzt.

Alles ist so geschrieben, dass du die Konzepte direkt verstehen und nachbauen kannst. Die Beispiele sind bewusst einfach gehalten – meist nur ein paar LEDs – damit der Fokus klar auf FreeRTOS liegt.

---

## Inhaltsverzeichnis

1. [Grundlagen und Setup](#1-grundlagen-und-setup)
2. [Was ist FreeRTOS?](#2-was-ist-freertos)
3. [Tasks – Die Bausteine des Multitaskings](#3-tasks--die-bausteine-des-multitaskings)
4. [Semaphoren – Ressourcen schützen und synchronisieren](#4-semaphoren--ressourcen-schützen-und-synchronisieren)
5. [Queues – Arbeit sauber weitergeben](#5-queues--arbeit-sauber-weitergeben)
6. [Message Buffers – Variable Nachrichten](#6-message-buffers--variable-nachrichten)
7. [Beide Kerne nutzen: Multicore und SMP](#7-beide-kerne-nutzen-multicore-und-smp)
8. [Fortgeschrittene Themen](#8-fortgeschrittene-themen)
9. [Zusammenfassung und nächste Schritte](#9-zusammenfassung-und-nächste-schritte)

---

## 1. Grundlagen und Setup

### Was du brauchst

- Raspberry Pi Pico oder Pico W (mit angelöteten Header-Pins)
- Breadboard, Jumper-Kabel
- Ein paar LEDs (z. B. rot, grün, blau) und 75-Ω-Widerstände
- USB-Kabel (Micro-USB)
- Computer mit Pico-SDK, CMake und einem C/C++-Compiler

**Merksatz:** Für die meisten Beispiele reicht eine einzige externe LED an GPIO 2 über einen 75-Ω-Widerstand nach Masse. So funktionieren die Programme auf fast allen RP2040-Boards, unabhängig davon, ob und wie die Onboard-LED angeschlossen ist.

### FreeRTOS einbinden (empfohlener Weg)

Du musst FreeRTOS **nicht** forken. Der saubere und übliche Weg ist ein **Git-Submodul**.

1. Erstelle dein Projekt und wechsle in den Ordner.
2. Binde den FreeRTOS-Kernel als Submodul ein:

```bash
git submodule add https://github.com/FreeRTOS/FreeRTOS-Kernel.git lib/FreeRTOS-Kernel
cd lib/FreeRTOS-Kernel
git checkout V11.2.0          # oder eine neuere Version
cd ../..
```

3. Optional: Community-Port für RP2040 (wird meist über den Kernel-Port mitgeliefert). Ab Kernel 11.x ist der RP2040-Port bereits im Haupt-Repo enthalten.

**Projektstruktur:**

```
mein-projekt/
├── CMakeLists.txt
├── src/
│   └── main.cpp
├── port/
│   └── FreeRTOSConfig.h
└── lib/
    └── FreeRTOS-Kernel/     # Submodul
```

**Minimales CMakeLists.txt:**

```cmake
cmake_minimum_required(VERSION 3.13)
include($ENV{PICO_SDK_PATH}/external/pico_sdk_import.cmake)

project(mein_freertos_projekt C CXX ASM)
pico_sdk_init()

# FreeRTOS Kernel einbinden
set(FREERTOS_KERNEL_PATH ${CMAKE_CURRENT_LIST_DIR}/lib/FreeRTOS-Kernel)
include(${FREERTOS_KERNEL_PATH}/portable/ThirdParty/GCC/RP2040/FreeRTOS_Kernel_import.cmake)

add_executable(mein_projekt
    src/main.cpp
)

target_link_libraries(mein_projekt
    pico_stdlib
    FreeRTOS-Kernel
    FreeRTOS-Kernel-Heap4
)

target_include_directories(mein_projekt PRIVATE
    ${CMAKE_CURRENT_LIST_DIR}/port
)

pico_add_extra_outputs(mein_projekt)
```

**Wichtig:** Du brauchst eine `port/FreeRTOSConfig.h`. Eine gute Startvorlage findest du im FreeRTOS-Repo unter `portable/ThirdParty/GCC/RP2040/` oder in vielen Beispielprojekten. Die wichtigsten Einstellungen sind Heap-Größe, Tick-Rate und `configUSE_PREEMPTION`.

**Merksatz:** Submodul ist der empfohlene Weg. Forken ist nur nötig, wenn du den Kernel selbst verändern willst. Nach dem Hinzufügen des Submoduls immer `git submodule update --init --recursive` ausführen, wenn du das Projekt frisch klonst.

### Code auf den Pico bringen

Es gibt zwei Wege:

1. **BOOTSEL-Modus**  
   BOOTSEL-Taste gedrückt halten, USB anschließen → Pico erscheint als USB-Laufwerk → `.uf2`-Datei darauf kopieren. Einfach, aber bei häufigem Flashen umständlich (du musst den Pico jedes Mal anfassen).

2. **SWD (Single Wire Debug)**  
   Über die drei SWD-Pins und einen Debugger (z. B. zweiter Pico oder Raspberry Pi) kannst du komfortabel flashen, debuggen und Register lesen. Ideal für die Entwicklung.

**Merksatz:** Beide Methoden funktionieren. SWD ist bei häufigem Entwickeln deutlich angenehmer und ermöglicht echten Debugger-Einsatz mit GDB.

**Merksatz:** Lösche bei Build-Problemen immer den `build/`-Ordner und starte CMake neu. Viele scheinbar mysteriöse Fehler verschwinden dadurch.

---

## 2. Was ist FreeRTOS?

FreeRTOS ist ein schlanker Echtzeit-Kernel für Mikrocontroller. Er erlaubt dir, mehrere unabhängige Aufgaben (Tasks) quasi-parallel auszuführen, auch wenn der Prozessor nur einen oder zwei Kerne hat.

Wichtige Dienste:

- **Tasks** – unabhängige Prozesse mit eigenem Stack
- **Scheduler** – entscheidet, welcher Task wann läuft (preemptiv oder kooperativ)
- **Semaphoren** – schützen Ressourcen oder synchronisieren Tasks
- **Queues** – übergeben Nachrichten oder Arbeitsaufträge fester Größe
- **Message Buffers** – wie Queues, aber mit variabler Nachrichtenlänge
- **SMP** – Symmetric Multi-Processing für beide Kerne des RP2040

FreeRTOS steht unter MIT-Lizenz und ist daher sehr frei verwendbar.

**Merksatz:** FreeRTOS verwandelt den Pico von einem Gerät, das „eine Sache nach der anderen“ macht, in ein System, das viele Dinge gleichzeitig im Blick behält – ideal für IoT, Sensorik und komplexe Steuerungen.

---

## 3. Tasks – Die Bausteine des Multitaskings

Ein Task ist eine C-Funktion, die vom Scheduler immer wieder aufgerufen wird. Jeder Task hat:

- einen eigenen Stack (für lokale Variablen)
- eine Priorität (0 = niedrigste, höhere Zahl = wichtiger)
- optional einen Namen (für Debug und Statistiken)
- einen gemeinsamen Heap mit allen anderen Tasks

### Einfaches Beispiel: LED blinken

```cpp
#include "pico/stdlib.h"
#include "FreeRTOS.h"
#include "task.h"

void blinkTask(void *params) {
    gpio_init(2);
    gpio_set_dir(2, GPIO_OUT);

    while (true) {
        gpio_put(2, 1);
        vTaskDelay(pdMS_TO_TICKS(500));
        gpio_put(2, 0);
        vTaskDelay(pdMS_TO_TICKS(500));
    }
}

int main() {
    stdio_init_all();
    xTaskCreate(blinkTask, "Blink", 256, NULL, 1, NULL);
    vTaskStartScheduler();
    while (true) {}  // sollte nie erreicht werden
}
```

**Merksatz:** `vTaskDelay()` ist der richtige Weg, eine Task warten zu lassen. `sleep_ms()` würde den ganzen Core blockieren und den Scheduler lahmlegen.

### Tasks als C++-Objekte (Agent-Muster)

Viele Entwickler kapseln Tasks in Klassen. Eine statische Funktion startet den Task und ruft eine Member-Funktion `run()` auf dem Objekt auf. So kannst du Zustand und Verhalten sauber kapseln.

```cpp
#include "pico/stdlib.h"
#include "FreeRTOS.h"
#include "task.h"

class BlinkAgent {
public:
    BlinkAgent(uint pin) : pin_(pin) {}
    void start(UBaseType_t priority = 1) {
        xTaskCreate(taskEntry, "Blink", 256, this, priority, &handle_);
    }
    void stop() {
        if (handle_) vTaskDelete(handle_);
    }
private:
    static void taskEntry(void *param) {
        static_cast<BlinkAgent*>(param)->run();
    }
    void run() {
        gpio_init(pin_);
        gpio_set_dir(pin_, GPIO_OUT);
        while (true) {
            gpio_put(pin_, 1);
            vTaskDelay(pdMS_TO_TICKS(500));
            gpio_put(pin_, 0);
            vTaskDelay(pdMS_TO_TICKS(500));
        }
    }
    uint pin_;
    TaskHandle_t handle_ = nullptr;
};
```

**Merksatz:** Das Agent-Muster macht Tasks wiederverwendbar und kapselt Stack, Priorität und Zustand sauber. Du kannst mehrere BlinkAgent-Objekte mit unterschiedlichen Pins und Prioritäten starten.

### Prioritäten verstehen

Der Scheduler wählt immer den Task mit der höchsten Priorität, der gerade bereit ist.  
Tasks, die oft in `vTaskDelay` sind, blockieren andere Tasks kaum, weil sie die meiste Zeit „blocked“ sind.

Wenn ein Task hoher Priorität ständig rechnet und nie blockiert, verhungern alle Tasks niedrigerer Priorität (Starvation).

**Merksatz:** Hohe Priorität + viel Arbeit ohne Delay = andere Tasks verhungern (Starvation). Nutze Delays oder Task-Yield bewusst.

### Statische vs. dynamische Speicherallokation

FreeRTOS unterstützt beides. Dynamisch (`xTaskCreate`) ist auf dem Pico meist in Ordnung, weil genug RAM vorhanden ist. Statisch (`xTaskCreateStatic`) ist vorteilhaft in sicherheitskritischen Systemen, weil du die Speichernutzung vorher beweisen kannst.

---

## 4. Semaphoren – Ressourcen schützen und synchronisieren

Eine Semaphore ist ein Token, das nur eine begrenzte Anzahl von Tasks gleichzeitig besitzen darf. Sie stammt ursprünglich aus dem Eisenbahnwesen (Signale, die nur einem Zug die Strecke freigeben).

### Binary Semaphore (0 oder 1 Token)

Typischer Einsatz: Gemeinsame Ressource (z. B. eine LED, ein UART, ein Sensor) schützen.

```cpp
#include "FreeRTOS.h"
#include "semphr.h"

SemaphoreHandle_t sem = xSemaphoreCreateBinary();
xSemaphoreGive(sem);  // am Anfang einmal geben, sonst kann niemand nehmen

// In der Task:
if (xSemaphoreTake(sem, pdMS_TO_TICKS(100)) == pdTRUE) {
    // Ressource nutzen
    xSemaphoreGive(sem);
} else {
    // Timeout – Ressource war nicht frei
}
```

### Counting Semaphore

Mehrere Tokens möglich – z. B. maximal 2 von 3 Tasks dürfen gleichzeitig auf eine SD-Karte zugreifen.

```cpp
SemaphoreHandle_t sem = xSemaphoreCreateCounting(2, 2);  // max 2, aktuell 2
```

### Synchronisation und Task-Notifications

Zwei Tasks können sich mit Semaphoren an einem Punkt treffen. Noch effizienter sind oft **Task-Notifications**: Sie sind leichtgewichtiger, weil sie direkt an den Task gebunden sind und keinen eigenen Kernel-Objekt-Overhead haben.

**Merksatz:** Eine Binary Semaphore schützt eine Ressource. Eine Counting Semaphore begrenzt die Anzahl paralleler Nutzer. Für reine Synchronisation sind Task-Notifications oft effizienter.

### Mutex vs. Semaphore

Ein Mutex ist eine spezielle Semaphore mit Prioritätsvererbung. Wenn ein niedriger Task einen Mutex hält und ein hoher Task darauf wartet, wird der niedrige Task vorübergehend angehoben. Das verhindert Priority Inversion.

---

## 5. Queues – Arbeit sauber weitergeben

Eine Queue ist eine FIFO-Liste fester Größe. Ein Task schiebt Arbeit hinein, ein anderer holt sie ab. Die Daten werden kopiert – der Sender muss sich nicht um die Lebensdauer der Daten kümmern.

```cpp
#include "FreeRTOS.h"
#include "queue.h"

QueueHandle_t queue = xQueueCreate(10, sizeof(uint8_t));

// Senden (nicht blockierend)
uint8_t value = 5;
if (xQueueSend(queue, &value, 0) != pdTRUE) {
    // Queue voll
}

// Empfangen
uint8_t received;
if (xQueueReceive(queue, &received, pdMS_TO_TICKS(100)) == pdTRUE) {
    // verarbeiten
}
```

### Typisches Agent-Muster mit Queue

Ein „Agent“ bietet Member-Funktionen an (`setLed(pattern)`). Diese Funktionen packen den Auftrag nur in die Queue und kehren sofort zurück (nicht-blockierend). Der eigentliche Task verarbeitet die Queue in seiner Schleife. So bleibt die öffentliche Schnittstelle thread-sicher, ohne dass der Aufrufer warten muss.

**Merksatz:** Queues entkoppeln Aufrufer und Ausführenden. Der Aufrufer muss nicht warten, bis die Arbeit erledigt ist. Ideal für aktive Objekte.

---

## 6. Message Buffers – Variable Nachrichten

Message Buffers funktionieren ähnlich wie Queues, erlauben aber Nachrichten unterschiedlicher Länge. Sehr nützlich für:

- JSON-Strings
- UART- oder Netzwerk-Pakete
- Protokolldaten mit variabler Länge

```cpp
#include "FreeRTOS.h"
#include "message_buffer.h"

MessageBufferHandle_t buf = xMessageBufferCreate(256);

const char *json = "{\"count\":7}";
xMessageBufferSend(buf, json, strlen(json) + 1, 0);

char line[64];
size_t len = xMessageBufferReceive(buf, line, sizeof(line), pdMS_TO_TICKS(100));
if (len > 0) {
    // line enthält die Nachricht, len die Länge
}
```

**Merksatz:** Queues = feste Größe. Message Buffers = variable Länge. Beides ist FIFO. Message Buffers sind perfekt für Protokollparsing.

---

## 7. Beide Kerne nutzen: Multicore und SMP

Der RP2040 hat zwei Kerne. FreeRTOS kann beide nutzen (Symmetric Multi-Processing). Der Scheduler läuft auf einem Kern, beide Kerne führen aber Tasks aus.

In `FreeRTOSConfig.h`:

```c
#define configNUMBER_OF_CORES           2
#define configUSE_CORE_AFFINITY         1
#define configTICK_CORE                 0
```

Tasks können an einen bestimmten Kern gebunden werden (Affinity):

```cpp
#include "FreeRTOS.h"
#include "task.h"

UBaseType_t core0 = 1 << 0;   // nur Core 0
UBaseType_t core1 = 1 << 1;   // nur Core 1
vTaskCoreAffinitySet(handle, core0);
```

Ohne Affinity darf ein Task auf beiden Kernen laufen.

**Merksatz:** Mit SMP läuft der Scheduler auf einem Kern, beide Kerne führen aber Tasks aus. Affinity legt fest, auf welchem Kern ein Task laufen darf. Das ist nützlich, wenn du Timing-kritische Arbeit auf einem festen Kern haben willst.

---

## 8. Fortgeschrittene Themen

### FreeRTOS-Konfiguration

Die Datei `FreeRTOSConfig.h` steuert fast alles:

- Heap-Größe (`configTOTAL_HEAP_SIZE`)
- Maximale Prioritäten (`configMAX_PRIORITIES`)
- Stack-Overflow-Prüfung
- Statistik-Funktionen
- Tick-Rate (meist 1000 Hz)
- Preemptives Scheduling

**Merksatz:** Starte mit einer guten Vorlage und schalte nur das ein, was du wirklich brauchst. Weniger Features = weniger Flash-Verbrauch. Für Produktion kannst du Debug-Features oft abschalten.

### C++ und FreeRTOS-Heap

Standardmäßig verwendet `new`/`delete` den Heap des Pico-SDKs. Besser ist es, den FreeRTOS-Heap zu nutzen (mehr Debug-Informationen, ein einheitlicher Heap, bessere Statistiken).

Dazu überschreibst du die Operatoren und aktivierst C++-Exceptions im CMake (oder nutzt `PICO_CXX_DISABLE_ALLOCATION_OVERRIDES` in neueren SDKs).

### Debugging und Statistiken

Nützliche Funktionen:

- `uxTaskGetSystemState()` → Task-Liste mit Prioritäten und Stack-High-Watermark
- `vPortGetHeapStats()` → freier Heap und Fragmentierung
- Logging-Makros mit unterschiedlichen Levels pro Modul
- Runtime-Stats (wie oft ein Task CPU-Zeit bekommen hat)

**Merksatz:** Der Stack-High-Watermark zeigt, wie knapp ein Task mit seinem Stack ist. Werte nahe 0 bedeuten Gefahr. Ein `printf` mit String-Literal kann den Stack-Verbrauch plötzlich erhöhen.

### Kernel Version 11

Ab Version 11 sind Single-Core und SMP in einem Code-Basis vereint. Die Umschaltung erfolgt nur noch über die Konfiguration – kein separates Branch mehr nötig. Das macht die Einrichtung deutlich einfacher.

---

## 9. Zusammenfassung und nächste Schritte

Du kannst jetzt:

- mehrere Tasks parallel laufen lassen
- Ressourcen mit Semaphoren und Mutexen schützen
- Arbeit über Queues und Message Buffers weitergeben
- beide Kerne des RP2040 mit SMP nutzen
- den Kernel sinnvoll konfigurieren und debuggen
- Tasks als wiederverwendbare Agent-Objekte kapseln

**Merksatz:** FreeRTOS macht komplexe Systeme übersichtlich, solange du Prioritäten, Stacks und Kommunikation bewusst gestaltest. Beginne einfach, messe Stack und Heap, und erweitere schrittweise.

### Weiterführende Ideen

- UART-Kommunikation zwischen zwei Picos mit Message Buffers
- MQTT-Client auf dem Pico W
- Sensor-Daten sammeln und über Queues an verschiedene Tasks verteilen
- Statische Speicherallokation für sicherheitskritische Anwendungen
- Logging-Framework mit unterschiedlichen Levels pro Modul
- Interrupt-Service-Routinen mit FreeRTOS-API (FromISR-Varianten)

Viel Erfolg beim Bauen!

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

**Merksatz:** Für die meisten Beispiele reicht eine einzige externe LED an GPIO 2 über einen 75-Ω-Widerstand nach Masse. So funktionieren die Programme auf fast allen RP2040-Boards.

### Code auf den Pico bringen

Es gibt zwei Wege:

1. **BOOTSEL-Modus**  
   BOOTSEL-Taste gedrückt halten, USB anschließen → Pico erscheint als USB-Laufwerk → `.uf2`-Datei darauf kopieren.

2. **SWD (Single Wire Debug)**  
   Über die drei SWD-Pins und einen Debugger (z. B. zweiter Pico oder Raspberry Pi) kannst du komfortabel flashen und debuggen.

**Merksatz:** Beide Methoden funktionieren. SWD ist bei häufigem Entwickeln deutlich angenehmer.

### Projektstruktur (empfohlen)

```
mein-projekt/
├── CMakeLists.txt          # Haupt-Build-Datei
├── src/
│   └── main.cpp
├── port/                   # FreeRTOS-Konfiguration
│   └── FreeRTOSConfig.h
└── lib/                    # FreeRTOS-Kernel (als Submodul)
```

Der FreeRTOS-Kernel wird am besten einmal als Git-Submodul eingebunden und von allen Projekten gemeinsam genutzt.

---

## 2. Was ist FreeRTOS?

FreeRTOS ist ein schlanker Echtzeit-Kernel für Mikrocontroller. Er erlaubt dir, mehrere unabhängige Aufgaben (Tasks) quasi-parallel auszuführen, auch wenn der Prozessor nur einen oder zwei Kerne hat.

Wichtige Dienste:

- **Tasks** – unabhängige Prozesse
- **Scheduler** – entscheidet, welcher Task wann läuft
- **Semaphoren** – schützen Ressourcen oder synchronisieren Tasks
- **Queues** – übergeben Nachrichten oder Arbeitsaufträge
- **Message Buffers** – wie Queues, aber mit variabler Nachrichtenlänge
- **SMP** – Symmetric Multi-Processing für beide Kerne

**Merksatz:** FreeRTOS verwandelt den Pico von einem Gerät, das „eine Sache nach der anderen“ macht, in ein System, das viele Dinge gleichzeitig im Blick behält.

---

## 3. Tasks – Die Bausteine des Multitaskings

Ein Task ist eine C-Funktion, die vom Scheduler immer wieder aufgerufen wird. Jeder Task hat:

- einen eigenen Stack
- eine Priorität (0 = niedrigste, höhere Zahl = wichtiger)
- optional einen Namen (für Debug)

### Einfaches Beispiel: LED blinken

```cpp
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
    while (true) {}
}
```

**Merksatz:** `vTaskDelay()` ist der richtige Weg, eine Task warten zu lassen. `sleep_ms()` würde den ganzen Core blockieren.

### Tasks als C++-Objekte (Agent-Muster)

Viele Entwickler kapseln Tasks in Klassen. Eine statische Funktion startet den Task und ruft eine Member-Funktion `run()` auf dem Objekt auf.

```cpp
class BlinkAgent {
public:
    BlinkAgent(uint pin) : pin_(pin) {}
    void start() {
        xTaskCreate(taskEntry, "Blink", 256, this, 1, &handle_);
    }
private:
    static void taskEntry(void *param) {
        static_cast<BlinkAgent*>(param)->run();
    }
    void run() { /* Blink-Logik */ }
    uint pin_;
    TaskHandle_t handle_;
};
```

**Merksatz:** Das Agent-Muster macht Tasks wiederverwendbar und kapselt Stack, Priorität und Zustand sauber.

### Prioritäten verstehen

Der Scheduler wählt immer den Task mit der höchsten Priorität, der gerade bereit ist.  
Tasks, die oft in `vTaskDelay` sind, blockieren andere Tasks kaum.

**Merksatz:** Hohe Priorität + viel Arbeit ohne Delay = andere Tasks verhungern (Starvation).

---

## 4. Semaphoren – Ressourcen schützen und synchronisieren

Eine Semaphore ist ein Token, das nur eine begrenzte Anzahl von Tasks gleichzeitig besitzen darf.

### Binary Semaphore (0 oder 1 Token)

Typischer Einsatz: Gemeinsame Ressource (z. B. eine LED) schützen.

```cpp
SemaphoreHandle_t sem = xSemaphoreCreateBinary();
xSemaphoreGive(sem);  // am Anfang einmal geben

// In der Task:
if (xSemaphoreTake(sem, pdMS_TO_TICKS(100)) == pdTRUE) {
    // Ressource nutzen
    xSemaphoreGive(sem);
}
```

### Counting Semaphore

Mehrere Tokens möglich – z. B. maximal 2 von 3 Tasks dürfen gleichzeitig arbeiten.

### Synchronisation

Zwei Tasks können sich mit Semaphoren (oder noch besser mit Task-Notifications) an einem Punkt treffen.

**Merksatz:** Eine Binary Semaphore schützt eine Ressource. Eine Counting Semaphore begrenzt die Anzahl paralleler Nutzer. Für reine Synchronisation sind Task-Notifications oft effizienter.

---

## 5. Queues – Arbeit sauber weitergeben

Eine Queue ist eine FIFO-Liste fester Größe. Ein Task schiebt Arbeit hinein, ein anderer holt sie ab.

```cpp
QueueHandle_t queue = xQueueCreate(10, sizeof(uint8_t));

// Senden (nicht blockierend)
uint8_t value = 5;
xQueueSend(queue, &value, 0);

// Empfangen
uint8_t received;
if (xQueueReceive(queue, &received, pdMS_TO_TICKS(100)) == pdTRUE) {
    // verarbeiten
}
```

Typisches Muster: Ein „Agent“ bietet Member-Funktionen an (`setLed(pattern)`). Diese Funktionen packen den Auftrag nur in die Queue und kehren sofort zurück. Der eigentliche Task verarbeitet die Queue in seiner Schleife.

**Merksatz:** Queues entkoppeln Aufrufer und Ausführenden. Der Aufrufer muss nicht warten, bis die Arbeit erledigt ist.

---

## 6. Message Buffers – Variable Nachrichten

Message Buffers funktionieren ähnlich wie Queues, erlauben aber Nachrichten unterschiedlicher Länge. Sehr nützlich für:

- JSON-Strings
- UART- oder Netzwerk-Pakete

```cpp
MessageBufferHandle_t buf = xMessageBufferCreate(256);

const char *json = "{\"count\":7}";
xMessageBufferSend(buf, json, strlen(json) + 1, 0);

char line[64];
size_t len = xMessageBufferReceive(buf, line, sizeof(line), pdMS_TO_TICKS(100));
```

**Merksatz:** Queues = feste Größe. Message Buffers = variable Länge. Beides ist FIFO.

---

## 7. Beide Kerne nutzen: Multicore und SMP

Der RP2040 hat zwei Kerne. FreeRTOS kann beide nutzen (Symmetric Multi-Processing).

In `FreeRTOSConfig.h`:

```c
#define configNUMBER_OF_CORES           2
#define configUSE_CORE_AFFINITY         1
#define configTICK_CORE                 0
```

Tasks können an einen bestimmten Kern gebunden werden:

```cpp
UBaseType_t core0 = 1 << 0;
vTaskCoreAffinitySet(handle, core0);
```

**Merksatz:** Mit SMP läuft der Scheduler auf einem Kern, beide Kerne führen aber Tasks aus. Affinity legt fest, auf welchem Kern ein Task laufen darf.

---

## 8. Fortgeschrittene Themen

### FreeRTOS-Konfiguration

Die Datei `FreeRTOSConfig.h` steuert fast alles:

- Heap-Größe (`configTOTAL_HEAP_SIZE`)
- Maximale Prioritäten
- Stack-Overflow-Prüfung
- Statistik-Funktionen
- Tick-Rate (meist 1000 Hz)

**Merksatz:** Starte mit einer guten Vorlage und schalte nur das ein, was du wirklich brauchst. Weniger Features = weniger Flash-Verbrauch.

### C++ und FreeRTOS-Heap

Standardmäßig verwendet `new`/`delete` den Heap des Pico-SDKs. Besser ist es, den FreeRTOS-Heap zu nutzen (mehr Debug-Informationen, ein einheitlicher Heap).

Dazu überschreibst du die Operatoren und aktivierst C++-Exceptions im CMake (oder nutzt `PICO_CXX_DISABLE_ALLOCATION_OVERRIDES` in neueren SDKs).

### Debugging und Statistiken

Nützliche Funktionen:

- `uxTaskGetSystemState()` → Task-Liste mit Prioritäten und Stack-High-Watermark
- `vPortGetHeapStats()` → freier Heap und Fragmentierung
- Logging-Makros mit unterschiedlichen Levels pro Modul

**Merksatz:** Der Stack-High-Watermark zeigt, wie knapp ein Task mit seinem Stack ist. Werte nahe 0 bedeuten Gefahr.

### Kernel Version 11

Ab Version 11 sind Single-Core und SMP in einem Code-Basis vereint. Die Umschaltung erfolgt nur noch über die Konfiguration – kein separates Branch mehr nötig.

---

## 9. Zusammenfassung und nächste Schritte

Du kannst jetzt:

- mehrere Tasks parallel laufen lassen
- Ressourcen mit Semaphoren schützen
- Arbeit über Queues und Message Buffers weitergeben
- beide Kerne des RP2040 mit SMP nutzen
- den Kernel sinnvoll konfigurieren und debuggen

**Merksatz:** FreeRTOS macht komplexe Systeme übersichtlich, solange du Prioritäten, Stacks und Kommunikation bewusst gestaltest.

### Weiterführende Ideen

- UART-Kommunikation zwischen zwei Picos mit Message Buffers
- MQTT-Client auf dem Pico W
- Sensor-Daten sammeln und über Queues an verschiedene Tasks verteilen
- Statische Speicherallokation für sicherheitskritische Anwendungen

Viel Erfolg beim Bauen!

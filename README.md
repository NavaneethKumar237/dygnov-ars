V1
code 

```

#include <SPI.h>
#include <TFT_eSPI.h>

// ============================================================
// DYGNOVA ARS - MULTI PAGE TOUCH HMI
// ESP32 + 3.5" SPI TFT 480x320 + HR2046 TOUCH
//
// PAGE 1: WELCOME
// PAGE 2: MODE SELECTION
// PAGE 3: CYCLE CONFIGURATION
// PAGE 4: REVIEW
// PAGE 5: RUNNING (SIMULATION)
// PAGE 6: COMPLETE
//
// UI SIMULATION ONLY - NO HEATER / PUMP CONTROL
// ============================================================

TFT_eSPI tft = TFT_eSPI();

// -------------------- HARDWARE --------------------
#define TFT_CS_PIN  5
#define TOUCH_CS   22
#define TOUCH_IRQ  27

#define SPI_CLK   18
#define SPI_MOSI  23
#define SPI_MISO  19

// -------------------- COLORS ---------------------
#define BG        0x0841
#define HEADER    0x10A2
#define PANEL    0x18E3
#define PANEL2   0x2124
#define WHITE    0xFFFF
#define GREY    0xBDF7
#define BLUE     0x249F
#define CYAN     0x07FF
#define GREEN    0x07E0
#define RED      0xF800
#define ORANGE  0xFD20
#define BLACK    0x0000
#define DARKBLUE 0x0320

// ============================================================
// TOUCH CALIBRATION - YOUR PREVIOUS VALUES
// ============================================================

#define RAW_LEFT    3610
#define RAW_RIGHT   390

#define RAW_TOP    3450
#define RAW_BOTTOM  390

// ============================================================
// PAGE SYSTEM
// ============================================================

enum Page {
  PAGE_WELCOME,
  PAGE_MODE,
  PAGE_CYCLE,
  PAGE_REVIEW,
  PAGE_RUNNING,
  PAGE_COMPLETE
};

Page currentPage = PAGE_WELCOME;

// ============================================================
// USER SETTINGS
// ============================================================

enum Mode {
  MODE_DEFAULT,
  MODE_CUSTOM
};

Mode selectedMode = MODE_DEFAULT;

const int MAX_CYCLES = 5;

int selectedCycles = 1;
int currentSetupCycle = 0;
int currentRunningCycle = 0;

int cycleTemp[MAX_CYCLES] = {
  121, 121, 121, 121, 121
};

int cycleTime[MAX_CYCLES] = {
  20, 20, 20, 20, 20
};

int completedCycles = 0;
int remainingSeconds = 0;

// ============================================================
// PROCESS STATES
// ============================================================

bool processRunning = false;
bool processStopped = false;

String statusText = "IDLE";

// ============================================================
// TIMING
// ============================================================

unsigned long lastTouchTime = 0;
unsigned long lastTimerTick = 0;
unsigned long lastAnimationTime = 0;

const unsigned long TOUCH_DELAY = 250;
const unsigned long TIMER_INTERVAL = 1000;
const unsigned long ANIMATION_INTERVAL = 35;

// ============================================================
// ANIMATION
// ============================================================

int logoAngle = 0;
int logoPulse = 0;
bool pulseDirection = true;

// ============================================================
// TOUCH FUNCTIONS
// ============================================================

uint16_t readTouchRaw(uint8_t command) {

  digitalWrite(TFT_CS_PIN, HIGH);

  SPI.beginTransaction(
    SPISettings(500000, MSBFIRST, SPI_MODE0)
  );

  digitalWrite(TOUCH_CS, LOW);

  SPI.transfer(command);
  delayMicroseconds(10);

  uint16_t value = SPI.transfer16(0x0000);

  digitalWrite(TOUCH_CS, HIGH);

  SPI.endTransaction();

  return (value >> 3) & 0x0FFF;
}

uint16_t readTouchAverage(uint8_t command) {

  long total = 0;

  for (int i = 0; i < 5; i++) {
    total += readTouchRaw(command);
  }

  return total / 5;
}

bool getTouch(int &screenX, int &screenY) {

  if (digitalRead(TOUCH_IRQ) == HIGH) {
    return false;
  }

  uint16_t rawX = readTouchAverage(0xD0);
  uint16_t rawY = readTouchAverage(0x90);

  screenX = map(rawY, RAW_LEFT, RAW_RIGHT, 30, 450);
  screenY = map(rawX, RAW_TOP, RAW_BOTTOM, 30, 290);

  screenX = constrain(screenX, 0, 479);
  screenY = constrain(screenY, 0, 319);

  return true;
}

void waitTouchRelease() {

  while (digitalRead(TOUCH_IRQ) == LOW) {
    delay(10);
  }

  delay(50);
}

// ============================================================
// GRAPHIC HELPERS
// ============================================================

void centerText(
  String text,
  int x,
  int y,
  int size,
  uint16_t color
) {

  tft.setTextDatum(MC_DATUM);
  tft.setTextColor(color, BG);
  tft.setTextSize(size);
  tft.drawString(text, x, y);
}

void drawButton(
  int x,
  int y,
  int w,
  int h,
  String label,
  uint16_t color,
  int textSize = 2
) {

  tft.fillRoundRect(
    x, y, w, h, 8, color
  );

  tft.drawRoundRect(
    x, y, w, h, 8, WHITE
  );

  tft.setTextDatum(MC_DATUM);
  tft.setTextColor(WHITE, color);
  tft.setTextSize(textSize);

  tft.drawString(
    label,
    x + w / 2,
    y + h / 2
  );
}

void drawPanel(
  int x,
  int y,
  int w,
  int h,
  String title
) {

  tft.fillRoundRect(
    x, y, w, h, 8, PANEL
  );

  tft.drawRoundRect(
    x, y, w, h, 8, BLUE
  );

  tft.setTextDatum(TL_DATUM);
  tft.setTextColor(CYAN, PANEL);
  tft.setTextSize(2);

  tft.drawString(
    title,
    x + 10,
    y + 8
  );
}

void drawHeader(String title) {

  tft.fillRect(0, 0, 480, 45, HEADER);

  tft.setTextDatum(TL_DATUM);
  tft.setTextColor(CYAN, HEADER);
  tft.setTextSize(2);

  tft.drawString("DYGNOVA ARS", 12, 12);

  tft.setTextDatum(TR_DATUM);
  tft.setTextColor(WHITE, HEADER);
  tft.drawString(title, 468, 12);
}

void drawFooter(String text) {

  tft.setTextDatum(MC_DATUM);
  tft.setTextColor(GREY, BG);
  tft.setTextSize(1);

  tft.drawString(text, 240, 315);
}

// ============================================================
// PAGE 1 - WELCOME
// ============================================================

void drawWelcomeBase() {

  tft.fillScreen(BG);

  tft.fillRect(0, 0, 480, 5, CYAN);
  tft.fillRect(0, 315, 480, 5, CYAN);

  // Logo core
  tft.fillCircle(240, 100, 42, BLUE);
  tft.drawCircle(240, 100, 48, CYAN);
  tft.drawCircle(240, 100, 55, BLUE);

  tft.fillCircle(240, 100, 30, BG);

  tft.setTextDatum(MC_DATUM);
  tft.setTextColor(WHITE, BG);
  tft.setTextSize(4);
  tft.drawString("D", 240, 100);

  // Brand
  tft.setTextColor(WHITE, BG);
  tft.setTextSize(4);
  tft.drawString("DYGNOVA ARS", 240, 170);

  tft.setTextColor(CYAN, BG);
  tft.setTextSize(2);
  tft.drawString(
    "ANTIGEN RETRIEVAL SYSTEM",
    240, 205
  );

  tft.setTextColor(GREY, BG);
  tft.setTextSize(1);
  tft.drawString(
    "SOFTWARE VERSION 1.0.0",
    240, 228
  );

  drawButton(
    140, 250, 200, 55,
    "START", BLUE, 3
  );

  tft.setTextColor(GREY, BG);
  tft.setTextSize(1);
  tft.drawString(
    "INNOMAYI TECHNOLOGIES",
    240, 305
  );
}

void drawWelcomeAnimation() {

  if (millis() - lastAnimationTime < ANIMATION_INTERVAL) {
    return;
  }

  lastAnimationTime = millis();

  logoAngle += 8;

  if (logoAngle >= 360) {
    logoAngle = 0;
  }

  if (pulseDirection) {
    logoPulse++;
    if (logoPulse >= 8) pulseDirection = false;
  }
  else {
    logoPulse--;
    if (logoPulse <= 0) pulseDirection = true;
  }

  // Clear animated outer ring only
  tft.fillCircle(240, 100, 58, BG);

  tft.drawCircle(240, 100, 48 + logoPulse, CYAN);
  tft.drawCircle(240, 100, 42, BLUE);

  float angleRad = logoAngle * 0.0174533;

  int px = 240 + cos(angleRad) * (48 + logoPulse);
  int py = 100 + sin(angleRad) * (48 + logoPulse);

  tft.fillCircle(px, py, 4, WHITE);

  tft.fillCircle(240, 100, 30, BG);

  tft.setTextDatum(MC_DATUM);
  tft.setTextColor(WHITE, BG);
  tft.setTextSize(4);
  tft.drawString("D", 240, 100);
}

void openWelcomePage() {

  currentPage = PAGE_WELCOME;

  logoAngle = 0;
  logoPulse = 0;

  drawWelcomeBase();
}

// ============================================================
// PAGE 2 - MODE SELECTION
// ============================================================

void drawModePage() {

  tft.fillScreen(BG);
  drawHeader("MODE SELECT");

  // Default mode card
  uint16_t defaultColor =
    (selectedMode == MODE_DEFAULT) ? GREEN : BLUE;

  tft.fillRoundRect(
    25, 65, 205, 90, 10, PANEL
  );

  tft.drawRoundRect(
    25, 65, 205, 90, 10, defaultColor
  );

  tft.setTextDatum(MC_DATUM);
  tft.setTextColor(WHITE, PANEL);
  tft.setTextSize(2);
  tft.drawString("DEFAULT MODE", 127, 94);

  tft.setTextColor(GREY, PANEL);
  tft.setTextSize(1);
  tft.drawString("Preset parameters", 127, 123);

  // Custom mode card
  uint16_t customColor =
    (selectedMode == MODE_CUSTOM) ? GREEN : BLUE;

  tft.fillRoundRect(
    250, 65, 205, 90, 10, PANEL
  );

  tft.drawRoundRect(
    250, 65, 205, 90, 10, customColor
  );

  tft.setTextColor(WHITE, PANEL);
  tft.setTextSize(2);
  tft.drawString("CUSTOM MODE", 352, 94);

  tft.setTextColor(GREY, PANEL);
  tft.setTextSize(1);
  tft.drawString("Manual parameters", 352, 123);

  // Cycle selection
  drawPanel(25, 170, 430, 90, "NUMBER OF CYCLES");

  drawButton(55, 205, 70, 42, "-", BLUE, 3);
  drawButton(355, 205, 70, 42, "+", BLUE, 3);

  tft.setTextDatum(MC_DATUM);
  tft.setTextColor(WHITE, PANEL);
  tft.setTextSize(4);
  tft.drawString(
    String(selectedCycles),
    240, 225
  );

  // Navigation
  drawButton(15, 278, 130, 32, "BACK", PANEL2);
  drawButton(335, 278, 130, 32, "NEXT", GREEN);

  drawFooter("SELECT MODE AND CYCLES");
}

// ============================================================
// PAGE 3 - CYCLE CONFIGURATION
// ============================================================

void drawCyclePage() {

  tft.fillScreen(BG);

  drawHeader("CYCLE SETUP");

  // Cycle heading
  tft.fillRoundRect(
    115, 53, 250, 35, 8, PANEL2
  );

  tft.setTextDatum(MC_DATUM);
  tft.setTextColor(CYAN, PANEL2);
  tft.setTextSize(2);

  tft.drawString(
    "CYCLE " + String(currentSetupCycle + 1),
    240, 70
  );

  // Temperature
  drawPanel(20, 100, 440, 82, "TEMPERATURE");

  tft.setTextDatum(MC_DATUM);
  tft.setTextColor(WHITE, PANEL);
  tft.setTextSize(4);

  tft.drawString(
    String(cycleTemp[currentSetupCycle]) + " C",
    240, 140
  );

  drawButton(35, 145, 90, 30, "-", BLUE);
  drawButton(355, 145, 90, 30, "+", BLUE);

  // Time
  drawPanel(20, 190, 440, 82, "HOLD TIME (MIN)");

  tft.setTextDatum(MC_DATUM);
  tft.setTextColor(WHITE, PANEL);
  tft.setTextSize(4);

  tft.drawString(
    String(cycleTime[currentSetupCycle]) + " min",
    240, 230
  );

  drawButton(35, 235, 90, 30, "-", BLUE);
  drawButton(355, 235, 90, 30, "+", BLUE);

  // Navigation
  drawButton(10, 282, 110, 32, "BACK", PANEL2);

  drawButton(
    130, 282, 100, 32,
    "PREV", BLUE
  );

  drawButton(
    240, 282, 100, 32,
    "NEXT", BLUE
  );

  drawButton(
    350, 282, 120, 32,
    "REVIEW", GREEN
  );

  drawFooter(
    "CYCLE " + String(currentSetupCycle + 1) +
    " OF " + String(selectedCycles)
  );
}

// ============================================================
// PAGE 4 - REVIEW
// ============================================================

void drawReviewPage() {

  tft.fillScreen(BG);

  drawHeader("REVIEW");

  // Column titles
  tft.fillRoundRect(
    15, 52, 450, 28, 5, BLUE
  );

  tft.setTextDatum(MC_DATUM);
  tft.setTextColor(WHITE, BLUE);
  tft.setTextSize(2);

  tft.drawString("CYCLE", 70, 66);
  tft.drawString("TEMP", 230, 66);
  tft.drawString("TIME", 380, 66);

  // Cycle rows
  for (int i = 0; i < selectedCycles; i++) {

    int rowY = 85 + i * 37;

    uint16_t rowColor = PANEL;

    tft.fillRoundRect(
      15, rowY, 450, 32, 5, rowColor
    );

    tft.drawRoundRect(
      15, rowY, 450, 32, 5, BLUE
    );

    tft.setTextDatum(MC_DATUM);
    tft.setTextColor(WHITE, rowColor);
    tft.setTextSize(2);

    tft.drawString(
      String(i + 1),
      70, rowY + 16
    );

    tft.drawString(
      String(cycleTemp[i]) + " C",
      230, rowY + 16
    );

    tft.drawString(
      String(cycleTime[i]) + " min",
      380, rowY + 16
    );
  }

  // Navigation
  drawButton(15, 278, 130, 34, "BACK", PANEL2);
  drawButton(175, 278, 130, 34, "EDIT", BLUE);
  drawButton(335, 278, 130, 34, "START", GREEN);

  drawFooter("TO EDIT: TOUCH A CYCLE ROW");
}

// ============================================================
// PAGE 5 - RUNNING
// ============================================================

void drawRunningPage() {

  tft.fillScreen(BG);

  drawHeader("PROCESS");

  // Running status
  tft.fillRoundRect(
    95, 52, 290, 32, 8, ORANGE
  );

  tft.setTextDatum(MC_DATUM);
  tft.setTextColor(BLACK, ORANGE);
  tft.setTextSize(2);

  tft.drawString("PROCESS RUNNING", 240, 68);

  // Current cycle
  drawPanel(20, 95, 440, 65, "CURRENT CYCLE");

  tft.setTextDatum(MC_DATUM);
  tft.setTextColor(WHITE, PANEL);
  tft.setTextSize(3);

  tft.drawString(
    String(currentRunningCycle + 1) +
    " / " + String(selectedCycles),
    240, 130
  );

  // Temperature target
  drawPanel(20, 170, 210, 75, "SET TEMP");

  tft.setTextDatum(MC_DATUM);
  tft.setTextColor(CYAN, PANEL);
  tft.setTextSize(3);

  tft.drawString(
    String(cycleTemp[currentRunningCycle]) + " C",
    125, 210
  );

  // Hold time remaining
  drawPanel(250, 170, 210, 75, "TIME REMAINING");

  int mins = remainingSeconds / 60;
  int secs = remainingSeconds % 60;

  char timeString[10];

  sprintf(
    timeString,
    "%02d:%02d",
    mins, secs
  );

  tft.setTextDatum(MC_DATUM);
  tft.setTextColor(WHITE, PANEL);
  tft.setTextSize(3);

  tft.drawString(
    timeString,
    355, 210
  );

  // Pressure placeholder
  tft.setTextDatum(MC_DATUM);
  tft.setTextColor(GREY, BG);
  tft.setTextSize(2);

  tft.drawString(
    "Pressure: -- bar",
    240, 260
  );

  // Stop
  drawButton(
    140, 282, 200, 34,
    "STOP", RED, 2
  );

  drawFooter("SIMULATION ONLY");
}

// ============================================================
// PAGE 6 - COMPLETE
// ============================================================

void drawCompletePage() {

  tft.fillScreen(BG);

  tft.fillRect(0, 0, 480, 6, GREEN);

  // Success symbol
  tft.drawCircle(240, 95, 45, GREEN);
  tft.drawCircle(240, 95, 35, CYAN);

  tft.setTextDatum(MC_DATUM);
  tft.setTextColor(GREEN, BG);
  tft.setTextSize(5);

  tft.drawString("OK", 240, 95);

  // Title
  tft.setTextColor(WHITE, BG);
  tft.setTextSize(3);

  tft.drawString("PROCESS COMPLETE", 240, 165);

  // Result
  tft.setTextColor(CYAN, BG);
  tft.setTextSize(2);

  tft.drawString(
    String(completedCycles) + " CYCLES COMPLETED",
    240, 205
  );

  // Warning
  tft.setTextColor(ORANGE, BG);
  tft.setTextSize(1);

  tft.drawString(
    "WAIT FOR SAFE COOLING BEFORE OPENING",
    240, 235
  );

  // Home
  drawButton(
    140, 270, 200, 45,
    "HOME", BLUE, 2
  );

  tft.setTextColor(GREY, BG);
  tft.setTextSize(1);

  tft.drawString(
    "INNOMAYI TECHNOLOGIES",
    240, 310
  );
}

// ============================================================
// PAGE DRAW ROUTER
// ============================================================

void drawCurrentPage() {

  switch (currentPage) {

    case PAGE_WELCOME:
      drawWelcomeBase();
      break;

    case PAGE_MODE:
      drawModePage();
      break;

    case PAGE_CYCLE:
      drawCyclePage();
      break;

    case PAGE_REVIEW:
      drawReviewPage();
      break;

    case PAGE_RUNNING:
      drawRunningPage();
      break;

    case PAGE_COMPLETE:
      drawCompletePage();
      break;
  }
}

// ============================================================
// MODE SELECTION
// ============================================================

void selectDefaultMode() {

  selectedMode = MODE_DEFAULT;

  for (int i = 0; i < MAX_CYCLES; i++) {
    cycleTemp[i] = 121;
    cycleTime[i] = 20;
  }

  drawModePage();
}

void selectCustomMode() {

  selectedMode = MODE_CUSTOM;

  drawModePage();
}

// ============================================================
// PROCESS START
// ============================================================

void startProcessSimulation() {

  completedCycles = 0;
  currentRunningCycle = 0;

  remainingSeconds =
    cycleTime[currentRunningCycle] * 60;

  processRunning = true;
  processStopped = false;

  statusText = "RUNNING";

  lastTimerTick = millis();

  currentPage = PAGE_RUNNING;

  drawRunningPage();
}

// ============================================================
// PROCESS TIMER - SIMULATION
// ============================================================

void updateProcessTimer() {

  if (!processRunning) return;

  if (millis() - lastTimerTick < TIMER_INTERVAL) {
    return;
  }

  lastTimerTick = millis();

  if (remainingSeconds > 0) {
    remainingSeconds--;
  }

  if (remainingSeconds <= 0) {

    completedCycles++;

    // All selected cycles completed
    if (completedCycles >= selectedCycles) {

      processRunning = false;
      processStopped = false;

      statusText = "COMPLETE";

      currentPage = PAGE_COMPLETE;

      drawCompletePage();

      return;
    }

    // Move to next cycle
    currentRunningCycle++;

    if (currentRunningCycle < selectedCycles) {

      remainingSeconds =
        cycleTime[currentRunningCycle] * 60;
    }
  }

  drawRunningPage();
}

// ============================================================
// STOP PROCESS
// ============================================================

void stopProcessSimulation() {

  processRunning = false;
  processStopped = true;

  statusText = "STOPPED";

  currentPage = PAGE_REVIEW;

  drawReviewPage();
}

// ============================================================
// RESET PROCESS SETTINGS
// ============================================================

void resetSettings() {

  selectedMode = MODE_DEFAULT;

  selectedCycles = 1;
  currentSetupCycle = 0;
  currentRunningCycle = 0;
  completedCycles = 0;
  remainingSeconds = 0;

  processRunning = false;
  processStopped = false;

  for (int i = 0; i < MAX_CYCLES; i++) {
    cycleTemp[i] = 121;
    cycleTime[i] = 20;
  }

  statusText = "IDLE";

  currentPage = PAGE_WELCOME;

  drawWelcomeBase();
}

// ============================================================
// TOUCH - PAGE 1
// ============================================================

void handleWelcomeTouch(int x, int y) {

  if (x >= 140 && x <= 340 &&
      y >= 245 && y <= 305) {

    currentPage = PAGE_MODE;

    drawModePage();
  }
}

// ============================================================
// TOUCH - PAGE 2
// ============================================================

void handleModeTouch(int x, int y) {

  // Default mode
  if (x >= 25 && x <= 230 &&
      y >= 65 && y <= 155) {

    selectDefaultMode();
    return;
  }

  // Custom mode
  if (x >= 250 && x <= 455 &&
      y >= 65 && y <= 155) {

    selectCustomMode();
    return;
  }

  // Cycle decrease
  if (x >= 55 && x <= 125 &&
      y >= 205 && y <= 247) {

    if (selectedCycles > 1) {
      selectedCycles--;
    }

    drawModePage();
    return;
  }

  // Cycle increase
  if (x >= 355 && x <= 430 &&
      y >= 205 && y <= 247) {

    if (selectedCycles < MAX_CYCLES) {
      selectedCycles++;
    }

    drawModePage();
    return;
  }

  // Back
  if (x >= 15 && x <= 145 &&
      y >= 278 && y <= 312) {

    currentPage = PAGE_WELCOME;
    drawWelcomeBase();
    return;
  }

  // Next
  if (x >= 335 && x <= 465 &&
      y >= 278 && y <= 312) {

    currentSetupCycle = 0;

    // Default mode presets
    if (selectedMode == MODE_DEFAULT) {

      for (int i = 0; i < selectedCycles; i++) {
        cycleTemp[i] = 121;
        cycleTime[i] = 20;
      }
    }

    currentPage = PAGE_CYCLE;
    drawCyclePage();
    return;
  }
}

// ============================================================
// TOUCH - PAGE 3
// ============================================================

void handleCycleTouch(int x, int y) {

  // Temperature decrease
  if (x >= 35 && x <= 125 &&
      y >= 145 && y <= 175) {

    if (cycleTemp[currentSetupCycle] > 1) {
      cycleTemp[currentSetupCycle]--;
    }

    drawCyclePage();
    return;
  }

  // Temperature increase
  if (x >= 355 && x <= 445 &&
      y >= 145 && y <= 175) {

    if (cycleTemp[currentSetupCycle] < 130) {
      cycleTemp[currentSetupCycle]++;
    }

    drawCyclePage();
    return;
  }

  // Time decrease
  if (x >= 35 && x <= 125 &&
      y >= 235 && y <= 265) {

    if (cycleTime[currentSetupCycle] > 1) {
      cycleTime[currentSetupCycle]--;
    }

    drawCyclePage();
    return;
  }

  // Time increase
  if (x >= 355 && x <= 445 &&
      y >= 235 && y <= 265) {

    if (cycleTime[currentSetupCycle] < 99) {
      cycleTime[currentSetupCycle]++;
    }

    drawCyclePage();
    return;
  }

  // Back to mode selection
  if (x >= 10 && x <= 120 &&
      y >= 282 && y <= 314) {

    currentPage = PAGE_MODE;
    drawModePage();
    return;
  }

  // Previous cycle
  if (x >= 130 && x <= 230 &&
      y >= 282 && y <= 314) {

    if (currentSetupCycle > 0) {
      currentSetupCycle--;
    }

    drawCyclePage();
    return;
  }

  // Next cycle
  if (x >= 240 && x <= 340 &&
      y >= 282 && y <= 314) {

    if (currentSetupCycle < selectedCycles - 1) {
      currentSetupCycle++;
    }
    else {
      // Last cycle -> Review
      currentPage = PAGE_REVIEW;
      drawReviewPage();
      return;
    }

    drawCyclePage();
    return;
  }

  // Review
  if (x >= 350 && x <= 470 &&
      y >= 282 && y <= 314) {

    currentPage = PAGE_REVIEW;
    drawReviewPage();
    return;
  }
}

// ============================================================
// TOUCH - PAGE 4
// ============================================================

void handleReviewTouch(int x, int y) {

  // Select cycle row to edit
  for (int i = 0; i < selectedCycles; i++) {

    int rowY = 85 + i * 37;

    if (x >= 15 && x <= 465 &&
        y >= rowY && y <= rowY + 32) {

      currentSetupCycle = i;

      currentPage = PAGE_CYCLE;
      drawCyclePage();

      return;
    }
  }

  // Back
  if (x >= 15 && x <= 145 &&
      y >= 278 && y <= 312) {

    currentPage = PAGE_CYCLE;
    drawCyclePage();
    return;
  }

  // Edit
  if (x >= 175 && x <= 305 &&
      y >= 278 && y <= 312) {

    currentSetupCycle = 0;

    currentPage = PAGE_CYCLE;
    drawCyclePage();
    return;
  }

  // Start
  if (x >= 335 && x <= 465 &&
      y >= 278 && y <= 312) {

    startProcessSimulation();
    return;
  }
}

// ============================================================
// TOUCH - PAGE 5
// ============================================================

void handleRunningTouch(int x, int y) {

  // STOP
  if (x >= 140 && x <= 340 &&
      y >= 282 && y <= 316) {

    stopProcessSimulation();
  }
}

// ============================================================
// TOUCH - PAGE 6
// ============================================================

void handleCompleteTouch(int x, int y) {

  // HOME
  if (x >= 140 && x <= 340 &&
      y >= 270 && y <= 315) {

    resetSettings();
  }
}

// ============================================================
// MASTER TOUCH ROUTER
// ============================================================

void handleTouch(int x, int y) {

  Serial.print("Touch: ");
  Serial.print(x);
  Serial.print(", ");
  Serial.println(y);

  switch (currentPage) {

    case PAGE_WELCOME:
      handleWelcomeTouch(x, y);
      break;

    case PAGE_MODE:
      handleModeTouch(x, y);
      break;

    case PAGE_CYCLE:
      handleCycleTouch(x, y);
      break;

    case PAGE_REVIEW:
      handleReviewTouch(x, y);
      break;

    case PAGE_RUNNING:
      handleRunningTouch(x, y);
      break;

    case PAGE_COMPLETE:
      handleCompleteTouch(x, y);
      break;
  }
}

// ============================================================
// SETUP
// ============================================================

void setup() {

  Serial.begin(115200);

  pinMode(TFT_CS_PIN, OUTPUT);
  pinMode(TOUCH_CS, OUTPUT);
  pinMode(TOUCH_IRQ, INPUT_PULLUP);

  digitalWrite(TFT_CS_PIN, HIGH);
  digitalWrite(TOUCH_CS, HIGH);

  SPI.begin(
    SPI_CLK,
    SPI_MISO,
    SPI_MOSI,
    TFT_CS_PIN
  );

  tft.init();
  tft.setRotation(1);

  tft.fillScreen(BG);

  currentPage = PAGE_WELCOME;

  drawWelcomeBase();

  Serial.println();
  Serial.println("==============================");
  Serial.println("DYGNOVA ARS MULTI-PAGE UI");
  Serial.println("6 PAGE NAVIGATION");
  Serial.println("TOUCH READY");
  Serial.println("==============================");
}

// ============================================================
// LOOP
// ============================================================

void loop() {

  // Welcome animation
  if (currentPage == PAGE_WELCOME) {
    drawWelcomeAnimation();
  }

  // Running timer simulation
  if (currentPage == PAGE_RUNNING) {
    updateProcessTimer();
  }

  // Touch
  int x = 0;
  int y = 0;

  if (getTouch(x, y)) {

    if (millis() - lastTouchTime > TOUCH_DELAY) {

      lastTouchTime = millis();

      handleTouch(x, y);

      waitTouchRelease();
    }
  }
}


```
pinout
<img width="997" height="581" alt="image" src="https://github.com/user-attachments/assets/287404bc-e67c-44c1-b7ae-dbcb641c503b" />



===== CALIBRATION RESULTS =====
|position|value|raw|
|------|------|---------|
|TOP LEFT | Screen: 30,30 | Raw: 3421,3675 |
|TOP CENTER | Screen: 240,30 | Raw: 3471,1995|
|TOP RIGHT | Screen: 450,30 | Raw: 3454,384|
|MIDDLE LEFT | Screen: 30,160 | Raw: 1887,3607|
|CENTER | Screen: 240,160 | Raw: 1881,2005|
|MIDDLE RIGHT | Screen: 450,160 | Raw: 1817,399|
|BOTTOM LEFT | Screen: 30,290 | Raw: 459,3615|
|BOTTOM CENTER | Screen: 240,290 | Raw: 385,2008|
|BOTTOM RIGHT | Screen: 450,290 | Raw: 325,367|
===== END =====
\


..........................................
...........................................
...........................................


#NEW VERSION
------------------------------------
```
#include <SPI.h>
#include <TFT_eSPI.h>
#include <Adafruit_MAX31865.h>
#include <esp_task_wdt.h>
#include <esp_arduino_version.h>
#include <esp_system.h>
 
// ============================================================
// DYGNOVA EpiTrive - MULTI PAGE TOUCH HMI + PT100 PROCESS CONTROL
// ESP32 + 3.5" SPI TFT 480x320 + HR2046 TOUCH + MAX31865/PT100
//
// PAGE 1: WELCOME
// PAGE 2: MODE SELECTION
// PAGE 3: CYCLE CONFIGURATION
// PAGE 4: REVIEW
// PAGE 5: RUNNING (REAL TEMPERATURE)
// PAGE 6: COMPLETE
//
// SOFTWARE VERSION 1.1.0
//
// What is new compared with 1.0.0:
//  - PT100 temperature read through MAX31865 (own SPI pins)
//  - Live temperature in the header of every page
//  - Running page shows ACTUAL temp, HEATING / HOLDING / COOLING
//  - Hold timer only counts when the real temp reaches target
//  - Heater relay controlled by PID (time-proportional)
//  - Safety: sensor fault, over-temp, heat-up timeout -> heater OFF
//  - Control runs in its own task with a watchdog, so a frozen
//    touchscreen can never leave the heater ON
//
// !!! SAFETY !!!
// OUTPUTS_ENABLED is 0: the relay pins stay OFF no matter what.
// The screen, sensor and logic all work, but nothing heats.
// Set it to 1 ONLY after the hardware safety parts are fitted:
// certified vessel, mechanical relief valve, thermal cutout,
// low-water protection, hardware emergency stop, checked by a
// qualified electrician. Software is never the only protection.
// ============================================================
 
// ============================================================
// SETTINGS YOU MAY CHANGE
// ============================================================
 
#define OUTPUTS_ENABLED   0      // 0 = relays locked OFF (safe test mode)
#define TEMP_SIMULATION   0      // 1 = fake temperature, no sensor needed (UI test)
 
// PT100 / MAX31865
#define RTD_NOMINAL       100.0  // PT100 = 100 ohm at 0 C
#define RTD_REF           430.0  // reference resistor on YOUR board (Adafruit = 430)
#define RTD_WIRES         2      // 2, 3 or 4 wire probe (set jumpers on board to match)
 
// Limits
#define TEMP_TRIP_C       140.0  // software over-temperature trip
#define SAFE_OPEN_C       90.0   // "cooled down" temperature
#define HOLD_BAND_C       1.0    // hold timer starts within this of target
#define HEATUP_TIMEOUT_MS (45UL * 60UL * 1000UL)  // max time to reach target
#define SENSOR_STALE_MS   2000   // older reading = invalid
 
// Heater PID (needs tuning on the real machine)
#define PID_KP            8.0
#define PID_KI            0.05
#define PID_KD            40.0
#define HEATER_WINDOW_MS  2000   // relay on/off window
 
#if OUTPUTS_ENABLED && TEMP_SIMULATION
#error "Never enable real outputs while temperature is simulated"
#endif
 
TFT_eSPI tft = TFT_eSPI();
 
// -------------------- HARDWARE --------------------
#define TFT_CS_PIN  5
#define TOUCH_CS   22
#define TOUCH_IRQ  27
 
#define SPI_CLK   18
#define SPI_MOSI  23
#define SPI_MISO  19
 
// MAX31865 (separate software SPI, does not touch TFT/touch bus)
#define RTD_SCLK  14
#define RTD_MOSI  13   // board pin SDI
#define RTD_MISO  25   // board pin SDO  (NOT GPIO 12: it is a boot pin and stops the ESP32 booting)
#define RTD_CS    15
 
// Relays
#define RELAY_HEATER  26
#define RELAY_PUMP    32
#define RELAY_ON      LOW   // change to LOW if your relay board is active-low
#define RELAY_OFF     (!RELAY_ON)
 
Adafruit_MAX31865 rtd(RTD_CS, RTD_MOSI, RTD_MISO, RTD_SCLK);
 
// -------------------- COLORS ---------------------
#define BG        0x0841
#define HEADER    0x10A2
#define PANEL    0x18E3
#define PANEL2   0x2124
#define WHITE    0xFFFF
#define GREY    0xBDF7
#define BLUE     0x249F
#define CYAN     0x07FF
#define GREEN    0x07E0
#define RED      0xF800
#define ORANGE  0xFD20
#define BLACK    0x0000
#define DARKBLUE 0x0320
 
// ============================================================
// TOUCH CALIBRATION - YOUR PREVIOUS VALUES
// ============================================================
 
#define RAW_LEFT    3610
#define RAW_RIGHT   390
 
#define RAW_TOP    3450
#define RAW_BOTTOM  390
 
// ============================================================
// PAGE SYSTEM
// ============================================================
 
enum Page {
  PAGE_WELCOME,
  PAGE_MODE,
  PAGE_CYCLE,
  PAGE_REVIEW,
  PAGE_RUNNING,
  PAGE_COMPLETE
};
 
Page currentPage = PAGE_WELCOME;
 
// ============================================================
// USER SETTINGS
// ============================================================
 
enum Mode {
  MODE_DEFAULT,
  MODE_CUSTOM
};
 
Mode selectedMode = MODE_DEFAULT;
 
const int MAX_CYCLES = 5;
 
int selectedCycles = 1;
int currentSetupCycle = 0;
int currentRunningCycle = 0;
 
int cycleTemp[MAX_CYCLES] = {
  121, 121, 121, 121, 121
};
 
int cycleTime[MAX_CYCLES] = {
  20, 20, 20, 20, 20
};
 
int completedCycles = 0;
int remainingSeconds = 0;
 
// ============================================================
// PROCESS STATES  (owned by the control task)
// ============================================================
 
enum ProcState {
  ST_IDLE,
  ST_HEATING,
  ST_HOLDING,
  ST_COOLING,
  ST_COMPLETE,
  ST_FAULT
};
 
enum FaultCode {
  F_NONE,
  F_TEMP_SENSOR,
  F_OVER_TEMP,
  F_HEATUP_TIMEOUT
};
 
// Everything shared between the UI (core 1) and control (core 0)
struct Shared {
  ProcState state;
  FaultCode fault;
  int       cycleIdx;
  int       cycleCount;
  float     targetC;
  float     tempC;
  bool      tempValid;
  uint8_t   rtdFault;
  long      holdRemainingSec;
  float     heaterDuty;
  bool      heaterOn;
  // program copied at START
  int       progTemp[MAX_CYCLES];
  int       progTime[MAX_CYCLES];
  // requests from UI
  bool      reqStart;
  bool      reqStop;
  bool      reqAck;
};
 
Shared sh;
portMUX_TYPE shMux = portMUX_INITIALIZER_UNLOCKED;
 
bool uiStopped = false;   // user pressed STOP (go to review after cooling)
unsigned long startPressedMs = 0;   // ignore old state just after START
 
String statusText = "IDLE";
 
// ============================================================
// TIMING
// ============================================================
 
unsigned long lastTouchTime = 0;
unsigned long lastAnimationTime = 0;
unsigned long lastLiveUpdate = 0;
 
const unsigned long TOUCH_DELAY = 250;
const unsigned long ANIMATION_INTERVAL = 35;
const unsigned long LIVE_INTERVAL = 500;
 
// ============================================================
// ANIMATION
// ============================================================
 
int logoAngle = 0;
int logoPulse = 0;
bool pulseDirection = true;
 
// ============================================================
// RELAY OUTPUTS
// ============================================================
 
bool heaterCmd = false;   // what control logic wants (even if outputs locked)
 
void setHeater(bool on) {
  heaterCmd = on;
  digitalWrite(RELAY_HEATER, (on && OUTPUTS_ENABLED) ? RELAY_ON : RELAY_OFF);
}
 
void setPump(bool on) {
  // Pump logic needs a water-level sensor first. Kept OFF for now.
  digitalWrite(RELAY_PUMP, (on && OUTPUTS_ENABLED) ? RELAY_ON : RELAY_OFF);
}
 
void allOutputsOff() {
  setHeater(false);
  setPump(false);
}
 
// ============================================================
// TEMPERATURE (PT100 / MAX31865)
// ============================================================
 
float    lastTempC = NAN;
bool     lastTempOk = false;
uint8_t  lastRtdFault = 0;
uint32_t lastTempMs = 0;
 
#if TEMP_SIMULATION
float simTemp = 25.0;
#endif
 
void readTemperature(float dtSec) {
 
#if TEMP_SIMULATION
  // Simple thermal model: heater warms, losses cool toward 25 C
  simTemp += (heaterCmd ? 1.5 : 0.0) * dtSec;
  simTemp -= (simTemp - 25.0) * 0.004 * dtSec;
  lastTempC = simTemp;
  lastTempOk = true;
  lastRtdFault = 0;
  lastTempMs = millis();
#else
  float t = rtd.temperature(RTD_NOMINAL, RTD_REF);
  uint8_t f = rtd.readFault();
 
  if (f) {
    rtd.clearFault();
  }
 
  lastRtdFault = f;
 
  bool plausible = !isnan(t) && t > -20.0 && t < 200.0;
 
  if (!f && plausible) {
    lastTempC = t;
    lastTempOk = true;
    lastTempMs = millis();
  }
  else {
    lastTempOk = false;
  }
#endif
 
  // Never treat an old reading as valid
  if (millis() - lastTempMs > SENSOR_STALE_MS) {
    lastTempOk = false;
  }
}
 
// ============================================================
// PID
// ============================================================
 
float pidInteg = 0;
float pidLastMeas = 0;
bool  pidFirst = true;
 
void pidReset() {
  pidInteg = 0;
  pidFirst = true;
}
 
float pidStep(float setpoint, float measured, float dt) {
 
  float err = setpoint - measured;
  float deriv = pidFirst ? 0 : (measured - pidLastMeas) / dt;
 
  pidFirst = false;
  pidLastMeas = measured;
 
  float out = PID_KP * err + pidInteg - PID_KD * deriv;
 
  // anti-windup: only integrate when not saturated in that direction
  if ((out < 100 || err < 0) && (out > 0 || err > 0)) {
    pidInteg += PID_KI * err * dt;
  }
 
  pidInteg = constrain(pidInteg, 0, 100);
 
  return constrain(out, 0, 100);
}
 
// ============================================================
// CONTROL TASK (core 0, every 100 ms)
// ============================================================
 
uint32_t stateSinceMs = 0;
uint32_t holdStartMs = 0;
uint32_t windowStartMs = 0;
 
void enterState(ProcState s) {
  sh.state = s;
  stateSinceMs = millis();
}
 
void tripFault(FaultCode f) {
  allOutputsOff();
  sh.fault = f;
  sh.heaterDuty = 0;
  enterState(ST_FAULT);
  // (no Serial here: we are inside a critical section; serialLog shows it)
}
 
void controlTick(float dt) {
 
  readTemperature(dt);
 
  uint32_t now = millis();
 
  portENTER_CRITICAL(&shMux);
 
  sh.tempC = lastTempC;
  sh.tempValid = lastTempOk;
  sh.rtdFault = lastRtdFault;
 
  bool doStart = sh.reqStart;
  bool doStop = sh.reqStop;
  bool doAck = sh.reqAck;
 
  sh.reqStart = false;
  sh.reqStop = false;
  sh.reqAck = false;
 
  // ---------- SAFETY CHECKS (always) ----------
  if (sh.state != ST_FAULT) {
 
    bool processActive =
      sh.state == ST_HEATING ||
      sh.state == ST_HOLDING ||
      sh.state == ST_COOLING;
 
    if (!lastTempOk && processActive) {
      tripFault(F_TEMP_SENSOR);
    }
    else if (lastTempOk && lastTempC >= TEMP_TRIP_C) {
      tripFault(F_OVER_TEMP);
    }
  }
 
  // ---------- USER STOP ----------
  if (doStop &&
      (sh.state == ST_HEATING || sh.state == ST_HOLDING)) {
    allOutputsOff();
    sh.heaterDuty = 0;
    enterState(ST_COOLING);
  }
 
  // ---------- STATE MACHINE ----------
  switch (sh.state) {
 
    case ST_IDLE:
    case ST_COMPLETE:
 
      allOutputsOff();
 
      if (doAck && sh.state == ST_COMPLETE) {
        enterState(ST_IDLE);
      }
 
      if (doStart && lastTempOk) {
        sh.cycleIdx = 0;
        sh.fault = F_NONE;
        sh.targetC = sh.progTemp[0];
        sh.holdRemainingSec = (long)sh.progTime[0] * 60;
        pidReset();
        enterState(ST_HEATING);
      }
      break;
 
    case ST_HEATING:
 
      sh.holdRemainingSec = (long)sh.progTime[sh.cycleIdx] * 60;
 
      if (now - stateSinceMs > HEATUP_TIMEOUT_MS) {
        tripFault(F_HEATUP_TIMEOUT);
        break;
      }
 
      if (lastTempC >= sh.targetC - HOLD_BAND_C) {
        holdStartMs = now;
        enterState(ST_HOLDING);
      }
      break;
 
    case ST_HOLDING: {
 
      uint32_t holdMs = (uint32_t)sh.progTime[sh.cycleIdx] * 60000UL;
      uint32_t elapsed = now - holdStartMs;
 
      sh.holdRemainingSec =
        (elapsed >= holdMs) ? 0 : (holdMs - elapsed + 999) / 1000;
 
      if (elapsed >= holdMs) {
 
        if (sh.cycleIdx + 1 < sh.cycleCount) {
          sh.cycleIdx++;
          sh.targetC = sh.progTemp[sh.cycleIdx];
          enterState(ST_HEATING);
        }
        else {
          allOutputsOff();
          sh.heaterDuty = 0;
          enterState(ST_COOLING);
        }
      }
      break;
    }
 
    case ST_COOLING:
 
      allOutputsOff();
      sh.heaterDuty = 0;
      sh.holdRemainingSec = 0;
 
      if (lastTempOk && lastTempC <= SAFE_OPEN_C) {
        enterState(ST_COMPLETE);
      }
      break;
 
    case ST_FAULT:
 
      allOutputsOff();
 
      // Clear only when sensor is OK and machine is cool
      if (doAck && lastTempOk && lastTempC <= SAFE_OPEN_C) {
        sh.fault = F_NONE;
        enterState(ST_IDLE);
      }
      break;
  }
 
  // ---------- HEATER: PID -> relay window ----------
  if (sh.state == ST_HEATING || sh.state == ST_HOLDING) {
 
    sh.heaterDuty = pidStep(sh.targetC, lastTempC, dt);
 
    if (now - windowStartMs >= HEATER_WINDOW_MS) {
      windowStartMs = now;
    }
 
    setHeater((now - windowStartMs) <
              (uint32_t)(sh.heaterDuty / 100.0 * HEATER_WINDOW_MS));
  }
 
  sh.heaterOn = heaterCmd;
 
  portEXIT_CRITICAL(&shMux);
}
 
void controlTask(void *param) {
 
  esp_task_wdt_add(NULL);   // reboot (outputs OFF) if this task hangs
 
  TickType_t lastWake = xTaskGetTickCount();
  uint32_t lastMs = millis();
 
  for (;;) {
 
    uint32_t nowMs = millis();
    float dt = (nowMs - lastMs) / 1000.0;
    if (dt <= 0) dt = 0.1;
    lastMs = nowMs;
 
    controlTick(dt);
 
    esp_task_wdt_reset();
    vTaskDelayUntil(&lastWake, pdMS_TO_TICKS(100));
  }
}
 
Shared getStatus() {
  portENTER_CRITICAL(&shMux);
  Shared s = sh;
  portEXIT_CRITICAL(&shMux);
  return s;
}
 
bool requestStart() {
 
  bool ok = false;
 
  portENTER_CRITICAL(&shMux);
 
  if ((sh.state == ST_IDLE || sh.state == ST_COMPLETE) && sh.tempValid) {
 
    sh.cycleCount = selectedCycles;
 
    for (int i = 0; i < MAX_CYCLES; i++) {
      sh.progTemp[i] = cycleTemp[i];
      sh.progTime[i] = cycleTime[i];
    }
 
    sh.reqStart = true;
    ok = true;
  }
 
  portEXIT_CRITICAL(&shMux);
 
  return ok;
}
 
void requestStop() {
  portENTER_CRITICAL(&shMux);
  sh.reqStop = true;
  portEXIT_CRITICAL(&shMux);
}
 
void requestAck() {
  portENTER_CRITICAL(&shMux);
  sh.reqAck = true;
  portEXIT_CRITICAL(&shMux);
}
 
const char* faultText(FaultCode f) {
  switch (f) {
    case F_TEMP_SENSOR:    return "TEMP SENSOR FAULT";
    case F_OVER_TEMP:      return "OVER TEMPERATURE";
    case F_HEATUP_TIMEOUT: return "HEAT-UP TIMEOUT";
    default:               return "FAULT";
  }
}
 
String tempString(const Shared &s) {
  if (!s.tempValid) return "--.- C";
  return String(s.tempC, 1) + " C";
}
 
// ============================================================
// TOUCH FUNCTIONS
// ============================================================
 
uint16_t readTouchRaw(uint8_t command) {
 
  digitalWrite(TFT_CS_PIN, HIGH);
 
  SPI.beginTransaction(
    SPISettings(500000, MSBFIRST, SPI_MODE0)
  );
 
  digitalWrite(TOUCH_CS, LOW);
 
  SPI.transfer(command);
  delayMicroseconds(10);
 
  uint16_t value = SPI.transfer16(0x0000);
 
  digitalWrite(TOUCH_CS, HIGH);
 
  SPI.endTransaction();
 
  return (value >> 3) & 0x0FFF;
}
 
uint16_t readTouchAverage(uint8_t command) {
 
  long total = 0;
 
  for (int i = 0; i < 5; i++) {
    total += readTouchRaw(command);
  }
 
  return total / 5;
}
 
bool getTouch(int &screenX, int &screenY) {
 
  if (digitalRead(TOUCH_IRQ) == HIGH) {
    return false;
  }
 
  uint16_t rawX = readTouchAverage(0xD0);
  uint16_t rawY = readTouchAverage(0x90);
 
  screenX = map(rawY, RAW_LEFT, RAW_RIGHT, 30, 450);
  screenY = map(rawX, RAW_TOP, RAW_BOTTOM, 30, 290);
 
  screenX = constrain(screenX, 0, 479);
  screenY = constrain(screenY, 0, 319);
 
  return true;
}
 
void waitTouchRelease() {
 
  while (digitalRead(TOUCH_IRQ) == LOW) {
    delay(10);
  }
 
  delay(50);
}
 
// ============================================================
// GRAPHIC HELPERS
// ============================================================
 
void centerText(
  String text,
  int x,
  int y,
  int size,
  uint16_t color
) {
 
  tft.setTextDatum(MC_DATUM);
  tft.setTextColor(color, BG);
  tft.setTextSize(size);
  tft.drawString(text, x, y);
}
 
void drawButton(
  int x,
  int y,
  int w,
  int h,
  String label,
  uint16_t color,
  int textSize = 2
) {
 
  tft.fillRoundRect(
    x, y, w, h, 8, color
  );
 
  tft.drawRoundRect(
    x, y, w, h, 8, WHITE
  );
 
  tft.setTextDatum(MC_DATUM);
  tft.setTextColor(WHITE, color);
  tft.setTextSize(textSize);
 
  tft.drawString(
    label,
    x + w / 2,
    y + h / 2
  );
}
 
void drawPanel(
  int x,
  int y,
  int w,
  int h,
  String title
) {
 
  tft.fillRoundRect(
    x, y, w, h, 8, PANEL
  );
 
  tft.drawRoundRect(
    x, y, w, h, 8, BLUE
  );
 
  tft.setTextDatum(TL_DATUM);
  tft.setTextColor(CYAN, PANEL);
  tft.setTextSize(2);
 
  tft.drawString(
    title,
    x + 10,
    y + 8
  );
}
 
// Live temperature in the middle of the header
String lastHeaderTemp = "";
 
void drawHeaderTemp(bool force) {
 
  Shared s = getStatus();
  String t = tempString(s);
 
  if (!force && t == lastHeaderTemp) return;
  lastHeaderTemp = t;
 
  tft.fillRect(165, 8, 150, 28, HEADER);
 
  tft.setTextDatum(MC_DATUM);
  tft.setTextColor(s.tempValid ? GREEN : RED, HEADER);
  tft.setTextSize(2);
  tft.drawString(s.tempValid ? t : "NO SENSOR", 240, 22);
}
 
void drawHeader(String title) {
 
  tft.fillRect(0, 0, 480, 45, HEADER);
 
  tft.setTextDatum(TL_DATUM);
  tft.setTextColor(CYAN, HEADER);
  tft.setTextSize(2);
 
  tft.drawString("EpiTrive", 12, 12);
 
  tft.setTextDatum(TR_DATUM);
  tft.setTextColor(WHITE, HEADER);
  tft.drawString(title, 468, 12);
 
  drawHeaderTemp(true);
}
 
void drawFooter(String text) {
 
  tft.fillRect(0, 309, 480, 11, BG);
 
  tft.setTextDatum(MC_DATUM);
  tft.setTextColor(GREY, BG);
  tft.setTextSize(1);
 
  tft.drawString(text, 240, 315);
}
 
// Clears the value area inside a panel and draws a new value
void drawPanelValue(
  int x, int y, int w, int h,
  String value, uint16_t color, int size
) {
 
  tft.fillRect(x + 4, y + 27, w - 8, h - 31, PANEL);
 
  tft.setTextDatum(MC_DATUM);
  tft.setTextColor(color, PANEL);
  tft.setTextSize(size);
  tft.drawString(value, x + w / 2, y + 27 + (h - 31) / 2);
}
 
// ============================================================
// PAGE 1 - WELCOME
// ============================================================
 
// ============================================================
// DYGNOVA LOGO - 1-bit bitmap made from the official logo
// 84 x 96 pixels, drawn in LOGO_COLOR
// ============================================================
 
#define LOGO_W      84
#define LOGO_H      96
#define LOGO_X      198     // top-left corner on screen
#define LOGO_Y      23
#define LOGO_CX     240     // centre of the logo ring on screen
#define LOGO_CY     76
#define ORBIT_R     67      // animated dot runs just outside the logo
#define LOGO_COLOR  0x05BB  // bright teal, readable on the dark background
 
const uint8_t dygnovaLogo[] PROGMEM = {
  0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x1F, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,
  0x00, 0x00, 0x00, 0x7F, 0xC0, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0xFF, 0xE0,
  0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x01, 0xFF, 0xF0, 0x00, 0x00, 0x00, 0x00, 0x00,
  0x00, 0x00, 0x00, 0x01, 0xFF, 0xF0, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x03, 0xFF,
  0xF0, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x03, 0xFF, 0xF8, 0x00, 0x00, 0x00, 0x00,
  0x00, 0x00, 0x00, 0x00, 0x03, 0xFF, 0xF8, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x03,
  0xFF, 0xF0, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x01, 0xFF, 0xF0, 0x00, 0x00, 0x00,
  0x00, 0x00, 0x00, 0x00, 0x00, 0x01, 0xFF, 0xF0, 0x00, 0x00, 0x00, 0x00, 0x00, 0x03, 0xFC, 0x00,
  0x00, 0xFF, 0xE0, 0x00, 0x00, 0x00, 0x00, 0x00, 0xFF, 0xFF, 0xF0, 0x00, 0x7F, 0xC0, 0x00, 0x00,
  0x00, 0x00, 0x07, 0xF0, 0x00, 0xFE, 0x00, 0x3F, 0x80, 0x00, 0x00, 0x00, 0x00, 0x3E, 0x00, 0x00,
  0x07, 0xC0, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0xF0, 0x00, 0x00, 0x00, 0xF0, 0x00, 0x00, 0x00,
  0x00, 0x00, 0x03, 0xC0, 0x00, 0x00, 0x00, 0x3C, 0x00, 0x00, 0x00, 0x00, 0x00, 0x0F, 0x00, 0x00,
  0x00, 0x00, 0x07, 0x00, 0x00, 0x00, 0x00, 0x00, 0x1C, 0x00, 0x00, 0x00, 0x00, 0x03, 0x00, 0x00,
  0x00, 0x00, 0x00, 0x70, 0x00, 0x00, 0x00, 0x00, 0x00, 0x1E, 0x00, 0x00, 0x00, 0x00, 0xE0, 0x00,
  0x00, 0x00, 0x00, 0x00, 0x7F, 0x80, 0x00, 0x00, 0x01, 0x80, 0x00, 0x00, 0x00, 0x00, 0x00, 0xFF,
  0xC0, 0x00, 0x00, 0x07, 0x00, 0x00, 0x00, 0x00, 0x00, 0x01, 0xFF, 0xE0, 0x00, 0x00, 0x0E, 0x00,
  0x00, 0x00, 0x00, 0x00, 0x01, 0xFF, 0xF0, 0x00, 0x00, 0x1C, 0x00, 0x00, 0x00, 0x00, 0x00, 0x03,
  0xFF, 0xF0, 0x00, 0x00, 0x18, 0x00, 0x00, 0x00, 0x00, 0x00, 0x03, 0xFF, 0xF8, 0x00, 0x00, 0x30,
  0x00, 0x00, 0x00, 0x00, 0x00, 0x03, 0xFF, 0xF8, 0x00, 0x00, 0x60, 0x00, 0x00, 0x00, 0x00, 0x00,
  0x03, 0xFF, 0xF8, 0x00, 0x00, 0xC0, 0x00, 0x00, 0x00, 0x00, 0x00, 0x03, 0xFF, 0xF8, 0x00, 0x01,
  0xC0, 0x00, 0x00, 0x00, 0x00, 0x00, 0x03, 0xFF, 0xF8, 0x00, 0x01, 0x80, 0x00, 0x00, 0x00, 0x00,
  0x00, 0x03, 0xFF, 0xF8, 0x00, 0x03, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x03, 0xFF, 0xF8, 0x00,
  0x03, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x03, 0xFF, 0xF8, 0x00, 0x06, 0x00, 0x00, 0x00, 0x00,
  0x00, 0x00, 0x03, 0xFF, 0xF8, 0x00, 0x0C, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x03, 0xFF, 0xF9,
  0x00, 0x0C, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x03, 0xFF, 0xF9, 0x00, 0x18, 0x00, 0x00, 0x00,
  0x00, 0x00, 0x00, 0x03, 0xFF, 0xF9, 0x80, 0x18, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x03, 0xFF,
  0xF9, 0x80, 0x18, 0x00, 0x3F, 0xFF, 0xFF, 0xFF, 0xF0, 0x03, 0xFF, 0xF8, 0x80, 0x30, 0x01, 0xFF,
  0xFF, 0xFF, 0xFF, 0xFC, 0x03, 0xFF, 0xF8, 0xC0, 0x30, 0x07, 0xFF, 0xFF, 0xFF, 0xFF, 0xFE, 0x03,
  0xFF, 0xF8, 0xC0, 0x20, 0x1F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0x03, 0xFF, 0xF8, 0x40, 0x60, 0x3F,
  0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0x83, 0xFF, 0xF8, 0x60, 0x60, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF,
  0x83, 0xFF, 0xF8, 0x60, 0x60, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0x83, 0xFF, 0xF8, 0x60, 0x40,
  0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0x83, 0xFF, 0xF8, 0x20, 0xC1, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF,
  0xFF, 0x83, 0xFF, 0xF8, 0x30, 0xC3, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0x83, 0xFF, 0xF8, 0x30,
  0xC3, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0x83, 0xFF, 0xF8, 0x30, 0xC3, 0xFF, 0xFF, 0xFF, 0xFF,
  0xFF, 0xFF, 0x03, 0xFF, 0xF8, 0x30, 0xC7, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFE, 0x03, 0xFF, 0xF8,
  0x30, 0xC7, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFC, 0x03, 0xFF, 0xF8, 0x30, 0xC7, 0xFF, 0xFF, 0xFF,
  0xFF, 0xFF, 0xF0, 0x03, 0xFF, 0xF8, 0x30, 0xC7, 0xFF, 0xF0, 0x00, 0x00, 0x00, 0x00, 0x03, 0xFF,
  0xF8, 0x30, 0xC7, 0xFF, 0xE0, 0x00, 0x00, 0x00, 0x00, 0x03, 0xFF, 0xF8, 0x30, 0xC7, 0xFF, 0xE0,
  0x00, 0x00, 0x00, 0x00, 0x03, 0xFF, 0xF8, 0x30, 0xC7, 0xFF, 0xE0, 0x00, 0x00, 0x00, 0x00, 0x03,
  0xFF, 0xF8, 0x30, 0xC7, 0xFF, 0xE0, 0x00, 0x00, 0x00, 0x00, 0x03, 0xFF, 0xF8, 0x30, 0xC7, 0xFF,
  0xE0, 0x00, 0x00, 0x00, 0x00, 0x03, 0xFF, 0xF8, 0x30, 0xC7, 0xFF, 0xE0, 0x00, 0x00, 0x00, 0x00,
  0x03, 0xFF, 0xF8, 0x30, 0xC7, 0xFF, 0xE0, 0x00, 0x00, 0x00, 0x00, 0x03, 0xFF, 0xF8, 0x30, 0x47,
  0xFF, 0xE0, 0x00, 0x00, 0x00, 0x00, 0x03, 0xFF, 0xF8, 0x20, 0x47, 0xFF, 0xE0, 0x00, 0x00, 0x00,
  0x00, 0x03, 0xFF, 0xF8, 0x20, 0x67, 0xFF, 0xE0, 0x00, 0x00, 0x00, 0x00, 0x03, 0xFF, 0xF8, 0x60,
  0x67, 0xFF, 0xE0, 0x00, 0x00, 0x00, 0x00, 0x03, 0xFF, 0xF8, 0x60, 0x67, 0xFF, 0xE0, 0x00, 0x00,
  0x00, 0x00, 0x03, 0xFF, 0xF8, 0x60, 0x07, 0xFF, 0xE0, 0x00, 0x00, 0x00, 0x00, 0x03, 0xFF, 0xF8,
  0xC0, 0x07, 0xFF, 0xE0, 0x00, 0x00, 0x00, 0x00, 0x03, 0xFF, 0xF8, 0xC0, 0x07, 0xFF, 0xE0, 0x00,
  0x00, 0x00, 0x00, 0x03, 0xFF, 0xF8, 0xC0, 0x07, 0xFF, 0xE0, 0x00, 0x00, 0x00, 0x00, 0x03, 0xFF,
  0xF9, 0x80, 0x07, 0xFF, 0xE0, 0x00, 0x00, 0x00, 0x00, 0x03, 0xFF, 0xF9, 0x80, 0x07, 0xFF, 0xE0,
  0x00, 0x00, 0x00, 0x00, 0x03, 0xFF, 0xF9, 0x00, 0x07, 0xFF, 0xE0, 0x00, 0x00, 0x00, 0x00, 0x03,
  0xFF, 0xF9, 0x00, 0x07, 0xFF, 0xE0, 0x00, 0x00, 0x00, 0x00, 0x03, 0xFF, 0xF8, 0x00, 0x07, 0xFF,
  0xE0, 0x00, 0x00, 0x00, 0x00, 0x03, 0xFF, 0xF8, 0x00, 0x07, 0xFF, 0xE0, 0x00, 0x00, 0x00, 0x00,
  0x03, 0xFF, 0xF8, 0x00, 0x07, 0xFF, 0xF0, 0x00, 0x00, 0x00, 0x00, 0x07, 0xFF, 0xF0, 0x00, 0x07,
  0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xF0, 0x00, 0x07, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF,
  0xFF, 0xFF, 0xFF, 0xF0, 0x00, 0x07, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xF0, 0x00,
  0x03, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xE0, 0x00, 0x03, 0xFF, 0xFF, 0xFF, 0xFF,
  0xFF, 0xFF, 0xFF, 0xFF, 0xE0, 0x00, 0x01, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xE0,
  0x00, 0x01, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xC0, 0x00, 0x00, 0xFF, 0xFF, 0xFF,
  0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0x80, 0x00, 0x00, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF,
  0x00, 0x00, 0x00, 0x3F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFE, 0x00, 0x00, 0x00, 0x1F, 0xFF,
  0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFC, 0x00, 0x00, 0x00, 0x0F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF,
  0xF8, 0x00, 0x00, 0x00, 0x03, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xE0, 0x00, 0x00, 0x00, 0x00,
  0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0x80, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,
  0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,
  0x00, 0x00, 0x07, 0xC0, 0x00, 0x3E, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x01, 0xFF, 0xFF,
  0xF8, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x1F, 0xFF, 0x80, 0x00, 0x00, 0x00, 0x00,
};
 
int lastDotX = -1;   // animated dot position
int lastDotY = -1;
 
void drawLogo() {
  tft.drawBitmap(LOGO_X, LOGO_Y, dygnovaLogo, LOGO_W, LOGO_H, LOGO_COLOR);
}
 
void drawWelcomeBase() {
 
  tft.fillScreen(BG);
 
  tft.fillRect(0, 0, 480, 5, CYAN);
  tft.fillRect(0, 315, 480, 5, CYAN);
 
  // Logo
  drawLogo();
  lastDotX = -1;   // nothing to erase on a fresh screen
 
  // Company name under the logo
  tft.setTextDatum(MC_DATUM);
  tft.setTextColor(LOGO_COLOR, BG);
  tft.setTextSize(2);
  tft.drawString("DYGNOVA", 240, 156);
 
  // Product name
  tft.setTextColor(WHITE, BG);
  tft.setTextSize(4);
  tft.drawString("EpiTrive", 240, 182);
 
  tft.setTextColor(CYAN, BG);
  tft.setTextSize(2);
  tft.drawString(
    "ANTIGEN RETRIEVAL SYSTEM",
    240, 212
  );
 
  tft.setTextColor(GREY, BG);
  tft.setTextSize(1);
  tft.drawString(
    "SOFTWARE VERSION 1.1.0",
    240, 230
  );
 
  drawButton(
    140, 242, 200, 44,
    "START", BLUE, 3
  );
 
  // Footer sits below the button (no overlap)
  tft.setTextDatum(MC_DATUM);
  tft.setTextColor(GREY, BG);
  tft.setTextSize(1);
  tft.drawString(
    "DYGNOVA TECHNOLOGIES",
    240, 302
  );
}
 
// Light animation: one small dot circles outside the logo.
// Only the old dot is erased, so the logo itself is never redrawn.
 
void drawWelcomeAnimation() {
 
  if (millis() - lastAnimationTime < ANIMATION_INTERVAL) {
    return;
  }
 
  lastAnimationTime = millis();
 
  logoAngle += 4;
 
  if (logoAngle >= 360) {
    logoAngle = 0;
  }
 
  if (lastDotX >= 0) {
    tft.fillCircle(lastDotX, lastDotY, 3, BG);
  }
 
  float angleRad = logoAngle * 0.0174533;
 
  lastDotX = LOGO_CX + cos(angleRad) * ORBIT_R;
  lastDotY = LOGO_CY + sin(angleRad) * ORBIT_R;
 
  tft.fillCircle(lastDotX, lastDotY, 3, CYAN);
}
 
void openWelcomePage() {
 
  currentPage = PAGE_WELCOME;
 
  logoAngle = 0;
  lastDotX = -1;
 
  drawWelcomeBase();
}
 
// ============================================================
// PAGE 2 - MODE SELECTION
// ============================================================
 
void updateModeCards();    // defined below
void updateCycleCount();   // defined below
 
void drawModePage() {
 
  tft.fillScreen(BG);
  drawHeader("MODE SELECT");
 
  // Default mode card
  uint16_t defaultColor =
    (selectedMode == MODE_DEFAULT) ? GREEN : BLUE;
 
  tft.fillRoundRect(
    25, 65, 205, 90, 10, PANEL
  );
 
  tft.drawRoundRect(
    25, 65, 205, 90, 10, defaultColor
  );
 
  tft.setTextDatum(MC_DATUM);
  tft.setTextColor(WHITE, PANEL);
  tft.setTextSize(2);
  tft.drawString("DEFAULT MODE", 127, 94);
 
  tft.setTextColor(GREY, PANEL);
  tft.setTextSize(1);
  tft.drawString("Preset parameters", 127, 123);
 
  // Custom mode card
  uint16_t customColor =
    (selectedMode == MODE_CUSTOM) ? GREEN : BLUE;
 
  tft.fillRoundRect(
    250, 65, 205, 90, 10, PANEL
  );
 
  tft.drawRoundRect(
    250, 65, 205, 90, 10, customColor
  );
 
  tft.setTextColor(WHITE, PANEL);
  tft.setTextSize(2);
  tft.drawString("CUSTOM MODE", 352, 94);
 
  tft.setTextColor(GREY, PANEL);
  tft.setTextSize(1);
  tft.drawString("Manual parameters", 352, 123);
 
  // Cycle selection
  drawPanel(25, 170, 430, 90, "NUMBER OF CYCLES");
 
  drawButton(55, 205, 70, 42, "-", BLUE, 3);
  drawButton(355, 205, 70, 42, "+", BLUE, 3);
 
  tft.setTextDatum(MC_DATUM);
  tft.setTextColor(WHITE, PANEL);
  tft.setTextSize(4);
  updateCycleCount();
  updateModeCards();
 
  // Navigation
  drawButton(15, 278, 130, 32, "BACK", PANEL2);
  drawButton(335, 278, 130, 32, "NEXT", GREEN);
 
  drawFooter("SELECT MODE AND CYCLES");
}
 
// ---- Partial updates for the Mode page (no full-screen redraw) ----
 
void updateModeCards() {
 
  uint16_t defaultColor =
    (selectedMode == MODE_DEFAULT) ? GREEN : BLUE;
  uint16_t customColor =
    (selectedMode == MODE_CUSTOM) ? GREEN : BLUE;
 
  // Only the card borders change (2 px thick so the selection is clear)
  tft.drawRoundRect(25, 65, 205, 90, 10, defaultColor);
  tft.drawRoundRect(26, 66, 203, 88, 9, defaultColor);
 
  tft.drawRoundRect(250, 65, 205, 90, 10, customColor);
  tft.drawRoundRect(251, 66, 203, 88, 9, customColor);
}
 
void updateCycleCount() {
 
  tft.fillRect(130, 207, 220, 38, PANEL);
 
  tft.setTextDatum(MC_DATUM);
  tft.setTextColor(WHITE, PANEL);
  tft.setTextSize(4);
  tft.drawString(String(selectedCycles), 240, 225);
}
 
// ============================================================
// PAGE 3 - CYCLE CONFIGURATION
// ============================================================
 
void drawCyclePage() {
 
  tft.fillScreen(BG);
 
  drawHeader("CYCLE SETUP");
 
  // Cycle heading
  tft.fillRoundRect(
    115, 53, 250, 35, 8, PANEL2
  );
 
  tft.setTextDatum(MC_DATUM);
  tft.setTextColor(CYAN, PANEL2);
  tft.setTextSize(2);
 
  tft.drawString(
    "CYCLE " + String(currentSetupCycle + 1),
    240, 70
  );
 
  // Temperature
  drawPanel(20, 100, 440, 82, "TEMPERATURE");
 
  tft.setTextDatum(MC_DATUM);
  tft.setTextColor(WHITE, PANEL);
  tft.setTextSize(4);
 
  tft.drawString(
    String(cycleTemp[currentSetupCycle]) + " C",
    240, 140
  );
 
  drawButton(35, 145, 90, 30, "-", BLUE);
  drawButton(355, 145, 90, 30, "+", BLUE);
 
  // Time
  drawPanel(20, 190, 440, 82, "HOLD TIME (MIN)");
 
  tft.setTextDatum(MC_DATUM);
  tft.setTextColor(WHITE, PANEL);
  tft.setTextSize(4);
 
  tft.drawString(
    String(cycleTime[currentSetupCycle]) + " min",
    240, 230
  );
 
  drawButton(35, 235, 90, 30, "-", BLUE);
  drawButton(355, 235, 90, 30, "+", BLUE);
 
  // Navigation
  drawButton(10, 282, 110, 32, "BACK", PANEL2);
 
  drawButton(
    130, 282, 100, 32,
    "PREV", BLUE
  );
 
  drawButton(
    240, 282, 100, 32,
    "NEXT", BLUE
  );
 
  drawButton(
    350, 282, 120, 32,
    "REVIEW", GREEN
  );
 
  drawFooter(
    "CYCLE " + String(currentSetupCycle + 1) +
    " OF " + String(selectedCycles)
  );
}
 
// ---- Partial updates for the Cycle page (no full-screen redraw) ----
 
void updateCycleHeading() {
 
  tft.fillRoundRect(115, 53, 250, 35, 8, PANEL2);
 
  tft.setTextDatum(MC_DATUM);
  tft.setTextColor(CYAN, PANEL2);
  tft.setTextSize(2);
  tft.drawString("CYCLE " + String(currentSetupCycle + 1), 240, 70);
 
  drawFooter(
    "CYCLE " + String(currentSetupCycle + 1) +
    " OF " + String(selectedCycles)
  );
}
 
void updateCycleTemp() {
 
  // value box sits between the - and + buttons
  tft.fillRect(130, 122, 220, 38, PANEL);
 
  tft.setTextDatum(MC_DATUM);
  tft.setTextColor(WHITE, PANEL);
  tft.setTextSize(4);
  tft.drawString(String(cycleTemp[currentSetupCycle]) + " C", 240, 140);
}
 
void updateCycleTime() {
 
  tft.fillRect(130, 212, 220, 38, PANEL);
 
  tft.setTextDatum(MC_DATUM);
  tft.setTextColor(WHITE, PANEL);
  tft.setTextSize(4);
  tft.drawString(String(cycleTime[currentSetupCycle]) + " min", 240, 230);
}
 
void updateCycleAll() {
  updateCycleHeading();
  updateCycleTemp();
  updateCycleTime();
}
 
// ============================================================
// PAGE 4 - REVIEW
// ============================================================
 
void drawReviewPage() {
 
  tft.fillScreen(BG);
 
  drawHeader("REVIEW");
 
  // Column titles
  tft.fillRoundRect(
    15, 52, 450, 28, 5, BLUE
  );
 
  tft.setTextDatum(MC_DATUM);
  tft.setTextColor(WHITE, BLUE);
  tft.setTextSize(2);
 
  tft.drawString("CYCLE", 70, 66);
  tft.drawString("TEMP", 230, 66);
  tft.drawString("TIME", 380, 66);
 
  // Cycle rows
  for (int i = 0; i < selectedCycles; i++) {
 
    int rowY = 85 + i * 37;
 
    uint16_t rowColor = PANEL;
 
    tft.fillRoundRect(
      15, rowY, 450, 32, 5, rowColor
    );
 
    tft.drawRoundRect(
      15, rowY, 450, 32, 5, BLUE
    );
 
    tft.setTextDatum(MC_DATUM);
    tft.setTextColor(WHITE, rowColor);
    tft.setTextSize(2);
 
    tft.drawString(
      String(i + 1),
      70, rowY + 16
    );
 
    tft.drawString(
      String(cycleTemp[i]) + " C",
      230, rowY + 16
    );
 
    tft.drawString(
      String(cycleTime[i]) + " min",
      380, rowY + 16
    );
  }
 
  // Navigation
  drawButton(15, 278, 130, 34, "BACK", PANEL2);
  drawButton(175, 278, 130, 34, "EDIT", BLUE);
  drawButton(335, 278, 130, 34, "START", GREEN);
 
  drawFooter("TO EDIT: TOUCH A CYCLE ROW");
}
 
// ============================================================
// PAGE 5 - RUNNING (live values)
// ============================================================
 
// Last drawn values, so we only redraw what changed (no flicker)
String rsStatus, rsCycle, rsActual, rsSet, rsTime, rsInfo, rsButton;
 
void updateRunningPage();   // defined below
 
void drawRunningPage() {
 
  tft.fillScreen(BG);
 
  drawHeader("PROCESS");
 
  // Panels (values are filled by updateRunningPage)
  drawPanel(20, 95, 210, 65, "CYCLE");
  drawPanel(250, 95, 210, 65, "ACTUAL TEMP");
  drawPanel(20, 170, 210, 75, "SET TEMP");
  drawPanel(250, 170, 210, 75, "TIME REMAINING");
 
  drawFooter(OUTPUTS_ENABLED ?
             "HEATER OUTPUT ACTIVE" :
             (TEMP_SIMULATION ? "SIMULATED TEMP - OUTPUTS LOCKED" :
                                "TEST MODE - HEATER OUTPUT LOCKED OFF"));
 
  // Force full refresh of all live values
  rsStatus = rsCycle = rsActual = rsSet = rsTime = rsInfo = rsButton = "";
 
  updateRunningPage();
}
 
void updateRunningPage() {
 
  Shared s = getStatus();
 
  // ---- status banner ----
  String status;
  uint16_t bannerColor;
  uint16_t bannerText = BLACK;
 
  switch (s.state) {
    case ST_HEATING:
      status = uiStopped ? "STOPPING" : "HEATING";
      bannerColor = ORANGE;
      break;
    case ST_HOLDING:
      status = "HOLDING";
      bannerColor = GREEN;
      break;
    case ST_COOLING:
      status = uiStopped ? "STOPPED - COOLING" : "COOLING";
      bannerColor = CYAN;
      break;
    case ST_FAULT:
      status = faultText(s.fault);
      bannerColor = RED;
      bannerText = WHITE;
      break;
    default:
      status = "STARTING";
      bannerColor = ORANGE;
      break;
  }
 
  statusText = status;
 
  if (status != rsStatus) {
    rsStatus = status;
    tft.fillRoundRect(95, 52, 290, 32, 8, bannerColor);
    tft.setTextDatum(MC_DATUM);
    tft.setTextColor(bannerText, bannerColor);
    tft.setTextSize(2);
    tft.drawString(status, 240, 68);
  }
 
  // ---- cycle ----
  currentRunningCycle = s.cycleIdx;
 
  String cyc = String(s.cycleIdx + 1) + " / " + String(selectedCycles);
 
  if (cyc != rsCycle) {
    rsCycle = cyc;
    drawPanelValue(20, 95, 210, 65, cyc, WHITE, 3);
  }
 
  // ---- actual temperature ----
  String act = s.tempValid ? String(s.tempC, 1) + " C" : "NO SENSOR";
 
  if (act != rsActual) {
    rsActual = act;
    drawPanelValue(250, 95, 210, 65, act,
                   s.tempValid ? GREEN : RED,
                   s.tempValid ? 3 : 2);
  }
 
  // ---- set temperature ----
  String set = String(cycleTemp[s.cycleIdx]) + " C";
 
  if (set != rsSet) {
    rsSet = set;
    drawPanelValue(20, 170, 210, 75, set, CYAN, 3);
  }
 
  // ---- hold time ----
  remainingSeconds = s.holdRemainingSec;
 
  char timeString[10];
  sprintf(timeString, "%02d:%02d",
          remainingSeconds / 60, remainingSeconds % 60);
 
  String tm = String(timeString);
  if (s.state == ST_HEATING) tm += " W";   // W = waiting to reach temp
 
  if (tm != rsTime) {
    rsTime = tm;
    drawPanelValue(250, 170, 210, 75, tm,
                   s.state == ST_HOLDING ? WHITE : GREY, 3);
  }
 
  // ---- heater / pressure info line ----
  String info = "Heater: ";
  info += s.heaterOn ? "ON " : "OFF ";
  info += String((int)s.heaterDuty) + "%   Pressure: -- bar";
 
  if (info != rsInfo) {
    rsInfo = info;
    tft.fillRect(20, 250, 440, 22, BG);
    tft.setTextDatum(MC_DATUM);
    tft.setTextColor(GREY, BG);
    tft.setTextSize(2);
    tft.drawString(info, 240, 261);
  }
 
  // ---- button: STOP normally, RESET in fault ----
  String btn = (s.state == ST_FAULT) ? "RESET" : "STOP";
 
  if (btn != rsButton) {
    rsButton = btn;
    tft.fillRect(135, 276, 210, 34, BG);
    drawButton(140, 276, 200, 32, btn,
               s.state == ST_FAULT ? ORANGE : RED, 2);
  }
}
 
// ============================================================
// PAGE 6 - COMPLETE
// ============================================================
 
void drawCompletePage() {
 
  tft.fillScreen(BG);
 
  tft.fillRect(0, 0, 480, 6, GREEN);
 
  // Success symbol
  tft.drawCircle(240, 95, 45, GREEN);
  tft.drawCircle(240, 95, 35, CYAN);
 
  tft.setTextDatum(MC_DATUM);
  tft.setTextColor(GREEN, BG);
  tft.setTextSize(5);
 
  tft.drawString("OK", 240, 95);
 
  // Title
  tft.setTextColor(WHITE, BG);
  tft.setTextSize(3);
 
  tft.drawString("PROCESS COMPLETE", 240, 165);
 
  // Result
  tft.setTextColor(CYAN, BG);
  tft.setTextSize(2);
 
  tft.drawString(
    String(completedCycles) + " CYCLES COMPLETED",
    240, 205
  );
 
  // Warning + current temperature
  Shared s = getStatus();
 
  tft.setTextColor(ORANGE, BG);
  tft.setTextSize(1);
 
  tft.drawString(
    "WAIT FOR SAFE COOLING BEFORE OPENING  -  NOW " + tempString(s),
    240, 235
  );
 
  // Home
  drawButton(
    140, 270, 200, 45,
    "HOME", BLUE, 2
  );
 
  tft.setTextColor(GREY, BG);
  tft.setTextSize(1);
 
  tft.drawString(
    "DYGNOVA TECHNOLOGIES",
    240, 310
  );
}
 
// ============================================================
// PAGE DRAW ROUTER
// ============================================================
 
void drawCurrentPage() {
 
  switch (currentPage) {
 
    case PAGE_WELCOME:
      drawWelcomeBase();
      break;
 
    case PAGE_MODE:
      drawModePage();
      break;
 
    case PAGE_CYCLE:
      drawCyclePage();
      break;
 
    case PAGE_REVIEW:
      drawReviewPage();
      break;
 
    case PAGE_RUNNING:
      drawRunningPage();
      break;
 
    case PAGE_COMPLETE:
      drawCompletePage();
      break;
  }
}
 
// ============================================================
// MODE SELECTION
// ============================================================
 
void selectDefaultMode() {
 
  selectedMode = MODE_DEFAULT;
 
  for (int i = 0; i < MAX_CYCLES; i++) {
    cycleTemp[i] = 121;
    cycleTime[i] = 20;
  }
 
  updateModeCards();
}
 
void selectCustomMode() {
 
  selectedMode = MODE_CUSTOM;
 
  updateModeCards();
}
 
// ============================================================
// PROCESS START / STOP
// ============================================================
 
void startProcess() {
 
  if (!requestStart()) {
    drawFooter("CANNOT START: CHECK TEMPERATURE SENSOR");
    Serial.println("Start rejected (sensor not valid or machine busy)");
    return;
  }
 
  completedCycles = 0;
  currentRunningCycle = 0;
  remainingSeconds = cycleTime[0] * 60;
  uiStopped = false;
  startPressedMs = millis();
 
  statusText = "RUNNING";
 
  currentPage = PAGE_RUNNING;
 
  drawRunningPage();
}
 
void stopProcess() {
 
  uiStopped = true;
  requestStop();
 
  statusText = "STOPPED";
  // Stay on the running page until cooled, then go to review
}
 
// Called from loop() while on the running page
void checkProcessFinished() {
 
  // Control task needs a moment to pick up the START request
  if (millis() - startPressedMs < 1000) return;
 
  Shared s = getStatus();
 
  if (s.state == ST_COMPLETE) {
 
    if (uiStopped) {
      requestAck();
      uiStopped = false;
      currentPage = PAGE_REVIEW;
      drawReviewPage();
    }
    else {
      completedCycles = selectedCycles;
      statusText = "COMPLETE";
      currentPage = PAGE_COMPLETE;
      drawCompletePage();
    }
    return;
  }
 
  // Fault was reset -> back to review
  if (s.state == ST_IDLE) {
    uiStopped = false;
    currentPage = PAGE_REVIEW;
    drawReviewPage();
  }
}
 
// ============================================================
// RESET PROCESS SETTINGS
// ============================================================
 
void resetSettings() {
 
  requestAck();
 
  selectedMode = MODE_DEFAULT;
 
  selectedCycles = 1;
  currentSetupCycle = 0;
  currentRunningCycle = 0;
  completedCycles = 0;
  remainingSeconds = 0;
 
  uiStopped = false;
 
  for (int i = 0; i < MAX_CYCLES; i++) {
    cycleTemp[i] = 121;
    cycleTime[i] = 20;
  }
 
  statusText = "IDLE";
 
  currentPage = PAGE_WELCOME;
 
  drawWelcomeBase();
}
 
// ============================================================
// TOUCH - PAGE 1
// ============================================================
 
void handleWelcomeTouch(int x, int y) {
 
  if (x >= 140 && x <= 340 &&
      y >= 237 && y <= 292) {
 
    currentPage = PAGE_MODE;
 
    drawModePage();
  }
}
 
// ============================================================
// TOUCH - PAGE 2
// ============================================================
 
void handleModeTouch(int x, int y) {
 
  // Default mode
  if (x >= 25 && x <= 230 &&
      y >= 65 && y <= 155) {
 
    selectDefaultMode();
    return;
  }
 
  // Custom mode
  if (x >= 250 && x <= 455 &&
      y >= 65 && y <= 155) {
 
    selectCustomMode();
    return;
  }
 
  // Cycle decrease
  if (x >= 55 && x <= 125 &&
      y >= 205 && y <= 247) {
 
    if (selectedCycles > 1) {
      selectedCycles--;
    }
 
    updateCycleCount();
    return;
  }
 
  // Cycle increase
  if (x >= 355 && x <= 430 &&
      y >= 205 && y <= 247) {
 
    if (selectedCycles < MAX_CYCLES) {
      selectedCycles++;
    }
 
    updateCycleCount();
    return;
  }
 
  // Back
  if (x >= 15 && x <= 145 &&
      y >= 278 && y <= 312) {
 
    currentPage = PAGE_WELCOME;
    drawWelcomeBase();
    return;
  }
 
  // Next
  if (x >= 335 && x <= 465 &&
      y >= 278 && y <= 312) {
 
    currentSetupCycle = 0;
 
    // Default mode presets
    if (selectedMode == MODE_DEFAULT) {
 
      for (int i = 0; i < selectedCycles; i++) {
        cycleTemp[i] = 121;
        cycleTime[i] = 20;
      }
    }
 
    currentPage = PAGE_CYCLE;
    drawCyclePage();
    return;
  }
}
 
// ============================================================
// TOUCH - PAGE 3
// ============================================================
 
void handleCycleTouch(int x, int y) {
 
  // Temperature decrease
  if (x >= 35 && x <= 125 &&
      y >= 145 && y <= 175) {
 
    if (cycleTemp[currentSetupCycle] > 1) {
      cycleTemp[currentSetupCycle]--;
    }
 
    updateCycleTemp();
    return;
  }
 
  // Temperature increase
  if (x >= 355 && x <= 445 &&
      y >= 145 && y <= 175) {
 
    if (cycleTemp[currentSetupCycle] < 130) {
      cycleTemp[currentSetupCycle]++;
    }
 
    updateCycleTemp();
    return;
  }
 
  // Time decrease
  if (x >= 35 && x <= 125 &&
      y >= 235 && y <= 265) {
 
    if (cycleTime[currentSetupCycle] > 1) {
      cycleTime[currentSetupCycle]--;
    }
 
    updateCycleTime();
    return;
  }
 
  // Time increase
  if (x >= 355 && x <= 445 &&
      y >= 235 && y <= 265) {
 
    if (cycleTime[currentSetupCycle] < 99) {
      cycleTime[currentSetupCycle]++;
    }
 
    updateCycleTime();
    return;
  }
 
  // Back to mode selection
  if (x >= 10 && x <= 120 &&
      y >= 282 && y <= 314) {
 
    currentPage = PAGE_MODE;
    drawModePage();
    return;
  }
 
  // Previous cycle
  if (x >= 130 && x <= 230 &&
      y >= 282 && y <= 314) {
 
    if (currentSetupCycle > 0) {
      currentSetupCycle--;
    }
 
    updateCycleAll();
    return;
  }
 
  // Next cycle
  if (x >= 240 && x <= 340 &&
      y >= 282 && y <= 314) {
 
    if (currentSetupCycle < selectedCycles - 1) {
      currentSetupCycle++;
    }
    else {
      // Last cycle -> Review
      currentPage = PAGE_REVIEW;
      drawReviewPage();
      return;
    }
 
    updateCycleAll();
    return;
  }
 
  // Review
  if (x >= 350 && x <= 470 &&
      y >= 282 && y <= 314) {
 
    currentPage = PAGE_REVIEW;
    drawReviewPage();
    return;
  }
}
 
// ============================================================
// TOUCH - PAGE 4
// ============================================================
 
void handleReviewTouch(int x, int y) {
 
  // Select cycle row to edit
  for (int i = 0; i < selectedCycles; i++) {
 
    int rowY = 85 + i * 37;
 
    if (x >= 15 && x <= 465 &&
        y >= rowY && y <= rowY + 32) {
 
      currentSetupCycle = i;
 
      currentPage = PAGE_CYCLE;
      drawCyclePage();
 
      return;
    }
  }
 
  // Back
  if (x >= 15 && x <= 145 &&
      y >= 278 && y <= 312) {
 
    currentPage = PAGE_CYCLE;
    drawCyclePage();
    return;
  }
 
  // Edit
  if (x >= 175 && x <= 305 &&
      y >= 278 && y <= 312) {
 
    currentSetupCycle = 0;
 
    currentPage = PAGE_CYCLE;
    drawCyclePage();
    return;
  }
 
  // Start
  if (x >= 335 && x <= 465 &&
      y >= 278 && y <= 312) {
 
    startProcess();
    return;
  }
}
 
// ============================================================
// TOUCH - PAGE 5
// ============================================================
 
void handleRunningTouch(int x, int y) {
 
  // STOP / RESET button
  if (x >= 140 && x <= 340 &&
      y >= 276 && y <= 316) {
 
    Shared s = getStatus();
 
    if (s.state == ST_FAULT) {
      requestAck();   // clears only when cool and sensor OK
      if (!(s.tempValid && s.tempC <= SAFE_OPEN_C)) {
        drawFooter("RESET ALLOWED WHEN SENSOR OK AND BELOW " +
                   String((int)SAFE_OPEN_C) + " C");
      }
    }
    else {
      stopProcess();
    }
  }
}
 
// ============================================================
// TOUCH - PAGE 6
// ============================================================
 
void handleCompleteTouch(int x, int y) {
 
  // HOME
  if (x >= 140 && x <= 340 &&
      y >= 270 && y <= 315) {
 
    resetSettings();
  }
}
 
// ============================================================
// MASTER TOUCH ROUTER
// ============================================================
 
void handleTouch(int x, int y) {
 
  Serial.print("Touch: ");
  Serial.print(x);
  Serial.print(", ");
  Serial.println(y);
 
  switch (currentPage) {
 
    case PAGE_WELCOME:
      handleWelcomeTouch(x, y);
      break;
 
    case PAGE_MODE:
      handleModeTouch(x, y);
      break;
 
    case PAGE_CYCLE:
      handleCycleTouch(x, y);
      break;
 
    case PAGE_REVIEW:
      handleReviewTouch(x, y);
      break;
 
    case PAGE_RUNNING:
      handleRunningTouch(x, y);
      break;
 
    case PAGE_COMPLETE:
      handleCompleteTouch(x, y);
      break;
  }
}
 
// ============================================================
// SERIAL LOG (once per second)
// ============================================================
 
unsigned long lastSerialLog = 0;
 
void serialLog() {
 
  if (millis() - lastSerialLog < 1000) return;
  lastSerialLog = millis();
 
  Shared s = getStatus();
 
  const char* names[] = {
    "IDLE", "HEATING", "HOLDING", "COOLING", "COMPLETE", "FAULT"
  };
 
  Serial.print("State=");
  Serial.print(names[s.state]);
  Serial.print("  T=");
  if (s.tempValid) Serial.print(s.tempC, 2);
  else Serial.print("INVALID");
  Serial.print("  Target=");
  Serial.print(s.targetC, 0);
  Serial.print("  Hold=");
  Serial.print(s.holdRemainingSec);
  Serial.print("s  Heater=");
  Serial.print(s.heaterOn ? "ON" : "OFF");
  Serial.print(" (");
  Serial.print((int)s.heaterDuty);
  Serial.print("%)");
 
  if (s.rtdFault) {
    Serial.print("  RTD FAULT 0x");
    Serial.print(s.rtdFault, HEX);
    if (s.rtdFault & MAX31865_FAULT_HIGHTHRESH) Serial.print(" [open probe?]");
    if (s.rtdFault & MAX31865_FAULT_LOWTHRESH)  Serial.print(" [short?]");
  }
 
  Serial.println(OUTPUTS_ENABLED ? "" : "  [OUTPUTS LOCKED]");
}
 
// ============================================================
// SETUP
// ============================================================
 
void setup() {
 
  // FIRST: relays OFF before anything else
  digitalWrite(RELAY_HEATER, RELAY_OFF);
  digitalWrite(RELAY_PUMP, RELAY_OFF);
  pinMode(RELAY_HEATER, OUTPUT);
  pinMode(RELAY_PUMP, OUTPUT);
  allOutputsOff();
 
  // All SPI chip-selects HIGH (inactive) before any SPI starts,
  // so no device fights on the bus while the TFT initialises
  pinMode(TFT_CS_PIN, OUTPUT);
  digitalWrite(TFT_CS_PIN, HIGH);
  pinMode(TOUCH_CS, OUTPUT);
  digitalWrite(TOUCH_CS, HIGH);
  pinMode(RTD_CS, OUTPUT);
  digitalWrite(RTD_CS, HIGH);
 
  Serial.begin(115200);
  delay(200);   // let the supply settle before the display powers up
 
  // Why did the ESP32 restart? (helps find boot problems)
  esp_reset_reason_t why = esp_reset_reason();
  Serial.println();
  Serial.print("Reset reason: ");
  switch (why) {
    case ESP_RST_POWERON:  Serial.println("power on (normal)"); break;
    case ESP_RST_SW:       Serial.println("software restart"); break;
    case ESP_RST_PANIC:    Serial.println("CRASH (code panic)"); break;
    case ESP_RST_TASK_WDT:
    case ESP_RST_INT_WDT:
    case ESP_RST_WDT:      Serial.println("WATCHDOG (code stuck)"); break;
    case ESP_RST_BROWNOUT: Serial.println("BROWNOUT - power supply too weak / voltage dip"); break;
    case ESP_RST_EXT:      Serial.println("EN/reset button"); break;
    default:               Serial.println((int)why); break;
  }
 
  pinMode(TFT_CS_PIN, OUTPUT);
  pinMode(TOUCH_CS, OUTPUT);
  pinMode(TOUCH_IRQ, INPUT_PULLUP);
 
  digitalWrite(TFT_CS_PIN, HIGH);
  digitalWrite(TOUCH_CS, HIGH);
 
  SPI.begin(
    SPI_CLK,
    SPI_MISO,
    SPI_MOSI,
    TFT_CS_PIN
  );
 
  tft.init();
  tft.setRotation(1);
 
  tft.fillScreen(BG);
 
  // PT100 sensor
#if RTD_WIRES == 4
  rtd.begin(MAX31865_4WIRE);
#elif RTD_WIRES == 3
  rtd.begin(MAX31865_3WIRE);
#else
  rtd.begin(MAX31865_2WIRE);
#endif
 
  // Shared state
  memset(&sh, 0, sizeof(sh));
  sh.state = ST_IDLE;
  sh.fault = F_NONE;
  sh.tempC = NAN;
  sh.cycleCount = 1;
 
  // Watchdog: 3 s, reboot if control task stops
#if ESP_ARDUINO_VERSION_MAJOR >= 3
  esp_task_wdt_config_t wdtConfig = {
    .timeout_ms = 3000,
    .idle_core_mask = 0,
    .trigger_panic = true
  };
  if (esp_task_wdt_reconfigure(&wdtConfig) != ESP_OK) {
    esp_task_wdt_init(&wdtConfig);
  }
#else
  esp_task_wdt_init(3, true);
#endif
 
  // Control task on core 0 (UI stays on core 1 in loop)
  xTaskCreatePinnedToCore(
    controlTask, "control", 4096, NULL, 5, NULL, 0
  );
 
  currentPage = PAGE_WELCOME;
 
  drawWelcomeBase();
 
  Serial.println();
  Serial.println("==============================");
  Serial.println("DYGNOVA EpiTrive 1.1.0");
  Serial.println("6 PAGE UI + PT100 CONTROL");
  Serial.println(OUTPUTS_ENABLED ? "OUTPUTS ENABLED" : "OUTPUTS LOCKED OFF (TEST MODE)");
  Serial.println(TEMP_SIMULATION ? "TEMPERATURE SIMULATED" : "TEMPERATURE FROM PT100");
  Serial.println("==============================");
}
 
// ============================================================
// LOOP
// ============================================================
 
void loop() {
 
  // Welcome animation
  if (currentPage == PAGE_WELCOME) {
    drawWelcomeAnimation();
  }
 
  // Live values
  if (millis() - lastLiveUpdate >= LIVE_INTERVAL) {
 
    lastLiveUpdate = millis();
 
    if (currentPage == PAGE_RUNNING) {
      updateRunningPage();
      checkProcessFinished();
    }
    else if (currentPage != PAGE_WELCOME &&
             currentPage != PAGE_COMPLETE) {
      drawHeaderTemp(false);
    }
  }
 
  serialLog();
 
  // Touch
  int x = 0;
  int y = 0;
 
  if (getTouch(x, y)) {
 
    if (millis() - lastTouchTime > TOUCH_DELAY) {
 
      lastTouchTime = millis();
 
      handleTouch(x, y);
 
      waitTouchRelease();
    }
  }
}
````

-----------------------------
#RTOS
-----------------------------


```
#include <SPI.h>
#include <TFT_eSPI.h>
#include <Adafruit_MAX31865.h>
#include <esp_task_wdt.h>
#include <esp_arduino_version.h>
#include <esp_system.h>
 
// ============================================================
// DYGNOVA EpiTrive - MULTI PAGE TOUCH HMI + PT100 PROCESS CONTROL
// ESP32 + 3.5" SPI TFT 480x320 + HR2046 TOUCH + MAX31865/PT100
//
// PAGE 1: WELCOME
// PAGE 2: MODE SELECTION
// PAGE 3: CYCLE CONFIGURATION
// PAGE 4: REVIEW
// PAGE 5: RUNNING (REAL TEMPERATURE)
// PAGE 6: COMPLETE
//
// SOFTWARE VERSION 1.1.0
//
// What is new compared with 1.0.0:
//  - PT100 temperature read through MAX31865 (own SPI pins)
//  - Live temperature in the header of every page
//  - Running page shows ACTUAL temp, HEATING / HOLDING / COOLING
//  - Hold timer only counts when the real temp reaches target
//  - Heater relay controlled by PID (time-proportional)
//  - Safety: sensor fault, over-temp, heat-up timeout -> heater OFF
//  - Control runs in its own task with a watchdog, so a frozen
//    touchscreen can never leave the heater ON
//
// !!! SAFETY !!!
// OUTPUTS_ENABLED is 0: the relay pins stay OFF no matter what.
// The screen, sensor and logic all work, but nothing heats.
// Set it to 1 ONLY after the hardware safety parts are fitted:
// certified vessel, mechanical relief valve, thermal cutout,
// low-water protection, hardware emergency stop, checked by a
// qualified electrician. Software is never the only protection.
// ============================================================
 
// ============================================================
// SETTINGS YOU MAY CHANGE
// ============================================================
 
#define OUTPUTS_ENABLED   0      // 0 = relays locked OFF (safe test mode)
#define TEMP_SIMULATION   0      // 1 = fake temperature, no sensor needed (UI test)
 
// PT100 / MAX31865
#define RTD_NOMINAL       100.0  // PT100 = 100 ohm at 0 C
#define RTD_REF           430.0  // reference resistor on YOUR board (Adafruit = 430)
#define RTD_WIRES         2      // 2, 3 or 4 wire probe (set jumpers on board to match)
 
// Limits
#define TEMP_TRIP_C       140.0  // software over-temperature trip
#define SAFE_OPEN_C       90.0   // "cooled down" temperature
#define HOLD_BAND_C       1.0    // hold timer starts within this of target
#define HEATUP_TIMEOUT_MS (45UL * 60UL * 1000UL)  // max time to reach target
#define SENSOR_STALE_MS   2000   // older reading = invalid
 
// Heater PID (needs tuning on the real machine)
#define PID_KP            8.0
#define PID_KI            0.05
#define PID_KD            40.0
#define HEATER_WINDOW_MS  2000   // relay on/off window
 
#if OUTPUTS_ENABLED && TEMP_SIMULATION
#error "Never enable real outputs while temperature is simulated"
#endif
 
TFT_eSPI tft = TFT_eSPI();
 
// -------------------- HARDWARE --------------------
#define TFT_CS_PIN  5
#define TOUCH_CS   22
#define TOUCH_IRQ  27
 
#define SPI_CLK   18
#define SPI_MOSI  23
#define SPI_MISO  19
 
// MAX31865 (separate software SPI, does not touch TFT/touch bus)
#define RTD_SCLK  14
#define RTD_MOSI  13   // board pin SDI
#define RTD_MISO  25   // board pin SDO  (NOT GPIO 12: it is a boot pin and stops the ESP32 booting)
#define RTD_CS    15
 
// Relays
#define RELAY_HEATER  26
#define RELAY_PUMP    32
#define RELAY_ON      HIGH   // change to LOW if your relay board is active-low
#define RELAY_OFF     (!RELAY_ON)
 
Adafruit_MAX31865 rtd(RTD_CS, RTD_MOSI, RTD_MISO, RTD_SCLK);
 
// -------------------- COLORS ---------------------
#define BG        0x0841
#define HEADER    0x10A2
#define PANEL    0x18E3
#define PANEL2   0x2124
#define WHITE    0xFFFF
#define GREY    0xBDF7
#define BLUE     0x249F
#define CYAN     0x07FF
#define GREEN    0x07E0
#define RED      0xF800
#define ORANGE  0xFD20
#define BLACK    0x0000
#define DARKBLUE 0x0320
 
// ============================================================
// TOUCH CALIBRATION - YOUR PREVIOUS VALUES
// ============================================================
 
#define RAW_LEFT    3610
#define RAW_RIGHT   390
 
#define RAW_TOP    3450
#define RAW_BOTTOM  390
 
// ============================================================
// PAGE SYSTEM
// ============================================================
 
enum Page {
  PAGE_WELCOME,
  PAGE_MODE,
  PAGE_CYCLE,
  PAGE_REVIEW,
  PAGE_RUNNING,
  PAGE_COMPLETE
};
 
Page currentPage = PAGE_WELCOME;
 
// ============================================================
// USER SETTINGS
// ============================================================
 
enum Mode {
  MODE_DEFAULT,
  MODE_CUSTOM
};
 
Mode selectedMode = MODE_DEFAULT;
 
const int MAX_CYCLES = 5;
 
int selectedCycles = 1;
int currentSetupCycle = 0;
int currentRunningCycle = 0;
 
int cycleTemp[MAX_CYCLES] = {
  121, 121, 121, 121, 121
};
 
int cycleTime[MAX_CYCLES] = {
  20, 20, 20, 20, 20
};
 
int completedCycles = 0;
int remainingSeconds = 0;
 
// ============================================================
// PROCESS STATES  (owned by the control task)
// ============================================================
 
enum ProcState {
  ST_IDLE,
  ST_HEATING,
  ST_HOLDING,
  ST_COOLING,
  ST_COMPLETE,
  ST_FAULT
};
 
enum FaultCode {
  F_NONE,
  F_TEMP_SENSOR,
  F_OVER_TEMP,
  F_HEATUP_TIMEOUT
};
 
// Everything shared between the UI (core 1) and control (core 0)
struct Shared {
  ProcState state;
  FaultCode fault;
  int       cycleIdx;
  int       cycleCount;
  float     targetC;
  float     tempC;
  bool      tempValid;
  uint8_t   rtdFault;
  long      holdRemainingSec;
  float     heaterDuty;
  bool      heaterOn;
  // program copied at START
  int       progTemp[MAX_CYCLES];
  int       progTime[MAX_CYCLES];
  // requests from UI
  bool      reqStart;
  bool      reqStop;
  bool      reqAck;
};
 
Shared sh;
portMUX_TYPE shMux = portMUX_INITIALIZER_UNLOCKED;
 
bool uiStopped = false;   // user pressed STOP (go to review after cooling)
unsigned long startPressedMs = 0;   // ignore old state just after START
 
String statusText = "IDLE";
 
// ============================================================
// TIMING
// ============================================================
 
unsigned long lastTouchTime = 0;
unsigned long lastAnimationTime = 0;
unsigned long lastLiveUpdate = 0;
 
const unsigned long TOUCH_DELAY = 250;
const unsigned long ANIMATION_INTERVAL = 35;
const unsigned long LIVE_INTERVAL = 500;
 
// ============================================================
// ANIMATION
// ============================================================
 
int logoAngle = 0;
int logoPulse = 0;
bool pulseDirection = true;
 
// ============================================================
// RELAY OUTPUTS
// ============================================================
 
bool heaterCmd = false;   // what control logic wants (even if outputs locked)
 
void setHeater(bool on) {
  heaterCmd = on;
  digitalWrite(RELAY_HEATER, (on && OUTPUTS_ENABLED) ? RELAY_ON : RELAY_OFF);
}
 
void setPump(bool on) {
  // Pump logic needs a water-level sensor first. Kept OFF for now.
  digitalWrite(RELAY_PUMP, (on && OUTPUTS_ENABLED) ? RELAY_ON : RELAY_OFF);
}
 
void allOutputsOff() {
  setHeater(false);
  setPump(false);
}
 
// ============================================================
// TEMPERATURE (PT100 / MAX31865)
// ============================================================
 
float    lastTempC = NAN;
bool     lastTempOk = false;
uint8_t  lastRtdFault = 0;
uint32_t lastTempMs = 0;
 
#if TEMP_SIMULATION
float simTemp = 25.0;
#endif
 
void readTemperature(float dtSec) {
 
#if TEMP_SIMULATION
  // Simple thermal model: heater warms, losses cool toward 25 C
  simTemp += (heaterCmd ? 1.5 : 0.0) * dtSec;
  simTemp -= (simTemp - 25.0) * 0.004 * dtSec;
  lastTempC = simTemp;
  lastTempOk = true;
  lastRtdFault = 0;
  lastTempMs = millis();
#else
  float t = rtd.temperature(RTD_NOMINAL, RTD_REF);
  uint8_t f = rtd.readFault();
 
  if (f) {
    rtd.clearFault();
  }
 
  lastRtdFault = f;
 
  bool plausible = !isnan(t) && t > -20.0 && t < 200.0;
 
  if (!f && plausible) {
    lastTempC = t;
    lastTempOk = true;
    lastTempMs = millis();
  }
  else {
    lastTempOk = false;
  }
#endif
 
  // Never treat an old reading as valid
  if (millis() - lastTempMs > SENSOR_STALE_MS) {
    lastTempOk = false;
  }
}
 
// ============================================================
// PID
// ============================================================
 
float pidInteg = 0;
float pidLastMeas = 0;
bool  pidFirst = true;
 
void pidReset() {
  pidInteg = 0;
  pidFirst = true;
}
 
float pidStep(float setpoint, float measured, float dt) {
 
  float err = setpoint - measured;
  float deriv = pidFirst ? 0 : (measured - pidLastMeas) / dt;
 
  pidFirst = false;
  pidLastMeas = measured;
 
  float out = PID_KP * err + pidInteg - PID_KD * deriv;
 
  // anti-windup: only integrate when not saturated in that direction
  if ((out < 100 || err < 0) && (out > 0 || err > 0)) {
    pidInteg += PID_KI * err * dt;
  }
 
  pidInteg = constrain(pidInteg, 0, 100);
 
  return constrain(out, 0, 100);
}
 
// ============================================================
// CONTROL TASK (core 0, every 100 ms)
// ============================================================
 
uint32_t stateSinceMs = 0;
uint32_t holdStartMs = 0;
uint32_t windowStartMs = 0;
 
void enterState(ProcState s) {
  sh.state = s;
  stateSinceMs = millis();
}
 
void tripFault(FaultCode f) {
  allOutputsOff();
  sh.fault = f;
  sh.heaterDuty = 0;
  enterState(ST_FAULT);
  // (no Serial here: we are inside a critical section; serialLog shows it)
}
 
void controlTick(float dt) {
 
  readTemperature(dt);
 
  uint32_t now = millis();
 
  portENTER_CRITICAL(&shMux);
 
  sh.tempC = lastTempC;
  sh.tempValid = lastTempOk;
  sh.rtdFault = lastRtdFault;
 
  bool doStart = sh.reqStart;
  bool doStop = sh.reqStop;
  bool doAck = sh.reqAck;
 
  sh.reqStart = false;
  sh.reqStop = false;
  sh.reqAck = false;
 
  // ---------- SAFETY CHECKS (always) ----------
  if (sh.state != ST_FAULT) {
 
    bool processActive =
      sh.state == ST_HEATING ||
      sh.state == ST_HOLDING ||
      sh.state == ST_COOLING;
 
    if (!lastTempOk && processActive) {
      tripFault(F_TEMP_SENSOR);
    }
    else if (lastTempOk && lastTempC >= TEMP_TRIP_C) {
      tripFault(F_OVER_TEMP);
    }
  }
 
  // ---------- USER STOP ----------
  if (doStop &&
      (sh.state == ST_HEATING || sh.state == ST_HOLDING)) {
    allOutputsOff();
    sh.heaterDuty = 0;
    enterState(ST_COOLING);
  }
 
  // ---------- STATE MACHINE ----------
  switch (sh.state) {
 
    case ST_IDLE:
    case ST_COMPLETE:
 
      allOutputsOff();
 
      if (doAck && sh.state == ST_COMPLETE) {
        enterState(ST_IDLE);
      }
 
      if (doStart && lastTempOk) {
        sh.cycleIdx = 0;
        sh.fault = F_NONE;
        sh.targetC = sh.progTemp[0];
        sh.holdRemainingSec = (long)sh.progTime[0] * 60;
        pidReset();
        enterState(ST_HEATING);
      }
      break;
 
    case ST_HEATING:
 
      sh.holdRemainingSec = (long)sh.progTime[sh.cycleIdx] * 60;
 
      if (now - stateSinceMs > HEATUP_TIMEOUT_MS) {
        tripFault(F_HEATUP_TIMEOUT);
        break;
      }
 
      if (lastTempC >= sh.targetC - HOLD_BAND_C) {
        holdStartMs = now;
        enterState(ST_HOLDING);
      }
      break;
 
    case ST_HOLDING: {
 
      uint32_t holdMs = (uint32_t)sh.progTime[sh.cycleIdx] * 60000UL;
      uint32_t elapsed = now - holdStartMs;
 
      sh.holdRemainingSec =
        (elapsed >= holdMs) ? 0 : (holdMs - elapsed + 999) / 1000;
 
      if (elapsed >= holdMs) {
 
        if (sh.cycleIdx + 1 < sh.cycleCount) {
          sh.cycleIdx++;
          sh.targetC = sh.progTemp[sh.cycleIdx];
          enterState(ST_HEATING);
        }
        else {
          allOutputsOff();
          sh.heaterDuty = 0;
          enterState(ST_COOLING);
        }
      }
      break;
    }
 
    case ST_COOLING:
 
      allOutputsOff();
      sh.heaterDuty = 0;
      sh.holdRemainingSec = 0;
 
      if (lastTempOk && lastTempC <= SAFE_OPEN_C) {
        enterState(ST_COMPLETE);
      }
      break;
 
    case ST_FAULT:
 
      allOutputsOff();
 
      // Clear only when sensor is OK and machine is cool
      if (doAck && lastTempOk && lastTempC <= SAFE_OPEN_C) {
        sh.fault = F_NONE;
        enterState(ST_IDLE);
      }
      break;
  }
 
  // ---------- HEATER: PID -> relay window ----------
  if (sh.state == ST_HEATING || sh.state == ST_HOLDING) {
 
    sh.heaterDuty = pidStep(sh.targetC, lastTempC, dt);
 
    if (now - windowStartMs >= HEATER_WINDOW_MS) {
      windowStartMs = now;
    }
 
    setHeater((now - windowStartMs) <
              (uint32_t)(sh.heaterDuty / 100.0 * HEATER_WINDOW_MS));
  }
 
  sh.heaterOn = heaterCmd;
 
  portEXIT_CRITICAL(&shMux);
}
 
void controlTask(void *param) {
 
  esp_task_wdt_add(NULL);   // reboot (outputs OFF) if this task hangs
 
  TickType_t lastWake = xTaskGetTickCount();
  uint32_t lastMs = millis();
 
  for (;;) {
 
    uint32_t nowMs = millis();
    float dt = (nowMs - lastMs) / 1000.0;
    if (dt <= 0) dt = 0.1;
    lastMs = nowMs;
 
    controlTick(dt);
 
    esp_task_wdt_reset();
    vTaskDelayUntil(&lastWake, pdMS_TO_TICKS(100));
  }
}
 
Shared getStatus() {
  portENTER_CRITICAL(&shMux);
  Shared s = sh;
  portEXIT_CRITICAL(&shMux);
  return s;
}
 
bool requestStart() {
 
  bool ok = false;
 
  portENTER_CRITICAL(&shMux);
 
  if ((sh.state == ST_IDLE || sh.state == ST_COMPLETE) && sh.tempValid) {
 
    sh.cycleCount = selectedCycles;
 
    for (int i = 0; i < MAX_CYCLES; i++) {
      sh.progTemp[i] = cycleTemp[i];
      sh.progTime[i] = cycleTime[i];
    }
 
    sh.reqStart = true;
    ok = true;
  }
 
  portEXIT_CRITICAL(&shMux);
 
  return ok;
}
 
void requestStop() {
  portENTER_CRITICAL(&shMux);
  sh.reqStop = true;
  portEXIT_CRITICAL(&shMux);
}
 
void requestAck() {
  portENTER_CRITICAL(&shMux);
  sh.reqAck = true;
  portEXIT_CRITICAL(&shMux);
}
 
const char* faultText(FaultCode f) {
  switch (f) {
    case F_TEMP_SENSOR:    return "TEMP SENSOR FAULT";
    case F_OVER_TEMP:      return "OVER TEMPERATURE";
    case F_HEATUP_TIMEOUT: return "HEAT-UP TIMEOUT";
    default:               return "FAULT";
  }
}
 
String tempString(const Shared &s) {
  if (!s.tempValid) return "--.- C";
  return String(s.tempC, 1) + " C";
}
 
// ============================================================
// TOUCH FUNCTIONS
// ============================================================
 
uint16_t readTouchRaw(uint8_t command) {
 
  digitalWrite(TFT_CS_PIN, HIGH);
 
  SPI.beginTransaction(
    SPISettings(500000, MSBFIRST, SPI_MODE0)
  );
 
  digitalWrite(TOUCH_CS, LOW);
 
  SPI.transfer(command);
  delayMicroseconds(10);
 
  uint16_t value = SPI.transfer16(0x0000);
 
  digitalWrite(TOUCH_CS, HIGH);
 
  SPI.endTransaction();
 
  return (value >> 3) & 0x0FFF;
}
 
uint16_t readTouchAverage(uint8_t command) {
 
  long total = 0;
 
  for (int i = 0; i < 5; i++) {
    total += readTouchRaw(command);
  }
 
  return total / 5;
}
 
bool getTouch(int &screenX, int &screenY) {
 
  if (digitalRead(TOUCH_IRQ) == HIGH) {
    return false;
  }
 
  uint16_t rawX = readTouchAverage(0xD0);
  uint16_t rawY = readTouchAverage(0x90);
 
  screenX = map(rawY, RAW_LEFT, RAW_RIGHT, 30, 450);
  screenY = map(rawX, RAW_TOP, RAW_BOTTOM, 30, 290);
 
  screenX = constrain(screenX, 0, 479);
  screenY = constrain(screenY, 0, 319);
 
  return true;
}
 
void waitTouchRelease() {
 
  while (digitalRead(TOUCH_IRQ) == LOW) {
    delay(10);
  }
 
  delay(50);
}
 
// ============================================================
// GRAPHIC HELPERS
// ============================================================
 
void centerText(
  String text,
  int x,
  int y,
  int size,
  uint16_t color
) {
 
  tft.setTextDatum(MC_DATUM);
  tft.setTextColor(color, BG);
  tft.setTextSize(size);
  tft.drawString(text, x, y);
}
 
void drawButton(
  int x,
  int y,
  int w,
  int h,
  String label,
  uint16_t color,
  int textSize = 2
) {
 
  tft.fillRoundRect(
    x, y, w, h, 8, color
  );
 
  tft.drawRoundRect(
    x, y, w, h, 8, WHITE
  );
 
  tft.setTextDatum(MC_DATUM);
  tft.setTextColor(WHITE, color);
  tft.setTextSize(textSize);
 
  tft.drawString(
    label,
    x + w / 2,
    y + h / 2
  );
}
 
void drawPanel(
  int x,
  int y,
  int w,
  int h,
  String title
) {
 
  tft.fillRoundRect(
    x, y, w, h, 8, PANEL
  );
 
  tft.drawRoundRect(
    x, y, w, h, 8, BLUE
  );
 
  tft.setTextDatum(TL_DATUM);
  tft.setTextColor(CYAN, PANEL);
  tft.setTextSize(2);
 
  tft.drawString(
    title,
    x + 10,
    y + 8
  );
}
 
// Live temperature in the middle of the header
String lastHeaderTemp = "";
 
void drawHeaderTemp(bool force) {
 
  Shared s = getStatus();
  String t = tempString(s);
 
  if (!force && t == lastHeaderTemp) return;
  lastHeaderTemp = t;
 
  tft.fillRect(165, 8, 150, 28, HEADER);
 
  tft.setTextDatum(MC_DATUM);
  tft.setTextColor(s.tempValid ? GREEN : RED, HEADER);
  tft.setTextSize(2);
  tft.drawString(s.tempValid ? t : "NO SENSOR", 240, 22);
}
 
void drawHeader(String title) {
 
  tft.fillRect(0, 0, 480, 45, HEADER);
 
  tft.setTextDatum(TL_DATUM);
  tft.setTextColor(CYAN, HEADER);
  tft.setTextSize(2);
 
  tft.drawString("EpiTrive", 12, 12);
 
  tft.setTextDatum(TR_DATUM);
  tft.setTextColor(WHITE, HEADER);
  tft.drawString(title, 468, 12);
 
  drawHeaderTemp(true);
}
 
void drawFooter(String text) {
 
  tft.fillRect(0, 309, 480, 11, BG);
 
  tft.setTextDatum(MC_DATUM);
  tft.setTextColor(GREY, BG);
  tft.setTextSize(1);
 
  tft.drawString(text, 240, 315);
}
 
// Clears the value area inside a panel and draws a new value
void drawPanelValue(
  int x, int y, int w, int h,
  String value, uint16_t color, int size
) {
 
  tft.fillRect(x + 4, y + 27, w - 8, h - 31, PANEL);
 
  tft.setTextDatum(MC_DATUM);
  tft.setTextColor(color, PANEL);
  tft.setTextSize(size);
  tft.drawString(value, x + w / 2, y + 27 + (h - 31) / 2);
}
 
// ============================================================
// PAGE 1 - WELCOME
// ============================================================
 
// ============================================================
// DYGNOVA LOGO - 1-bit bitmap made from the official logo
// 84 x 96 pixels, drawn in LOGO_COLOR
// ============================================================
 
#define LOGO_W      84
#define LOGO_H      96
#define LOGO_X      198     // top-left corner on screen
#define LOGO_Y      23
#define LOGO_CX     240     // centre of the logo ring on screen
#define LOGO_CY     76
#define ORBIT_R     67      // animated dot runs just outside the logo
#define LOGO_COLOR  0x05BB  // bright teal, readable on the dark background
 
const uint8_t dygnovaLogo[] PROGMEM = {
  0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x1F, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,
  0x00, 0x00, 0x00, 0x7F, 0xC0, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0xFF, 0xE0,
  0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x01, 0xFF, 0xF0, 0x00, 0x00, 0x00, 0x00, 0x00,
  0x00, 0x00, 0x00, 0x01, 0xFF, 0xF0, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x03, 0xFF,
  0xF0, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x03, 0xFF, 0xF8, 0x00, 0x00, 0x00, 0x00,
  0x00, 0x00, 0x00, 0x00, 0x03, 0xFF, 0xF8, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x03,
  0xFF, 0xF0, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x01, 0xFF, 0xF0, 0x00, 0x00, 0x00,
  0x00, 0x00, 0x00, 0x00, 0x00, 0x01, 0xFF, 0xF0, 0x00, 0x00, 0x00, 0x00, 0x00, 0x03, 0xFC, 0x00,
  0x00, 0xFF, 0xE0, 0x00, 0x00, 0x00, 0x00, 0x00, 0xFF, 0xFF, 0xF0, 0x00, 0x7F, 0xC0, 0x00, 0x00,
  0x00, 0x00, 0x07, 0xF0, 0x00, 0xFE, 0x00, 0x3F, 0x80, 0x00, 0x00, 0x00, 0x00, 0x3E, 0x00, 0x00,
  0x07, 0xC0, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0xF0, 0x00, 0x00, 0x00, 0xF0, 0x00, 0x00, 0x00,
  0x00, 0x00, 0x03, 0xC0, 0x00, 0x00, 0x00, 0x3C, 0x00, 0x00, 0x00, 0x00, 0x00, 0x0F, 0x00, 0x00,
  0x00, 0x00, 0x07, 0x00, 0x00, 0x00, 0x00, 0x00, 0x1C, 0x00, 0x00, 0x00, 0x00, 0x03, 0x00, 0x00,
  0x00, 0x00, 0x00, 0x70, 0x00, 0x00, 0x00, 0x00, 0x00, 0x1E, 0x00, 0x00, 0x00, 0x00, 0xE0, 0x00,
  0x00, 0x00, 0x00, 0x00, 0x7F, 0x80, 0x00, 0x00, 0x01, 0x80, 0x00, 0x00, 0x00, 0x00, 0x00, 0xFF,
  0xC0, 0x00, 0x00, 0x07, 0x00, 0x00, 0x00, 0x00, 0x00, 0x01, 0xFF, 0xE0, 0x00, 0x00, 0x0E, 0x00,
  0x00, 0x00, 0x00, 0x00, 0x01, 0xFF, 0xF0, 0x00, 0x00, 0x1C, 0x00, 0x00, 0x00, 0x00, 0x00, 0x03,
  0xFF, 0xF0, 0x00, 0x00, 0x18, 0x00, 0x00, 0x00, 0x00, 0x00, 0x03, 0xFF, 0xF8, 0x00, 0x00, 0x30,
  0x00, 0x00, 0x00, 0x00, 0x00, 0x03, 0xFF, 0xF8, 0x00, 0x00, 0x60, 0x00, 0x00, 0x00, 0x00, 0x00,
  0x03, 0xFF, 0xF8, 0x00, 0x00, 0xC0, 0x00, 0x00, 0x00, 0x00, 0x00, 0x03, 0xFF, 0xF8, 0x00, 0x01,
  0xC0, 0x00, 0x00, 0x00, 0x00, 0x00, 0x03, 0xFF, 0xF8, 0x00, 0x01, 0x80, 0x00, 0x00, 0x00, 0x00,
  0x00, 0x03, 0xFF, 0xF8, 0x00, 0x03, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x03, 0xFF, 0xF8, 0x00,
  0x03, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x03, 0xFF, 0xF8, 0x00, 0x06, 0x00, 0x00, 0x00, 0x00,
  0x00, 0x00, 0x03, 0xFF, 0xF8, 0x00, 0x0C, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x03, 0xFF, 0xF9,
  0x00, 0x0C, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x03, 0xFF, 0xF9, 0x00, 0x18, 0x00, 0x00, 0x00,
  0x00, 0x00, 0x00, 0x03, 0xFF, 0xF9, 0x80, 0x18, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x03, 0xFF,
  0xF9, 0x80, 0x18, 0x00, 0x3F, 0xFF, 0xFF, 0xFF, 0xF0, 0x03, 0xFF, 0xF8, 0x80, 0x30, 0x01, 0xFF,
  0xFF, 0xFF, 0xFF, 0xFC, 0x03, 0xFF, 0xF8, 0xC0, 0x30, 0x07, 0xFF, 0xFF, 0xFF, 0xFF, 0xFE, 0x03,
  0xFF, 0xF8, 0xC0, 0x20, 0x1F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0x03, 0xFF, 0xF8, 0x40, 0x60, 0x3F,
  0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0x83, 0xFF, 0xF8, 0x60, 0x60, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF,
  0x83, 0xFF, 0xF8, 0x60, 0x60, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0x83, 0xFF, 0xF8, 0x60, 0x40,
  0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0x83, 0xFF, 0xF8, 0x20, 0xC1, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF,
  0xFF, 0x83, 0xFF, 0xF8, 0x30, 0xC3, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0x83, 0xFF, 0xF8, 0x30,
  0xC3, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0x83, 0xFF, 0xF8, 0x30, 0xC3, 0xFF, 0xFF, 0xFF, 0xFF,
  0xFF, 0xFF, 0x03, 0xFF, 0xF8, 0x30, 0xC7, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFE, 0x03, 0xFF, 0xF8,
  0x30, 0xC7, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFC, 0x03, 0xFF, 0xF8, 0x30, 0xC7, 0xFF, 0xFF, 0xFF,
  0xFF, 0xFF, 0xF0, 0x03, 0xFF, 0xF8, 0x30, 0xC7, 0xFF, 0xF0, 0x00, 0x00, 0x00, 0x00, 0x03, 0xFF,
  0xF8, 0x30, 0xC7, 0xFF, 0xE0, 0x00, 0x00, 0x00, 0x00, 0x03, 0xFF, 0xF8, 0x30, 0xC7, 0xFF, 0xE0,
  0x00, 0x00, 0x00, 0x00, 0x03, 0xFF, 0xF8, 0x30, 0xC7, 0xFF, 0xE0, 0x00, 0x00, 0x00, 0x00, 0x03,
  0xFF, 0xF8, 0x30, 0xC7, 0xFF, 0xE0, 0x00, 0x00, 0x00, 0x00, 0x03, 0xFF, 0xF8, 0x30, 0xC7, 0xFF,
  0xE0, 0x00, 0x00, 0x00, 0x00, 0x03, 0xFF, 0xF8, 0x30, 0xC7, 0xFF, 0xE0, 0x00, 0x00, 0x00, 0x00,
  0x03, 0xFF, 0xF8, 0x30, 0xC7, 0xFF, 0xE0, 0x00, 0x00, 0x00, 0x00, 0x03, 0xFF, 0xF8, 0x30, 0x47,
  0xFF, 0xE0, 0x00, 0x00, 0x00, 0x00, 0x03, 0xFF, 0xF8, 0x20, 0x47, 0xFF, 0xE0, 0x00, 0x00, 0x00,
  0x00, 0x03, 0xFF, 0xF8, 0x20, 0x67, 0xFF, 0xE0, 0x00, 0x00, 0x00, 0x00, 0x03, 0xFF, 0xF8, 0x60,
  0x67, 0xFF, 0xE0, 0x00, 0x00, 0x00, 0x00, 0x03, 0xFF, 0xF8, 0x60, 0x67, 0xFF, 0xE0, 0x00, 0x00,
  0x00, 0x00, 0x03, 0xFF, 0xF8, 0x60, 0x07, 0xFF, 0xE0, 0x00, 0x00, 0x00, 0x00, 0x03, 0xFF, 0xF8,
  0xC0, 0x07, 0xFF, 0xE0, 0x00, 0x00, 0x00, 0x00, 0x03, 0xFF, 0xF8, 0xC0, 0x07, 0xFF, 0xE0, 0x00,
  0x00, 0x00, 0x00, 0x03, 0xFF, 0xF8, 0xC0, 0x07, 0xFF, 0xE0, 0x00, 0x00, 0x00, 0x00, 0x03, 0xFF,
  0xF9, 0x80, 0x07, 0xFF, 0xE0, 0x00, 0x00, 0x00, 0x00, 0x03, 0xFF, 0xF9, 0x80, 0x07, 0xFF, 0xE0,
  0x00, 0x00, 0x00, 0x00, 0x03, 0xFF, 0xF9, 0x00, 0x07, 0xFF, 0xE0, 0x00, 0x00, 0x00, 0x00, 0x03,
  0xFF, 0xF9, 0x00, 0x07, 0xFF, 0xE0, 0x00, 0x00, 0x00, 0x00, 0x03, 0xFF, 0xF8, 0x00, 0x07, 0xFF,
  0xE0, 0x00, 0x00, 0x00, 0x00, 0x03, 0xFF, 0xF8, 0x00, 0x07, 0xFF, 0xE0, 0x00, 0x00, 0x00, 0x00,
  0x03, 0xFF, 0xF8, 0x00, 0x07, 0xFF, 0xF0, 0x00, 0x00, 0x00, 0x00, 0x07, 0xFF, 0xF0, 0x00, 0x07,
  0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xF0, 0x00, 0x07, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF,
  0xFF, 0xFF, 0xFF, 0xF0, 0x00, 0x07, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xF0, 0x00,
  0x03, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xE0, 0x00, 0x03, 0xFF, 0xFF, 0xFF, 0xFF,
  0xFF, 0xFF, 0xFF, 0xFF, 0xE0, 0x00, 0x01, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xE0,
  0x00, 0x01, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xC0, 0x00, 0x00, 0xFF, 0xFF, 0xFF,
  0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0x80, 0x00, 0x00, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF,
  0x00, 0x00, 0x00, 0x3F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFE, 0x00, 0x00, 0x00, 0x1F, 0xFF,
  0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFC, 0x00, 0x00, 0x00, 0x0F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF,
  0xF8, 0x00, 0x00, 0x00, 0x03, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xE0, 0x00, 0x00, 0x00, 0x00,
  0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0x80, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,
  0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,
  0x00, 0x00, 0x07, 0xC0, 0x00, 0x3E, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x01, 0xFF, 0xFF,
  0xF8, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x1F, 0xFF, 0x80, 0x00, 0x00, 0x00, 0x00,
};
 
int lastDotX = -1;   // animated dot position
int lastDotY = -1;
 
void drawLogo() {
  tft.drawBitmap(LOGO_X, LOGO_Y, dygnovaLogo, LOGO_W, LOGO_H, LOGO_COLOR);
}
 
void drawWelcomeBase() {
 
  tft.fillScreen(BG);
 
  tft.fillRect(0, 0, 480, 5, CYAN);
  tft.fillRect(0, 315, 480, 5, CYAN);
 
  // Logo
  drawLogo();
  lastDotX = -1;   // nothing to erase on a fresh screen
 
  // Company name under the logo
  tft.setTextDatum(MC_DATUM);
  tft.setTextColor(LOGO_COLOR, BG);
  tft.setTextSize(2);
  tft.drawString("DYGNOVA", 240, 156);
 
  // Product name
  tft.setTextColor(WHITE, BG);
  tft.setTextSize(4);
  tft.drawString("EpiTrive", 240, 182);
 
  tft.setTextColor(CYAN, BG);
  tft.setTextSize(2);
  tft.drawString(
    "ANTIGEN RETRIEVAL SYSTEM",
    240, 212
  );
 
  tft.setTextColor(GREY, BG);
  tft.setTextSize(1);
  tft.drawString(
    "SOFTWARE VERSION 1.1.0",
    240, 230
  );
 
  drawButton(
    140, 242, 200, 44,
    "START", BLUE, 3
  );
 
  // Footer sits below the button (no overlap)
  tft.setTextDatum(MC_DATUM);
  tft.setTextColor(GREY, BG);
  tft.setTextSize(1);
  tft.drawString(
    "DYGNOVA TECHNOLOGIES",
    240, 302
  );
}
 
// Light animation: one small dot circles outside the logo.
// Only the old dot is erased, so the logo itself is never redrawn.
 
void drawWelcomeAnimation() {
 
  if (millis() - lastAnimationTime < ANIMATION_INTERVAL) {
    return;
  }
 
  lastAnimationTime = millis();
 
  logoAngle += 4;
 
  if (logoAngle >= 360) {
    logoAngle = 0;
  }
 
  if (lastDotX >= 0) {
    tft.fillCircle(lastDotX, lastDotY, 3, BG);
  }
 
  float angleRad = logoAngle * 0.0174533;
 
  lastDotX = LOGO_CX + cos(angleRad) * ORBIT_R;
  lastDotY = LOGO_CY + sin(angleRad) * ORBIT_R;
 
  tft.fillCircle(lastDotX, lastDotY, 3, CYAN);
}
 
void openWelcomePage() {
 
  currentPage = PAGE_WELCOME;
 
  logoAngle = 0;
  lastDotX = -1;
 
  drawWelcomeBase();
}
 
// ============================================================
// PAGE 2 - MODE SELECTION
// ============================================================
 
void updateModeCards();    // defined below
void updateCycleCount();   // defined below
 
void drawModePage() {
 
  tft.fillScreen(BG);
  drawHeader("MODE SELECT");
 
  // Default mode card
  uint16_t defaultColor =
    (selectedMode == MODE_DEFAULT) ? GREEN : BLUE;
 
  tft.fillRoundRect(
    25, 65, 205, 90, 10, PANEL
  );
 
  tft.drawRoundRect(
    25, 65, 205, 90, 10, defaultColor
  );
 
  tft.setTextDatum(MC_DATUM);
  tft.setTextColor(WHITE, PANEL);
  tft.setTextSize(2);
  tft.drawString("DEFAULT MODE", 127, 94);
 
  tft.setTextColor(GREY, PANEL);
  tft.setTextSize(1);
  tft.drawString("Preset parameters", 127, 123);
 
  // Custom mode card
  uint16_t customColor =
    (selectedMode == MODE_CUSTOM) ? GREEN : BLUE;
 
  tft.fillRoundRect(
    250, 65, 205, 90, 10, PANEL
  );
 
  tft.drawRoundRect(
    250, 65, 205, 90, 10, customColor
  );
 
  tft.setTextColor(WHITE, PANEL);
  tft.setTextSize(2);
  tft.drawString("CUSTOM MODE", 352, 94);
 
  tft.setTextColor(GREY, PANEL);
  tft.setTextSize(1);
  tft.drawString("Manual parameters", 352, 123);
 
  // Cycle selection
  drawPanel(25, 170, 430, 90, "NUMBER OF CYCLES");
 
  drawButton(55, 205, 70, 42, "-", BLUE, 3);
  drawButton(355, 205, 70, 42, "+", BLUE, 3);
 
  tft.setTextDatum(MC_DATUM);
  tft.setTextColor(WHITE, PANEL);
  tft.setTextSize(4);
  updateCycleCount();
  updateModeCards();
 
  // Navigation
  drawButton(15, 278, 130, 32, "BACK", PANEL2);
  drawButton(335, 278, 130, 32, "NEXT", GREEN);
 
  drawFooter("SELECT MODE AND CYCLES");
}
 
// ---- Partial updates for the Mode page (no full-screen redraw) ----
 
void updateModeCards() {
 
  uint16_t defaultColor =
    (selectedMode == MODE_DEFAULT) ? GREEN : BLUE;
  uint16_t customColor =
    (selectedMode == MODE_CUSTOM) ? GREEN : BLUE;
 
  // Only the card borders change (2 px thick so the selection is clear)
  tft.drawRoundRect(25, 65, 205, 90, 10, defaultColor);
  tft.drawRoundRect(26, 66, 203, 88, 9, defaultColor);
 
  tft.drawRoundRect(250, 65, 205, 90, 10, customColor);
  tft.drawRoundRect(251, 66, 203, 88, 9, customColor);
}
 
void updateCycleCount() {
 
  tft.fillRect(130, 207, 220, 38, PANEL);
 
  tft.setTextDatum(MC_DATUM);
  tft.setTextColor(WHITE, PANEL);
  tft.setTextSize(4);
  tft.drawString(String(selectedCycles), 240, 225);
}
 
// ============================================================
// PAGE 3 - CYCLE CONFIGURATION
// ============================================================
 
void drawCyclePage() {
 
  tft.fillScreen(BG);
 
  drawHeader("CYCLE SETUP");
 
  // Cycle heading
  tft.fillRoundRect(
    115, 53, 250, 35, 8, PANEL2
  );
 
  tft.setTextDatum(MC_DATUM);
  tft.setTextColor(CYAN, PANEL2);
  tft.setTextSize(2);
 
  tft.drawString(
    "CYCLE " + String(currentSetupCycle + 1),
    240, 70
  );
 
  // Temperature
  drawPanel(20, 100, 440, 82, "TEMPERATURE");
 
  tft.setTextDatum(MC_DATUM);
  tft.setTextColor(WHITE, PANEL);
  tft.setTextSize(4);
 
  tft.drawString(
    String(cycleTemp[currentSetupCycle]) + " C",
    240, 140
  );
 
  drawButton(35, 145, 90, 30, "-", BLUE);
  drawButton(355, 145, 90, 30, "+", BLUE);
 
  // Time
  drawPanel(20, 190, 440, 82, "HOLD TIME (MIN)");
 
  tft.setTextDatum(MC_DATUM);
  tft.setTextColor(WHITE, PANEL);
  tft.setTextSize(4);
 
  tft.drawString(
    String(cycleTime[currentSetupCycle]) + " min",
    240, 230
  );
 
  drawButton(35, 235, 90, 30, "-", BLUE);
  drawButton(355, 235, 90, 30, "+", BLUE);
 
  // Navigation
  drawButton(10, 282, 110, 32, "BACK", PANEL2);
 
  drawButton(
    130, 282, 100, 32,
    "PREV", BLUE
  );
 
  drawButton(
    240, 282, 100, 32,
    "NEXT", BLUE
  );
 
  drawButton(
    350, 282, 120, 32,
    "REVIEW", GREEN
  );
 
  drawFooter(
    "CYCLE " + String(currentSetupCycle + 1) +
    " OF " + String(selectedCycles)
  );
}
 
// ---- Partial updates for the Cycle page (no full-screen redraw) ----
 
void updateCycleHeading() {
 
  tft.fillRoundRect(115, 53, 250, 35, 8, PANEL2);
 
  tft.setTextDatum(MC_DATUM);
  tft.setTextColor(CYAN, PANEL2);
  tft.setTextSize(2);
  tft.drawString("CYCLE " + String(currentSetupCycle + 1), 240, 70);
 
  drawFooter(
    "CYCLE " + String(currentSetupCycle + 1) +
    " OF " + String(selectedCycles)
  );
}
 
void updateCycleTemp() {
 
  // value box sits between the - and + buttons
  tft.fillRect(130, 122, 220, 38, PANEL);
 
  tft.setTextDatum(MC_DATUM);
  tft.setTextColor(WHITE, PANEL);
  tft.setTextSize(4);
  tft.drawString(String(cycleTemp[currentSetupCycle]) + " C", 240, 140);
}
 
void updateCycleTime() {
 
  tft.fillRect(130, 212, 220, 38, PANEL);
 
  tft.setTextDatum(MC_DATUM);
  tft.setTextColor(WHITE, PANEL);
  tft.setTextSize(4);
  tft.drawString(String(cycleTime[currentSetupCycle]) + " min", 240, 230);
}
 
void updateCycleAll() {
  updateCycleHeading();
  updateCycleTemp();
  updateCycleTime();
}
 
// ============================================================
// PAGE 4 - REVIEW
// ============================================================
 
void drawReviewPage() {
 
  tft.fillScreen(BG);
 
  drawHeader("REVIEW");
 
  // Column titles
  tft.fillRoundRect(
    15, 52, 450, 28, 5, BLUE
  );
 
  tft.setTextDatum(MC_DATUM);
  tft.setTextColor(WHITE, BLUE);
  tft.setTextSize(2);
 
  tft.drawString("CYCLE", 70, 66);
  tft.drawString("TEMP", 230, 66);
  tft.drawString("TIME", 380, 66);
 
  // Cycle rows
  for (int i = 0; i < selectedCycles; i++) {
 
    int rowY = 85 + i * 37;
 
    uint16_t rowColor = PANEL;
 
    tft.fillRoundRect(
      15, rowY, 450, 32, 5, rowColor
    );
 
    tft.drawRoundRect(
      15, rowY, 450, 32, 5, BLUE
    );
 
    tft.setTextDatum(MC_DATUM);
    tft.setTextColor(WHITE, rowColor);
    tft.setTextSize(2);
 
    tft.drawString(
      String(i + 1),
      70, rowY + 16
    );
 
    tft.drawString(
      String(cycleTemp[i]) + " C",
      230, rowY + 16
    );
 
    tft.drawString(
      String(cycleTime[i]) + " min",
      380, rowY + 16
    );
  }
 
  // Navigation
  drawButton(15, 278, 130, 34, "BACK", PANEL2);
  drawButton(175, 278, 130, 34, "EDIT", BLUE);
  drawButton(335, 278, 130, 34, "START", GREEN);
 
  drawFooter("TO EDIT: TOUCH A CYCLE ROW");
}
 
// ============================================================
// PAGE 5 - RUNNING (live values)
// ============================================================
 
// Last drawn values, so we only redraw what changed (no flicker)
String rsStatus, rsCycle, rsActual, rsSet, rsTime, rsInfo, rsButton;
 
void updateRunningPage();   // defined below
 
void drawRunningPage() {
 
  tft.fillScreen(BG);
 
  drawHeader("PROCESS");
 
  // Panels (values are filled by updateRunningPage)
  drawPanel(20, 95, 210, 65, "CYCLE");
  drawPanel(250, 95, 210, 65, "ACTUAL TEMP");
  drawPanel(20, 170, 210, 75, "SET TEMP");
  drawPanel(250, 170, 210, 75, "TIME REMAINING");
 
  drawFooter(OUTPUTS_ENABLED ?
             "HEATER OUTPUT ACTIVE" :
             (TEMP_SIMULATION ? "SIMULATED TEMP - OUTPUTS LOCKED" :
                                "TEST MODE - HEATER OUTPUT LOCKED OFF"));
 
  // Force full refresh of all live values
  rsStatus = rsCycle = rsActual = rsSet = rsTime = rsInfo = rsButton = "";
 
  updateRunningPage();
}
 
void updateRunningPage() {
 
  Shared s = getStatus();
 
  // ---- status banner ----
  String status;
  uint16_t bannerColor;
  uint16_t bannerText = BLACK;
 
  switch (s.state) {
    case ST_HEATING:
      status = uiStopped ? "STOPPING" : "HEATING";
      bannerColor = ORANGE;
      break;
    case ST_HOLDING:
      status = "HOLDING";
      bannerColor = GREEN;
      break;
    case ST_COOLING:
      status = uiStopped ? "STOPPED - COOLING" : "COOLING";
      bannerColor = CYAN;
      break;
    case ST_FAULT:
      status = faultText(s.fault);
      bannerColor = RED;
      bannerText = WHITE;
      break;
    default:
      status = "STARTING";
      bannerColor = ORANGE;
      break;
  }
 
  statusText = status;
 
  if (status != rsStatus) {
    rsStatus = status;
    tft.fillRoundRect(95, 52, 290, 32, 8, bannerColor);
    tft.setTextDatum(MC_DATUM);
    tft.setTextColor(bannerText, bannerColor);
    tft.setTextSize(2);
    tft.drawString(status, 240, 68);
  }
 
  // ---- cycle ----
  currentRunningCycle = s.cycleIdx;
 
  String cyc = String(s.cycleIdx + 1) + " / " + String(selectedCycles);
 
  if (cyc != rsCycle) {
    rsCycle = cyc;
    drawPanelValue(20, 95, 210, 65, cyc, WHITE, 3);
  }
 
  // ---- actual temperature ----
  String act = s.tempValid ? String(s.tempC, 1) + " C" : "NO SENSOR";
 
  if (act != rsActual) {
    rsActual = act;
    drawPanelValue(250, 95, 210, 65, act,
                   s.tempValid ? GREEN : RED,
                   s.tempValid ? 3 : 2);
  }
 
  // ---- set temperature ----
  String set = String(cycleTemp[s.cycleIdx]) + " C";
 
  if (set != rsSet) {
    rsSet = set;
    drawPanelValue(20, 170, 210, 75, set, CYAN, 3);
  }
 
  // ---- hold time ----
  remainingSeconds = s.holdRemainingSec;
 
  char timeString[10];
  sprintf(timeString, "%02d:%02d",
          remainingSeconds / 60, remainingSeconds % 60);
 
  String tm = String(timeString);
  if (s.state == ST_HEATING) tm += " W";   // W = waiting to reach temp
 
  if (tm != rsTime) {
    rsTime = tm;
    drawPanelValue(250, 170, 210, 75, tm,
                   s.state == ST_HOLDING ? WHITE : GREY, 3);
  }
 
  // ---- heater / pressure info line ----
  String info = "Heater: ";
  info += s.heaterOn ? "ON " : "OFF ";
  info += String((int)s.heaterDuty) + "%   Pressure: -- bar";
 
  if (info != rsInfo) {
    rsInfo = info;
    tft.fillRect(20, 250, 440, 22, BG);
    tft.setTextDatum(MC_DATUM);
    tft.setTextColor(GREY, BG);
    tft.setTextSize(2);
    tft.drawString(info, 240, 261);
  }
 
  // ---- button: STOP normally, RESET in fault ----
  String btn = (s.state == ST_FAULT) ? "RESET" : "STOP";
 
  if (btn != rsButton) {
    rsButton = btn;
    tft.fillRect(135, 276, 210, 34, BG);
    drawButton(140, 276, 200, 32, btn,
               s.state == ST_FAULT ? ORANGE : RED, 2);
  }
}
 
// ============================================================
// PAGE 6 - COMPLETE
// ============================================================
 
void drawCompletePage() {
 
  tft.fillScreen(BG);
 
  tft.fillRect(0, 0, 480, 6, GREEN);
 
  // Success symbol
  tft.drawCircle(240, 95, 45, GREEN);
  tft.drawCircle(240, 95, 35, CYAN);
 
  tft.setTextDatum(MC_DATUM);
  tft.setTextColor(GREEN, BG);
  tft.setTextSize(5);
 
  tft.drawString("OK", 240, 95);
 
  // Title
  tft.setTextColor(WHITE, BG);
  tft.setTextSize(3);
 
  tft.drawString("PROCESS COMPLETE", 240, 165);
 
  // Result
  tft.setTextColor(CYAN, BG);
  tft.setTextSize(2);
 
  tft.drawString(
    String(completedCycles) + " CYCLES COMPLETED",
    240, 205
  );
 
  // Warning + current temperature
  Shared s = getStatus();
 
  tft.setTextColor(ORANGE, BG);
  tft.setTextSize(1);
 
  tft.drawString(
    "WAIT FOR SAFE COOLING BEFORE OPENING  -  NOW " + tempString(s),
    240, 235
  );
 
  // Home
  drawButton(
    140, 270, 200, 45,
    "HOME", BLUE, 2
  );
 
  tft.setTextColor(GREY, BG);
  tft.setTextSize(1);
 
  tft.drawString(
    "DYGNOVA TECHNOLOGIES",
    240, 310
  );
}
 
// ============================================================
// PAGE DRAW ROUTER
// ============================================================
 
void drawCurrentPage() {
 
  switch (currentPage) {
 
    case PAGE_WELCOME:
      drawWelcomeBase();
      break;
 
    case PAGE_MODE:
      drawModePage();
      break;
 
    case PAGE_CYCLE:
      drawCyclePage();
      break;
 
    case PAGE_REVIEW:
      drawReviewPage();
      break;
 
    case PAGE_RUNNING:
      drawRunningPage();
      break;
 
    case PAGE_COMPLETE:
      drawCompletePage();
      break;
  }
}
 
// ============================================================
// MODE SELECTION
// ============================================================
 
void selectDefaultMode() {
 
  selectedMode = MODE_DEFAULT;
 
  for (int i = 0; i < MAX_CYCLES; i++) {
    cycleTemp[i] = 121;
    cycleTime[i] = 20;
  }
 
  updateModeCards();
}
 
void selectCustomMode() {
 
  selectedMode = MODE_CUSTOM;
 
  updateModeCards();
}
 
// ============================================================
// PROCESS START / STOP
// ============================================================
 
void startProcess() {
 
  if (!requestStart()) {
    drawFooter("CANNOT START: CHECK TEMPERATURE SENSOR");
    Serial.println("Start rejected (sensor not valid or machine busy)");
    return;
  }
 
  completedCycles = 0;
  currentRunningCycle = 0;
  remainingSeconds = cycleTime[0] * 60;
  uiStopped = false;
  startPressedMs = millis();
 
  statusText = "RUNNING";
 
  currentPage = PAGE_RUNNING;
 
  drawRunningPage();
}
 
void stopProcess() {
 
  uiStopped = true;
  requestStop();
 
  statusText = "STOPPED";
  // Stay on the running page until cooled, then go to review
}
 
// Called from loop() while on the running page
void checkProcessFinished() {
 
  // Control task needs a moment to pick up the START request
  if (millis() - startPressedMs < 1000) return;
 
  Shared s = getStatus();
 
  if (s.state == ST_COMPLETE) {
 
    if (uiStopped) {
      requestAck();
      uiStopped = false;
      currentPage = PAGE_REVIEW;
      drawReviewPage();
    }
    else {
      completedCycles = selectedCycles;
      statusText = "COMPLETE";
      currentPage = PAGE_COMPLETE;
      drawCompletePage();
    }
    return;
  }
 
  // Fault was reset -> back to review
  if (s.state == ST_IDLE) {
    uiStopped = false;
    currentPage = PAGE_REVIEW;
    drawReviewPage();
  }
}
 
// ============================================================
// RESET PROCESS SETTINGS
// ============================================================
 
void resetSettings() {
 
  requestAck();
 
  selectedMode = MODE_DEFAULT;
 
  selectedCycles = 1;
  currentSetupCycle = 0;
  currentRunningCycle = 0;
  completedCycles = 0;
  remainingSeconds = 0;
 
  uiStopped = false;
 
  for (int i = 0; i < MAX_CYCLES; i++) {
    cycleTemp[i] = 121;
    cycleTime[i] = 20;
  }
 
  statusText = "IDLE";
 
  currentPage = PAGE_WELCOME;
 
  drawWelcomeBase();
}
 
// ============================================================
// TOUCH - PAGE 1
// ============================================================
 
void handleWelcomeTouch(int x, int y) {
 
  if (x >= 140 && x <= 340 &&
      y >= 237 && y <= 292) {
 
    currentPage = PAGE_MODE;
 
    drawModePage();
  }
}
 
// ============================================================
// TOUCH - PAGE 2
// ============================================================
 
void handleModeTouch(int x, int y) {
 
  // Default mode
  if (x >= 25 && x <= 230 &&
      y >= 65 && y <= 155) {
 
    selectDefaultMode();
    return;
  }
 
  // Custom mode
  if (x >= 250 && x <= 455 &&
      y >= 65 && y <= 155) {
 
    selectCustomMode();
    return;
  }
 
  // Cycle decrease
  if (x >= 55 && x <= 125 &&
      y >= 205 && y <= 247) {
 
    if (selectedCycles > 1) {
      selectedCycles--;
    }
 
    updateCycleCount();
    return;
  }
 
  // Cycle increase
  if (x >= 355 && x <= 430 &&
      y >= 205 && y <= 247) {
 
    if (selectedCycles < MAX_CYCLES) {
      selectedCycles++;
    }
 
    updateCycleCount();
    return;
  }
 
  // Back
  if (x >= 15 && x <= 145 &&
      y >= 278 && y <= 312) {
 
    currentPage = PAGE_WELCOME;
    drawWelcomeBase();
    return;
  }
 
  // Next
  if (x >= 335 && x <= 465 &&
      y >= 278 && y <= 312) {
 
    currentSetupCycle = 0;
 
    // Default mode presets
    if (selectedMode == MODE_DEFAULT) {
 
      for (int i = 0; i < selectedCycles; i++) {
        cycleTemp[i] = 121;
        cycleTime[i] = 20;
      }
    }
 
    currentPage = PAGE_CYCLE;
    drawCyclePage();
    return;
  }
}
 
// ============================================================
// TOUCH - PAGE 3
// ============================================================
 
void handleCycleTouch(int x, int y) {
 
  // Temperature decrease
  if (x >= 35 && x <= 125 &&
      y >= 145 && y <= 175) {
 
    if (cycleTemp[currentSetupCycle] > 1) {
      cycleTemp[currentSetupCycle]--;
    }
 
    updateCycleTemp();
    return;
  }
 
  // Temperature increase
  if (x >= 355 && x <= 445 &&
      y >= 145 && y <= 175) {
 
    if (cycleTemp[currentSetupCycle] < 130) {
      cycleTemp[currentSetupCycle]++;
    }
 
    updateCycleTemp();
    return;
  }
 
  // Time decrease
  if (x >= 35 && x <= 125 &&
      y >= 235 && y <= 265) {
 
    if (cycleTime[currentSetupCycle] > 1) {
      cycleTime[currentSetupCycle]--;
    }
 
    updateCycleTime();
    return;
  }
 
  // Time increase
  if (x >= 355 && x <= 445 &&
      y >= 235 && y <= 265) {
 
    if (cycleTime[currentSetupCycle] < 99) {
      cycleTime[currentSetupCycle]++;
    }
 
    updateCycleTime();
    return;
  }
 
  // Back to mode selection
  if (x >= 10 && x <= 120 &&
      y >= 282 && y <= 314) {
 
    currentPage = PAGE_MODE;
    drawModePage();
    return;
  }
 
  // Previous cycle
  if (x >= 130 && x <= 230 &&
      y >= 282 && y <= 314) {
 
    if (currentSetupCycle > 0) {
      currentSetupCycle--;
    }
 
    updateCycleAll();
    return;
  }
 
  // Next cycle
  if (x >= 240 && x <= 340 &&
      y >= 282 && y <= 314) {
 
    if (currentSetupCycle < selectedCycles - 1) {
      currentSetupCycle++;
    }
    else {
      // Last cycle -> Review
      currentPage = PAGE_REVIEW;
      drawReviewPage();
      return;
    }
 
    updateCycleAll();
    return;
  }
 
  // Review
  if (x >= 350 && x <= 470 &&
      y >= 282 && y <= 314) {
 
    currentPage = PAGE_REVIEW;
    drawReviewPage();
    return;
  }
}
 
// ============================================================
// TOUCH - PAGE 4
// ============================================================
 
void handleReviewTouch(int x, int y) {
 
  // Select cycle row to edit
  for (int i = 0; i < selectedCycles; i++) {
 
    int rowY = 85 + i * 37;
 
    if (x >= 15 && x <= 465 &&
        y >= rowY && y <= rowY + 32) {
 
      currentSetupCycle = i;
 
      currentPage = PAGE_CYCLE;
      drawCyclePage();
 
      return;
    }
  }
 
  // Back
  if (x >= 15 && x <= 145 &&
      y >= 278 && y <= 312) {
 
    currentPage = PAGE_CYCLE;
    drawCyclePage();
    return;
  }
 
  // Edit
  if (x >= 175 && x <= 305 &&
      y >= 278 && y <= 312) {
 
    currentSetupCycle = 0;
 
    currentPage = PAGE_CYCLE;
    drawCyclePage();
    return;
  }
 
  // Start
  if (x >= 335 && x <= 465 &&
      y >= 278 && y <= 312) {
 
    startProcess();
    return;
  }
}
 
// ============================================================
// TOUCH - PAGE 5
// ============================================================
 
void handleRunningTouch(int x, int y) {
 
  // STOP / RESET button
  if (x >= 140 && x <= 340 &&
      y >= 276 && y <= 316) {
 
    Shared s = getStatus();
 
    if (s.state == ST_FAULT) {
      requestAck();   // clears only when cool and sensor OK
      if (!(s.tempValid && s.tempC <= SAFE_OPEN_C)) {
        drawFooter("RESET ALLOWED WHEN SENSOR OK AND BELOW " +
                   String((int)SAFE_OPEN_C) + " C");
      }
    }
    else {
      stopProcess();
    }
  }
}
 
// ============================================================
// TOUCH - PAGE 6
// ============================================================
 
void handleCompleteTouch(int x, int y) {
 
  // HOME
  if (x >= 140 && x <= 340 &&
      y >= 270 && y <= 315) {
 
    resetSettings();
  }
}
 
// ============================================================
// MASTER TOUCH ROUTER
// ============================================================
 
void handleTouch(int x, int y) {
 
  Serial.print("Touch: ");
  Serial.print(x);
  Serial.print(", ");
  Serial.println(y);
 
  switch (currentPage) {
 
    case PAGE_WELCOME:
      handleWelcomeTouch(x, y);
      break;
 
    case PAGE_MODE:
      handleModeTouch(x, y);
      break;
 
    case PAGE_CYCLE:
      handleCycleTouch(x, y);
      break;
 
    case PAGE_REVIEW:
      handleReviewTouch(x, y);
      break;
 
    case PAGE_RUNNING:
      handleRunningTouch(x, y);
      break;
 
    case PAGE_COMPLETE:
      handleCompleteTouch(x, y);
      break;
  }
}
 
// ============================================================
// SERIAL LOG (once per second)
// ============================================================
 
unsigned long lastSerialLog = 0;
 
void serialLog() {
 
  if (millis() - lastSerialLog < 1000) return;
  lastSerialLog = millis();
 
  Shared s = getStatus();
 
  const char* names[] = {
    "IDLE", "HEATING", "HOLDING", "COOLING", "COMPLETE", "FAULT"
  };
 
  Serial.print("State=");
  Serial.print(names[s.state]);
  Serial.print("  T=");
  if (s.tempValid) Serial.print(s.tempC, 2);
  else Serial.print("INVALID");
  Serial.print("  Target=");
  Serial.print(s.targetC, 0);
  Serial.print("  Hold=");
  Serial.print(s.holdRemainingSec);
  Serial.print("s  Heater=");
  Serial.print(s.heaterOn ? "ON" : "OFF");
  Serial.print(" (");
  Serial.print((int)s.heaterDuty);
  Serial.print("%)");
 
  if (s.rtdFault) {
    Serial.print("  RTD FAULT 0x");
    Serial.print(s.rtdFault, HEX);
    if (s.rtdFault & MAX31865_FAULT_HIGHTHRESH) Serial.print(" [open probe?]");
    if (s.rtdFault & MAX31865_FAULT_LOWTHRESH)  Serial.print(" [short?]");
  }
 
  Serial.println(OUTPUTS_ENABLED ? "" : "  [OUTPUTS LOCKED]");
}
 
// ============================================================
// SETUP
// ============================================================
 
void setup() {
 
  // FIRST: relays OFF before anything else
  digitalWrite(RELAY_HEATER, RELAY_OFF);
  digitalWrite(RELAY_PUMP, RELAY_OFF);
  pinMode(RELAY_HEATER, OUTPUT);
  pinMode(RELAY_PUMP, OUTPUT);
  allOutputsOff();
 
  // All SPI chip-selects HIGH (inactive) before any SPI starts,
  // so no device fights on the bus while the TFT initialises
  pinMode(TFT_CS_PIN, OUTPUT);
  digitalWrite(TFT_CS_PIN, HIGH);
  pinMode(TOUCH_CS, OUTPUT);
  digitalWrite(TOUCH_CS, HIGH);
  pinMode(RTD_CS, OUTPUT);
  digitalWrite(RTD_CS, HIGH);
 
  Serial.begin(115200);
  delay(200);   // let the supply settle before the display powers up
 
  // Why did the ESP32 restart? (helps find boot problems)
  esp_reset_reason_t why = esp_reset_reason();
  Serial.println();
  Serial.print("Reset reason: ");
  switch (why) {
    case ESP_RST_POWERON:  Serial.println("power on (normal)"); break;
    case ESP_RST_SW:       Serial.println("software restart"); break;
    case ESP_RST_PANIC:    Serial.println("CRASH (code panic)"); break;
    case ESP_RST_TASK_WDT:
    case ESP_RST_INT_WDT:
    case ESP_RST_WDT:      Serial.println("WATCHDOG (code stuck)"); break;
    case ESP_RST_BROWNOUT: Serial.println("BROWNOUT - power supply too weak / voltage dip"); break;
    case ESP_RST_EXT:      Serial.println("EN/reset button"); break;
    default:               Serial.println((int)why); break;
  }
 
  pinMode(TFT_CS_PIN, OUTPUT);
  pinMode(TOUCH_CS, OUTPUT);
  pinMode(TOUCH_IRQ, INPUT_PULLUP);
 
  digitalWrite(TFT_CS_PIN, HIGH);
  digitalWrite(TOUCH_CS, HIGH);
 
  SPI.begin(
    SPI_CLK,
    SPI_MISO,
    SPI_MOSI,
    TFT_CS_PIN
  );
 
  tft.init();
  tft.setRotation(1);
 
  tft.fillScreen(BG);
 
  // PT100 sensor
#if RTD_WIRES == 4
  rtd.begin(MAX31865_4WIRE);
#elif RTD_WIRES == 3
  rtd.begin(MAX31865_3WIRE);
#else
  rtd.begin(MAX31865_2WIRE);
#endif
 
  // Shared state
  memset(&sh, 0, sizeof(sh));
  sh.state = ST_IDLE;
  sh.fault = F_NONE;
  sh.tempC = NAN;
  sh.cycleCount = 1;
 
  // Watchdog: 3 s, reboot if control task stops
#if ESP_ARDUINO_VERSION_MAJOR >= 3
  esp_task_wdt_config_t wdtConfig = {
    .timeout_ms = 3000,
    .idle_core_mask = 0,
    .trigger_panic = true
  };
  if (esp_task_wdt_reconfigure(&wdtConfig) != ESP_OK) {
    esp_task_wdt_init(&wdtConfig);
  }
#else
  esp_task_wdt_init(3, true);
#endif
 
  // Control task on core 0 (UI stays on core 1 in loop)
  xTaskCreatePinnedToCore(
    controlTask, "control", 4096, NULL, 5, NULL, 0
  );
 
  currentPage = PAGE_WELCOME;
 
  drawWelcomeBase();
 
  Serial.println();
  Serial.println("==============================");
  Serial.println("DYGNOVA EpiTrive 1.1.0");
  Serial.println("6 PAGE UI + PT100 CONTROL");
  Serial.println(OUTPUTS_ENABLED ? "OUTPUTS ENABLED" : "OUTPUTS LOCKED OFF (TEST MODE)");
  Serial.println(TEMP_SIMULATION ? "TEMPERATURE SIMULATED" : "TEMPERATURE FROM PT100");
  Serial.println("==============================");
}
 
// ============================================================
// LOOP
// ============================================================
 
void loop() {
 
  // Welcome animation
  if (currentPage == PAGE_WELCOME) {
    drawWelcomeAnimation();
  }
 
  // Live values
  if (millis() - lastLiveUpdate >= LIVE_INTERVAL) {
 
    lastLiveUpdate = millis();
 
    if (currentPage == PAGE_RUNNING) {
      updateRunningPage();
      checkProcessFinished();
    }
    else if (currentPage != PAGE_WELCOME &&
             currentPage != PAGE_COMPLETE) {
      drawHeaderTemp(false);
    }
  }
 
  serialLog();
 
  // Touch
  int x = 0;
  int y = 0;
 
  if (getTouch(x, y)) {
 
    if (millis() - lastTouchTime > TOUCH_DELAY) {
 
      lastTouchTime = millis();
 
      handleTouch(x, y);
 
      waitTouchRelease();
    }
  }
}

```

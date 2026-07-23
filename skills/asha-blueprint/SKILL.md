---
name: asha-blueprint
description: Standard architecture guidelines, technical specifications, full LCDUI guidelines, build system instructions, Don'ts, and Out of Scope boundaries for an AI agent to build Java ME (CLDC 1.1, MIDP 2.0) touchscreen applications targeting Nokia Asha 501 (240x320 touch) and Asha platform devices.
---

# Skill: Asha Blueprint

This skill serves as the official technical blueprint and instruction set for an AI Agent to architect, structure, and implement Java ME (Micro Edition) touchscreen applications targeting the **Nokia Asha 501** (240x320 portrait touch screen) and the Nokia Asha Software Platform using native full LCDUI.

---

## Official Documentation & Reference Links

AI Agents should consult standard Java ME and Asha platform references:
- JSR-118 Mobile Information Device Profile (MIDP) 2.0: https://jcp.org/en/jsr/detail?id=118
- JSR-139 Connected Limited Device Configuration (CLDC) 1.1: https://jcp.org/en/jsr/detail?id=139
- ProGuard User Manual & Preverification: https://www.guardsquare.com/proguard
- MicroEmulator Reference: https://github.com/microemu/microemu

---

## 1. Core Principles and Architecture Rules

When building or refactoring any Java ME application for the Nokia Asha 501, the AI Agent must strictly adhere to 4 core principles:

### A. Full LCDUI UI Baseline (`javax.microedition.lcdui.*`)
- All user interface elements must be constructed using Java ME's native **LCDUI** framework (`Displayable`, `Canvas`, `Form`, `List`, `TextBox`, `Alert`).
- Custom UI views, graphics, and interactive touch controls must inherit from `javax.microedition.lcdui.Canvas` or `CustomItem`.

### B. Asha 501 Viewport & Touch Event Paradigm
- **Resolution**: Target a 240 x 320 px portrait viewport.
- **Full Screen Canvas Mode**: For custom canvas interfaces, always invoke `setFullScreenMode(true)` inside the canvas constructor or initialization step to claim all 240x320 pixels.
- **Pointer Event Interactivity**: Asha 501 has a full capacitive touchscreen without hardware directional pads. Interactive controls must handle touch pointer methods:
  ```java
  protected void pointerPressed(int x, int y) { ... }
  protected void pointerDragged(int x, int y) { ... }
  protected void pointerReleased(int x, int y) { ... }
  ```
- **Hit Target Dimensions**: Touch target interactive areas must be at least **40x40 px** (preferably **48x48 px**) to ensure reliable finger tapping on a 3.0-inch display.

### C. Offline-First & RMS State Persistence (Single Source of Truth)
- The local **Record Management Store (RMS)** (`javax.microedition.rms.RecordStore`) acts as the Single Source of Truth for local user data and application state.
- Remote network operations (via `javax.microedition.io.Connector`) fetch remote data solely to update local RMS data stores or trigger dynamic UI updates.

### D. Event-Driven Unidirectional Data Flow
- UI interactions generate pointer event callbacks that update state models.
- State updates trigger asynchronous UI redraws via `canvas.repaint()` or `canvas.repaint(x, y, w, h)`.

---

## 2. Don'ts and Anti-Patterns

The AI Agent IS STRICTLY FORBIDDEN from committing the following anti-patterns when generating Nokia Asha 501 Java ME code:

1. **No Hardware Key Reliance**:
   - Never design UI logic assuming physical D-Pads, QWERTY keyboards, or hardware softkeys exist. Asha 501 is a touch-first device with a single physical swipe-back gesture.

2. **No Modern Java SE Runtime APIs**:
   - Never use post-Java 1.4/5 SE APIs such as `java.util.stream`, `java.util.function`, `java.nio.file`, `java.time`, or complex runtime reflection.

3. **No Heavy Non-LCDUI Frameworks**:
   - Never attempt to import or wrap desktop/mobile frameworks like LWUIT, Swing, AWT, JavaFX, or HTML/WebView engines.

4. **No Blocking IO on the Main UI/Paint Thread**:
   - Never execute synchronous network calls (`Connector.open`), long storage IO, or heavy calculations directly inside `paint(Graphics g)` or LCDUI event callbacks. Run them on a separate `Runnable` thread.

5. **No Static Coordinates Without Hitboxes**:
   - Never hardcode arbitrary click coordinates without computing explicit touch target bounding boxes (minimum 40x40 px).

6. **No Direct Nokia UI Imports Without Dynamic Fallback**:
   - Never import `com.nokia.mid.ui.*` directly in core classes without feature detection and reflection wrappers. Standard emulators will throw `NoClassDefFoundError` if native Asha JARs are absent.

7. **No Unpreverified Bytecode Deployment**:
   - Never attempt to package a final JAR without running ProGuard preverification (`-microedition`, `-target 1.1`). CLDC 1.1 JVMs reject unpreverified class files.

---

## 3. Out of Scope and Non-Goals

The following areas are OUT OF SCOPE for this blueprint:

1. **Modern Mobile OS APIs & Frameworks**:
   - Android SDK / APKs, iOS Cocoa Touch / Swift, Flutter, React Native, Xamarin.

2. **Heavy Desktop Java & Alternative GUI Libraries**:
   - Java SE Swing, AWT, JavaFX, LWUIT (Lightweight User Interface Toolkit).

3. **Web-Based UI Engines**:
   - HTML5, CSS3, JavaScript, DOM engines, WebViews, Electron, PWA wrappers.

4. **Unretro-fitted Java 8+ Language Features at Runtime**:
   - Java 8+ Lambdas, Streams API, default interface methods, `java.lang.invoke` Method Handles.

5. **Advanced 3D Graphics Pipelines**:
   - Full OpenGL ES 2.0/3.0 pipelines, custom GLSL shaders (only Mobile 3D Graphics API JSR-184 / M3G is supported where available).

6. **Physical Hardware Keyboard & D-Pad Assumptions**:
   - Physical QWERTY key listeners, D-Pad multi-key combo listeners.

7. **Native OS Binaries**:
   - Native C/C++ libraries (`.so`, `.dll`), Symbian SIS/SISX installer packages.

---

## 4. Build System and Toolchain

Because Java ME requires older Java versions (Java 1.1/CLDC 1.1 bytecode), the build process uses a specialized toolchain to compile modern Java code and retarget it for the Asha platform:

- **Compiler**: Java SE Development Kit (JDK 8 or later). Initial compilation is performed with release options set to `-release 8`.
- **SDK Classpath Resolution**:
  - **Local SDK Path**: `/home/aji/Windows/Nokia/Devices/Nokia_Asha_SDK_1_0/`
  - When the local SDK is present, the compiler links against native platform libraries under `lib/`:
    - CLDC 1.1: `cldc11.jar`
    - MIDP 2.0: `midp20.jar`
    - Nokia Extensions API: `nokiaapi.jar` (haptic feedback, custom editors, gestures)
  - When the local SDK is absent, the build falls back to Maven dependencies:
    - CLDC 1.1 API: `org.microemu:cldcapi11:2.0.4`
    - MIDP 2.0 API: `org.microemu:midpapi20:2.0.4`
- **Optimization, Retrofitting & Preverification**:
  - **ProGuard** (`net.sf.proguard:proguard-base`): Used for shrinking, code optimization, retargeting bytecode to Java 1.1, and performing **preverification** (the mandatory verification step for Java ME CLDC 1.1 JVMs).

---

## 5. Standard Project Structure & Manifest Metadata

For projects targeting this stack, organize the directory structure as follows:

```text
├── .tools/              # Downloaded SDK dependencies (CLDC, MIDP, ProGuard JARs)
├── config/
│   ├── MANIFEST.MF      # Application metadata and Nokia Asha specific keys
│   └── proguard.pro     # ProGuard optimization & preverification rules
├── src/                 # Java ME source code
├── test/                # Unit test files (vanilla Java)
├── build.sh             # Automation script (compiles, optimizes, and packages)
└── run-emulator.sh      # Instant runner script for MicroEmulator
```

### Essential JAD/Manifest Metadata (`config/MANIFEST.MF`)

Modern touchscreen applications on Asha 501 must include specific metadata to control system UI components:

```properties
# Lock screen orientation to portrait to prevent auto-rotation
Nokia-MIDlet-App-Orientation: portrait

# Disable default system numerical on-screen keypad to allow full touchscreen layout
Nokia-MIDlet-On-Screen-Keypad: no
```

---

## 6. ProGuard Configuration Template (`config/proguard.pro`)

Create a ProGuard configuration file to optimize and preverify the code for CLDC 1.1:

```pro
# Retrofitting to Java 1.1 and enabling preverification
-target 1.1
-microedition
-dontobfuscate
-dontoptimize
-dontnote

# Keep the main MIDlet class from being removed or renamed
-keep public class * extends javax.microedition.midlet.MIDlet
```

---

## 7. Build and Emulator Automation Scripts

### A. Build Automation Script Template (`build.sh`)

```sh
#!/usr/bin/env sh
set -eu

ROOT=$(CDPATH= cd -- "$(dirname -- "$0")" && pwd)
TOOLS="$ROOT/.tools"
BUILD="$ROOT/build"
DIST="$ROOT/dist"
MAVEN="https://repo.maven.apache.org/maven2"

# Configurable project metadata
APP_NAME="Asha Calculator"
JAR_NAME="Calculator"
VENDOR="Asha Calculator Project"
VERSION="1.0.0"
MAIN_MIDLET="com.asha.calculator.CalculatorMIDlet"
TEST_CLASS="com.asha.calculator.CalculatorEngineTest"

download() {
    url=$1
    destination=$2
    if [ ! -f "$destination" ]; then
        echo "Downloading $(basename "$destination")"
        curl --fail --location --silent --show-error "$url" --output "$destination"
    fi
}

mkdir -p "$TOOLS" "$BUILD/classes" "$BUILD/test-classes" "$DIST"

download "$MAVEN/net/sf/proguard/proguard-base/6.2.2/proguard-base-6.2.2.jar" \
    "$TOOLS/proguard-base-6.2.2.jar"

# Check for local Nokia Asha SDK and copy libraries, otherwise download from Maven
SDK_LIB="/home/aji/Windows/Nokia/Devices/Nokia_Asha_SDK_1_0/lib"
if [ -d "$SDK_LIB" ]; then
    echo "Found local Nokia Asha SDK 1.0 libraries."
    cp "$SDK_LIB/cldc11.jar" "$TOOLS/cldcapi11-2.0.4.jar"
    cp "$SDK_LIB/midp20.jar" "$TOOLS/midpapi20-2.0.4.jar"
    cp "$SDK_LIB/nokiaapi.jar" "$TOOLS/nokiaapi.jar"
    HAS_NOKIA=true
else
    echo "Nokia Asha SDK 1.0 libraries not found. Downloading fallback from Maven..."
    download "$MAVEN/org/microemu/cldcapi11/2.0.4/cldcapi11-2.0.4.jar" "$TOOLS/cldcapi11-2.0.4.jar"
    download "$MAVEN/org/microemu/midpapi20/2.0.4/midpapi20-2.0.4.jar" "$TOOLS/midpapi20-2.0.4.jar"
    HAS_NOKIA=false
fi

rm -rf "$BUILD/classes" "$BUILD/test-classes"
mkdir -p "$BUILD/classes" "$BUILD/test-classes"

# Compile with optional Nokia UI APIs depending on local SDK presence
if [ "$HAS_NOKIA" = "true" ]; then
    find "$ROOT/src" -name '*.java' -print > "$BUILD/sources.list"
    javac --release 8 -Xlint:-options \
        -classpath "$TOOLS/cldcapi11-2.0.4.jar:$TOOLS/midpapi20-2.0.4.jar:$TOOLS/nokiaapi.jar" \
        -d "$BUILD/classes" @"$BUILD/sources.list"
else
    # Exclude class containing direct imports of missing com.nokia.mid.ui.* packages
    find "$ROOT/src" -name '*.java' ! -name 'NokiaHapticHelper.java' -print > "$BUILD/sources.list"
    javac --release 8 -Xlint:-options \
        -classpath "$TOOLS/cldcapi11-2.0.4.jar:$TOOLS/midpapi20-2.0.4.jar" \
        -d "$BUILD/classes" @"$BUILD/sources.list"
fi

# Compile & run unit tests
find "$ROOT/test" -name '*.java' -print > "$BUILD/tests.list"
javac --release 8 -Xlint:-options -classpath "$BUILD/classes" \
    -d "$BUILD/test-classes" @"$BUILD/tests.list"
java -classpath "$BUILD/classes:$BUILD/test-classes" \
    "$TEST_CLASS"

# Package & Preverify using ProGuard with correct libraryjars
cd "$ROOT"
if [ "$HAS_NOKIA" = "true" ]; then
    java -jar "$TOOLS/proguard-base-6.2.2.jar" @config/proguard.pro \
        -injars "$BUILD/classes" \
        -outjars "$BUILD/${JAR_NAME}-preverified.jar" \
        -libraryjars "$TOOLS/cldcapi11-2.0.4.jar" \
        -libraryjars "$TOOLS/midpapi20-2.0.4.jar" \
        -libraryjars "$TOOLS/nokiaapi.jar"
else
    java -jar "$TOOLS/proguard-base-6.2.2.jar" @config/proguard.pro \
        -injars "$BUILD/classes" \
        -outjars "$BUILD/${JAR_NAME}-preverified.jar" \
        -libraryjars "$TOOLS/cldcapi11-2.0.4.jar" \
        -libraryjars "$TOOLS/midpapi20-2.0.4.jar"
fi

# Package JAR and apply manifest
cp "$BUILD/${JAR_NAME}-preverified.jar" "$DIST/${JAR_NAME}.jar"
jar ufm "$DIST/${JAR_NAME}.jar" "$ROOT/config/MANIFEST.MF"

# Package JAD and append size
JAR_SIZE=$(wc -c < "$DIST/${JAR_NAME}.jar" | tr -d ' ')
{
    printf '%s\r\n' "MIDlet-1: ${JAR_NAME},,${MAIN_MIDLET}"
    printf '%s\r\n' "MIDlet-Name: ${APP_NAME}"
    printf '%s\r\n' "MIDlet-Version: ${VERSION}"
    printf '%s\r\n' "MIDlet-Vendor: ${VENDOR}"
    printf '%s\r\n' 'MicroEdition-Configuration: CLDC-1.1'
    printf '%s\r\n' 'MicroEdition-Profile: MIDP-2.0'
    printf '%s\r\n' 'Nokia-MIDlet-App-Orientation: portrait'
    printf '%s\r\n' 'Nokia-MIDlet-On-Screen-Keypad: no'
    printf '%s\r\n' "MIDlet-Jar-URL: ${JAR_NAME}.jar"
    printf 'MIDlet-Jar-Size: %s\r\n' "$JAR_SIZE"
} > "$DIST/${JAR_NAME}.jad"

echo "Build complete: $DIST/${JAR_NAME}.jar ($JAR_SIZE bytes)"
```

### B. Emulator Automation Script Template (`run-emulator.sh`)

```sh
#!/usr/bin/env sh
set -eu

ROOT=$(CDPATH= cd -- "$(dirname -- "$0")" && pwd)
TOOLS="$ROOT/.tools"
EMULATOR="$ROOT/.tools/microemulator-2.0.4.jar"

# Configuration variables (must match build.sh)
JAR_NAME="Calculator"

if [ ! -f "$ROOT/dist/${JAR_NAME}.jar" ]; then
    "$ROOT/build.sh"
fi

# Download MicroEmulator if missing
if [ ! -f "$EMULATOR" ]; then
    echo "Downloading MicroEmulator..."
    curl --fail --location --silent --show-error \
        "https://repo.maven.apache.org/maven2/org/microemu/microemulator/2.0.4/microemulator-2.0.4.jar" \
        --output "$EMULATOR"
fi

# Run application using MicroEmulator
java -jar "$EMULATOR" --resizableDevice 240 320 "$ROOT/dist/${JAR_NAME}.jar"
```

---

## 8. Nokia Asha Specific UI Components

The native `nokiaapi.jar` includes several custom, touch-friendly UI components:

* **`CategoryBar` (`com.nokia.mid.ui.CategoryBar`)**: A horizontal navigation bar docked to top/bottom for multi-tab view controllers.
* **`IconCommand` (`com.nokia.mid.ui.IconCommand`)**: Subclass of standard J2ME `Command` that displays touchable graphic icons instead of textual buttons.
* **`TextEditor` (`com.nokia.mid.ui.TextEditor`)**: Custom canvas text input editor providing inline editing directly onto LCDUI `Canvas` nodes.
* **`VirtualKeyboard` (`com.nokia.mid.ui.VirtualKeyboard`)**: Enables programmatic visibility toggling of the Software Input Panel (SIP) virtual keyboard.
* **`PopupList` (`com.nokia.mid.ui.PopupList`)**: A touchable modal dialog dropdown list selection overlay.
* **`DirectGraphics` / `DirectUtils` (`com.nokia.mid.ui.DirectGraphics` / `DirectUtils`)**: Enhances rendering context for alpha transparency, 2D rotation/scaling, polygon drawing, and custom fonts.
* **`FrameAnimator` (`com.nokia.mid.ui.frameanimator.FrameAnimator`)**: Implements smooth scrolling transitions and inertial physics-based layouts on canvas containers.
* **`Gestures API` (`com.nokia.mid.ui.gestures.*`)**: Exposes gesture interactive zones for multi-touch gestures (tap, drag, flick, pinch, long press).

---

## 9. Official SDK Design Patterns & Code Snippets

### A. Dynamic API Fallback (Feature Detection)
* **Goal**: Enable platform features (haptics, category bars, virtual keyboards) without throwing `NoClassDefFoundError` on standard J2ME emulators.
* **Pattern**:
  
  Base fallback class `HapticHelper.java`:
  ```java
  package com.asha.calculator;

  public class HapticHelper {
      public void trigger() {
          // Fallback: No haptic feedback on standard J2ME emulators
      }
  }
  ```

  Platform-specific subclass `NokiaHapticHelper.java`:
  ```java
  package com.asha.calculator;

  import com.nokia.mid.ui.TactileFeedback;

  public class NokiaHapticHelper extends HapticHelper {
      private final TactileFeedback feedback;

      public NokiaHapticHelper() {
          feedback = new TactileFeedback();
      }

      public void trigger() {
          try {
              if (feedback.isTouchFeedbackSupported()) {
                  feedback.directFeedback(TactileFeedback.FEEDBACK_GENERIC);
              }
          } catch (Exception e) {
              // Graceful degradation
          }
      }
  }
  ```

  Instantiate dynamically via reflection:
  ```java
  HapticHelper helper;
  try {
      Class.forName("com.nokia.mid.ui.TactileFeedback");
      helper = (HapticHelper) Class.forName("com.asha.calculator.NokiaHapticHelper").newInstance();
  } catch (Throwable t) {
      helper = new HapticHelper();
  }
  ```

### B. Orientation Listener & Event Propagator
```java
public class CustomCanvas extends Canvas implements OrientationListener {
    public CustomCanvas() {
        Orientation.addOrientationListener(this);
    }

    public void displayOrientationChanged(int newDisplayOrientation) {
        Orientation.setAppOrientation(newDisplayOrientation);
        repaint();
    }
}
```

### C. Touch Layout Manager
```java
protected void sizeChanged(int width, int height) {
    // Dynamic touch layout calculation based on 240x320 screen bounds
    int buttonWidth = width / 4;
    int buttonHeight = height / 6;
    recalculateHitboxes(buttonWidth, buttonHeight);
}
```

### D. AppState & Multi-tasking State Restoration
```java
protected void pauseApp() {
    saveStateToRMS();
}

protected void destroyApp(boolean unconditional) {
    saveStateToRMS();
}
```

---

## 10. AI Agent Verification Checklist

When creating or modifying Java ME code targeting the Nokia Asha 501, the AI Agent must verify:

- The skill frontmatter name is `asha-blueprint`.
- All UI components inherit from standard LCDUI (`javax.microedition.lcdui.*`).
- `setFullScreenMode(true)` is invoked for custom 240x320 Canvas UIs.
- Interactive touch elements process `pointerPressed`, `pointerDragged`, and `pointerReleased` events.
- Interactive hit target areas maintain a minimum size of **40x40 px**.
- `MANIFEST.MF` includes `Nokia-MIDlet-On-Screen-Keypad: no` and `Nokia-MIDlet-App-Orientation: portrait`.
- Nokia UI extension calls (`com.nokia.mid.ui.*`) are safely wrapped with reflection and fallback helpers.
- ProGuard configuration (`config/proguard.pro`) includes `-target 1.1` and `-microedition` for CLDC 1.1 preverification.
- No violations of Section 2 (Don'ts and Anti-Patterns) or Section 3 (Out of Scope).

# NativeCanvas

An interactive mobile UI component sandbox built with Flutter Web for real-time component styling, live WCAG contrast ratio auditing, and instant production code export for both **Flutter (Dart)** and **Jetpack Compose** without repetitive recompilation.

![Status](https://shields.io)
![Framework](https://shields.io)
![Export](https://shields.io)

🔗 **Live Demo:** https://saad-creator123.github.io/Native-Canvas/

---

## ✨ Features

### 1. Interactive Mobile Device Sandbox
- **Live Mobile Viewport:** Realistic mobile device frame previewing interactive UI components in real time.
- **Component Switcher Bar:** Quickly switch and test multiple native UI widgets including **Primary Elevated Button**, **Outlined Button**, **Text Button**, **Icon Button**, **Floating Action Button (FAB)**, **Outlined TextField**, **Filled TextField**, and more.
- **Live Interaction Tracking:** Built-in interactive **Tap Counter** and canvas overlay controls right below the mobile frame, plus a one-click **Reset** option.

### 2. Real-Time Property Inspector
Customize component styles visually with instant live updates across five dedicated inspector tabs:
- **Spacing:** Adjust Horizontal/Vertical Padding and Horizontal/Vertical Margin with precision pixel sliders.
- **Borders:** Configure Border Radius (`8px` Sharp, `14px`, `24px` presets or custom slider) and toggle outer **Border Stroke**.
- **Shadows:** Fine-tune elevation and shadow depth.
- **Typography:** Customize font weight, size, letter spacing, and line height.
- **Colors & Variants:** Modify foreground, background, and state colors dynamically.

### 3. Live WCAG Contrast Ratio Auditing
- **Real-Time Accessibility Badge:** Displays the exact live contrast ratio (e.g., `WCAG: 5.17:1 (AA PASS)` / `4.94:1 (AA PASS)`) in both the header and inspector panel as colors and typography change.

### 4. Dual-Framework Production Code Export
- **Export Production Code Modal:** Generates clean, ready-to-use native code targeting **NativeCanvas Tokens**.
- **Multi-Platform Output:** Switch seamlessly between **Flutter (Dart)** and **Jetpack Compose** tabs with one-click **Copy Code** functionality.

### 5. Modern Workspace UI
- **Light / Dark Theme Toggle:** Switch studio themes from the top navigation bar.
- **PWA & CanvasKit Powered:** Built with Flutter Web (`main.dart.js`, `canvaskit/`, `flutter_service_worker.js`) for smooth hardware-accelerated rendering.

---

## 📂 File Architecture

```text
├── index.html                 # Entry point & viewport configuration
├── manifest.json              # Web App Manifest for PWA support
├── flutter.js                 # Flutter Web runtime loader
├── flutter_bootstrap.js       # Application bootstrapper
├── flutter_service_worker.js  # Service worker for offline caching
├── main.dart.js               # Compiled Dart/Flutter UI sandbox & code generator
├── canvaskit/                 # Hardware-accelerated CanvasKit rendering engine
├── assets/                    # Fonts, icons, and UI resources
└── icons/                     # App & favicon icon set
```

---

## 🚀 Usage

1. Open the **[Live Demo](https://saad-creator123.github.io/Native-Canvas/)** in your browser.
2. Select a UI widget (e.g., *Primary Elevated Button*, *Text Button*, *TextField*) from the top component bar.
3. Adjust **Spacing**, **Borders**, **Shadows**, **Typography**, and **Colors** in the right-hand inspector while monitoring the live **WCAG contrast badge**.
4. Click **`<> Export Code`** at the bottom of the device frame, choose **Flutter (Dart)** or **Jetpack Compose**, and copy the generated code.

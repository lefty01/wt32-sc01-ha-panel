# AGENTS.md - Guidelines for ESPHome / Home Assistant Projects

This repository contains ESPHome configurations, custom components, and LVGL UI implementations for Home Assistant integration (specifically targeting hardware like the ESP32-2432S028R "Cheap Yellow Display" / CYD).

---

## 1. Project Architecture & Standards

- **Language & Frameworks**: YAML for ESPHome configuration, C++ (`.cpp` / `.h` or inline lambdas) for advanced logic, and LVGL (Light and Versatile Graphics Library) for display UI design.
- **Modularity**: Keep YAML files clean. When configurations or display pages grow, modularize using ESPHome packages (`packages:` key) where appropriate, separating hardware pin definitions, WiFi/API boilerplate, and UI/dashboard code.
- **Secrets Management**: **Never** hardcode sensitive data like WiFi credentials, OTA passwords, or API encryption keys. Always use ESPHome secrets (`!secret variable_name`) referencing a local `secrets.yaml` (which must be gitignored).

---

## 2. ESPHome & Hardware Best Practices

- **Hardware Target (CYD / ESP32)**:
  - Board: `esp32dev` (ESP32-WROVER with PSRAM where applicable).
  - Framework: Arduino.
  - Be mindful of memory and CPU constraints. Avoid heavy polling or blocking operations inside lambdas or fast intervals.
- **Display, SPI, & Touchscreen Section (CRITICAL)**:
  - **Do NOT touch or modify** the existing SPI, display controller, backlight, or touchscreen driver configuration sections for this hardware unless explicitly instructed and there is verifiable, real evidence that changes will improve performance, stability, or usability. These configurations are highly sensitive and prone to breaking hardware compatibility.
- **WiFi & Network Resilience**:
  - Configure reliable fallback mechanisms (e.g., Captive Portal AP fallback).
  - Avoid tight loops that block the ESPHome event loop / WiFi task.
- **Logging**:
  - Use appropriate log levels (`logger:`) and meaningful log tags to aid debugging over serial or OTA logs.

---

## 3. LVGL (GUI) Guidelines

- **UI State & Responsiveness**:
  - Keep UI updates tied efficiently to display page visibility (`id(page_name).is_showing()`) to save cycles when a screen isn't active.
  - Handle animations cleanly, ensuring they start/stop conditionally to prevent memory leaks or redundant CPU overhead.
- **Styling & Colors**:
  - Maintain consistent color palettes (e.g., status indicators for charging, heating, solar power generation).
  - Use clear text labels, appropriate font sizes, and readable layouts suited for small touch displays (480 x 320, or 320x240)


---

## 4. Coding & Style Conventions

- **YAML Formatting**:
  - Use 2-space indentation consistently.
  - Add descriptive comments above blocks, especially for pin mappings, lambdas, and complex interval logic.
- **C++ / Lambdas**:
  - Keep inline lambdas concise. For extensive custom logic, prefer writing separate C++ header/source files under a `components/` or `src/` directory.
  - Always check for `isnan()` on sensor states before performing math or UI updates.

---

## 5. Development & Contribution Workflow

- **Validation**: Whenever modifying or adding ESPHome YAML, mention or remind the user to validate the configuration using `esphome config <file.yaml>` before attempting compilation or flashing.
- **Safety**: Do not commit secrets, private IPs, or personal credentials.

## 6. Update Version

- ** there's an field: id: cyd_version
  - step at least the patch version by one on every change done to the file.

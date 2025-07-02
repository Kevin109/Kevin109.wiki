## 🧭 Overview

This wiki provides documentation and configuration guidelines for integrating Rocktech TFT LCD displays into embedded Linux systems. Whether you're developing a custom HMI solution, an industrial device, or a smart control panel, this resource will help you correctly configure display parameters through Device Tree and driver settings.

We currently focus on Rockchip-based platforms like RK3566, RK3576, and PX30, with support for RGB，eDP，MCU，MIPI-DSI and LVDS interface displays.

For full display specs and custom design services, visit our [[industrial TFT display overview](https://www.rocktech.com.hk/industrial-tft-displays/)](https://www.rocktech.com.hk/industrial-tft-displays/).

---

## 📦 What You'll Find Here

This wiki is structured to help engineers navigate the steps required to configure Rocktech TFT modules:

* Device Tree examples for RGB，eDP，MIPI/DSI and LVDS displays
* Backlight PWM configuration
* Touch panel I2C driver integration
* Display timings and resolution settings
* Common troubleshooting tips
* Links to compatible SBCs and SoCs

Each supported display model has its own dedicated wiki page with specific configuration instructions.

---

## 📘 Supported Display Modules

We currently include configuration guides for the following panels:

* **RK070CU01** — 7" 1024×600 LVDS display with capacitive touch
* **RK050HR18** — 5" 720×1280 MIPI display with bonded touch
* **RK101II09** — 10.1" high-brightness LVDS panel
* More models coming soon...

You can find all configuration files and samples in the GitHub repo’s main directory:
👉 [rocktech-tft-display-configs](https://github.com/Kevin109/rocktech-tft-display-configs)

---

## 🔗 Related Links

* 🔹 **GitHub Home**
  [https://github.com/Kevin109](https://github.com/Kevin109)

* 🔹 **Rocktech’s Custom Display Solutions**
  [https://www.rocktech.com.hk/custom-tft-display/](https://www.rocktech.com.hk/custom-tft-display/)


---

## 🙋 Need Help?

If you have a question about display wiring, timing setup, or BSP integration for Rockchip boards, feel free to open an issue or start a discussion in this repo.

This wiki will be continuously updated to include more panel models, interface combinations, and tips for developers working on Linux- or Android-based display systems.
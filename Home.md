## 🌝 Overview

This GitHub wiki serves as a hub for Rocktech-related embedded display configuration projects, curated and maintained by [[Kevin Zhang](https://github.com/Kevin109)](https://github.com/Kevin109). The repository focuses on Linux and Android-based device tree integration, with special attention to TFT LCD modules using MIPI-DSI, LVDS, RGB, and eDP interfaces.

Whether you're working on a custom HMI, an industrial panel PC, or an embedded board for smart home control, these resources will help you correctly configure screen timings, backlight control, I2C touch controllers, and BSP-level integration.

---

## 📚 Featured Repositories

* **[[rocktech-tft-display-configs](https://github.com/Kevin109/rocktech-tft-display-configs)](https://github.com/Kevin109/rocktech-tft-display-configs)**
  A comprehensive collection of Linux kernel Device Tree overlays for various Rockchip-based boards and display modules, including:

  * RK070CU01 (1024x600 LVDS)
  * RK050HR18 (800x480 RGB)
  * RK101HI34E (10.1" LVDS High Brightness)

* **More repositories coming soon**: GPIO test tools, Qt-based HMI demos, and WiFi/LED/Touch diagnostic apps.

---

## 🧹 What You'll Find

* Ready-to-use DTSI fragments for LVDS, MIPI, RGB panels
* Backlight PWM and GPIO configurations
* Touch panel I2C integration examples
* Tips for tuning `display-timings`, `port`, `endpoint`, `pinctrl`
* Compatible SoC: RK3566, PX30, RK3399, RK3588
* Support for Android BSP and Linux Buildroot/Yocto systems

---

## 🌐 External Resources

To help you design and integrate industrial-grade TFT LCDs, you may find the following links useful:

* 🔗 [Rocktech Custom Display Guide](https://www.rocktech.com.hk/custom-tft-display/)
  Overview of cover lens, FPC, backlight and bonding options for custom LCD modules.

* 🔗 [Rocktech TFT Display Configs](https://github.com/Kevin109/rocktech-tft-display-configs)
  GitHub project containing all supported Device Tree configuration files.

* 🔗 [Developer Profile & Links](https://linktr.ee/rocktech1)
  A collection of social, project, and article links related to embedded SBC and display design.

---

## 🧠 For Developers

If you're designing a board that integrates a custom display, you’ll often face challenges like:

* Timing mismatch due to incorrect `pixelclock`
* Blank screen because of unconfigured endpoints
* Backlight not enabled due to wrong PWM or GPIO mode
* No touch response without I2C bindings

This wiki provides documented solutions to these problems, saving time and ensuring successful board bring-up.

---

## 📩 Contact & Contribution

Feel free to open Issues or Discussions in any of the linked repositories if you're working on display interfaces for Rockchip platforms. Contributions to the configuration projects are welcome!
# Rootpass

Rootpass is a custom Magisk module built to bypass root detection, spoof device properties, and improve compatibility with apps that enforce integrity checks (Play Integrity, SafetyNet, and similar).

⚡ Designed for enthusiasts who want full control over their rooted device without constantly fighting app restrictions.


---

✨ Features

🔒 Root masking – hides su binary, Magisk traces, and common root artifacts.

📱 Device property spoofing – automatically sets device props (e.g. Pixel 10 Pro XL) for compatibility.

🛡 Integrity bypass hooks – injects scripts to improve SafetyNet / Play Integrity pass rates.

⚙️ Custom hooks – Play Integrity, SafetyNet, and Rootmask logic included in dedicated scripts.

🧩 Configurable – tweak props and hook settings via config files in /system/etc.

⚡ Lightweight – modular design with bin/, lib/, and framework patches.


Installation

1. Download the latest Rootpass.zip release.


2. Flash in Magisk Manager → Modules → Install from Storage.


3. Reboot your device.


4. (Optional) Edit configs in /system/etc to customize behavior.


⚡ How It Works

At boot, post-fs-data.sh and service.sh set up environment, props, and hooks.

bin/ + xbin/ tools handle root masking and redirection.

lib/ libraries and framework/ JARs provide integration hooks for Play Integrity & SafetyNet.

Configs in etc/ define how aggressive masking/spoofing should be.


⚠️ Disclaimer

This project is experimental.

Use at your own risk — I am not responsible for bricked devices, app bans, or data loss.

Made for educational purposes and personal research.

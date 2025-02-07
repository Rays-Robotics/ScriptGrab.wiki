# ScriptGrab Installation Guide

**ScriptGrab** is a lightweight and powerful script manager designed to simplify the process of downloading, managing, and running shell scripts. This guide will walk you through the installation process for **ScriptGrab v2.1**.

---

## Installation Steps

1. **Download the Installer**

   Open your terminal and run the following command:

   ```bash
   wget https://github.com/Rays-Robotics/ScriptGrab/raw/refs/heads/main/install-scriptgrab.sh -O install-scriptgrab.sh
   ```

2. **Make the Installer Executable**

   Set the executable permission for the downloaded script:

   ```bash
   chmod +x install-scriptgrab.sh
   ```

3. **Run the Installer**

   Execute the installation script:

   ```bash
   ./install-scriptgrab.sh
   ```

4. **Update Your Environment**

   After installation, either restart your terminal or run the following command to update your `PATH`:

   ```bash
   source ~/.bashrc
   ```

---

## One-Command Installation

Alternatively, you can install ScriptGrab v2.1 in one go by running:

```bash
wget https://github.com/Rays-Robotics/ScriptGrab/raw/refs/heads/main/install-scriptgrab.sh -O install-scriptgrab.sh && chmod +x install-scriptgrab.sh && ./install-scriptgrab.sh
```

---

That's it! You have now installed **ScriptGrab v2.1**. Enjoy managing your shell scripts with ease.
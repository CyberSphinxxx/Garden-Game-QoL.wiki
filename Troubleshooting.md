## Common Issues

### 1. Bot isn't clicking / Mouse moves to wrong place
**Cause:** Display Scaling.
**Fix:**
* Go to Windows Settings -> System -> Display.
* Set **Scale and layout** to **100%**.
* Restart the bot.

### 2. "Inventory Full" not detected
**Cause:** The bot relies on specific images to see the popup.
**Fix:**
* Ensure your game theme is standard.
* If you are on a different resolution, take a screenshot of your specific "Inventory Full" popup, name it `inventory_full.png`, and replace the file in `src/images/`.

### 3. Crash on Linux/Mac: "AttributeError: module 'ctypes' has no attribute 'windll'"
**Cause:** Using an old version (< v3.1.2) that tried to use Windows drivers.
**Fix:**
* Update to **v3.1.2** or newer.
* We now use `pynput` for non-Windows systems automatically.

### 4. Bot scrolls past items in Shop
**Cause:** Lag or slow internet.
**Fix:**
* In Settings, increase the **Scroll Delay** or **Search Attempts**.
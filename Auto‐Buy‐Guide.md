# Auto-Buy & Shop Settings

Introduced in **v3.1.0**, the Auto-Buy system allows the bot to purchase seeds automatically, creating an infinite farming loop.

## Recommended Settings
To prevent the bot from getting stuck or missing stock, use these settings in the "Shop" tab:

| Setting | Recommended | Reason |
| :--- | :--- | :--- |
| **Seeds Per Trip** | **10+** | Shops often sell more than +1 seeds. Buying 1 at a time is inefficient. |
| **Interval** | **180s (3m)** | The game shop resets stock every 3 minutes. Syncing to this ensures fresh stock. |
| **Enable Shopping** | **ON** | Turn this ON in the main farm tab to enable autobuy while doing the farm loop. |

## How it Works
1.  **Trigger:** When the harvest timer hits 0.
2.  **Reset:** The bot presses `Shift+1` then `Space` to go to the shop view (ensuring it starts at the top).
3.  **Search:** It scrolls down, scanning for **all** selected seeds in a single pass.
4.  **Buy:** It clicks the "Buy" button if a selected seed is found.
5.  **Return:** It goes back to the farm to continue harvesting.

## ⚠️ Important Note
- The bot requires the game window to be **focused** and **visible**. Do not minimize the magic garden window while Auto-Buy is running.
- you can minimize the app, its just the game window is important when you started the loop.
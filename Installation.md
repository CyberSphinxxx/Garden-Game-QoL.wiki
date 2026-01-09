# Installation Guide

You can run the bot in two ways: using the pre-built executable (easiest) or running from source (for developers/Linux/Mac).

## Option 1: Windows Executable (Recommended)
1.  Go to the [Releases Page](https://github.com/CyberSphinxxx/Magic-Garden-Discord-Bot/releases).
2.  Download the latest `MagicGardenBot.exe`.
3.  Place it in a dedicated folder (e.g., `Desktop/MagicGardenBot`).
4.  Double-click to run.
    * *Note: If Windows Defender warns you, click "More Info" -> "Run Anyway". This happens because the bot is not digitally signed.*

## Option 2: Running from Source (Windows/Linux/Mac)
If you want to modify the code or are on a non-Windows OS.

### Prerequisites
* [Python 3.10+](https://www.python.org/downloads/) installed.
* Git installed.

### Steps
1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/CyberSphinxxx/Magic-Garden-Discord-Bot.git](https://github.com/CyberSphinxxx/Magic-Garden-Discord-Bot.git)
    cd Magic-Garden-Discord-Bot
    ```
2.  **Install Dependencies:**
    ```bash
    pip install -r requirements.txt
    ```
    * *Note: On v3.1.2+, this automatically handles OS-specific drivers.*
3.  **Run the Bot:**
    ```bash
    python main.py
    ```
# AI-jarvis-made-by-Vardaaan-Singh-Rajput-in-progress-
It is in progress
# 🤖 Vardaan AI — JARVIS 3.4

**Vardaan AI JARVIS 3.4** is a Windows-based personal assistant written in Python.

It provides a simple JARVIS-style interface with **Voice Mode** and **Typing Mode**, while using Python's standard library and built-in Windows features.

## ✨ Features

* 🎤 Voice commands
* ⌨️ Typing commands
* 🇮🇳 Basic Hindi command support
* 🇬🇧 English command support
* 🔊 Voice responses
* 🕐 Current time
* 📅 Current date
* 📆 Current day
* 🌐 Open websites
* 🎨 Open Canva
* 🔎 Google search
* ▶️ YouTube search
* 📧 Open Gmail
* 🤖 Open ChatGPT
* 📁 Open Windows folders
* 📄 Open Notepad
* 🧮 Open Calculator
* 🎨 Open Paint
* 💻 Open Command Prompt
* 🗑️ Open Recycle Bin
* 🔋 Battery information
* 📶 Wi-Fi information
* 🖥️ Basic system information
* 📸 Screenshot
* 🔐 Lock PC
* 🌙 Sleep PC
* 🔄 Restart PC
* ⏰ Timer
* 📝 Save notes
* 🛡️ Safe error handling

## 🧠 Voice Recognition

JARVIS uses the **Windows built-in Speech Recognition engine** through PowerShell.

No third-party Python speech-recognition package is required.

Voice recognition quality depends on:

* Microphone quality
* Windows microphone permissions
* Windows Speech Recognition settings
* Background noise
* Pronunciation

## 📦 Requirements

* Windows 10 or Windows 11
* Python 3.x
* Working microphone for Voice Mode
* Internet connection for websites and web searches

**No `pip install` command is required.**

## 🚀 How to Run

Download or clone this repository.

Open Command Prompt in the project folder and run:

```bash
python jarvis.py
```

JARVIS will show:

```text
==============================================================
              WELCOME TO VARDAAN AI
                   JARVIS 3.4
==============================================================

SELECT HOW YOU WANT TO CONTROL JARVIS

  [1] VOICE
  [2] TYPING
```

Choose:

```text
1
```

for Voice Mode.

Choose:

```text
2
```

for Typing Mode.

---

# 🎤 Example Voice Commands

```text
Open Canva
Open Google
Open YouTube
Open Gmail
Open ChatGPT
What is the time
What is today's date
What day is today
Search Google Python
Search YouTube Minecraft
Open Notepad
Open Calculator
Open Paint
Open CMD
Open Downloads
Open Desktop
Battery
Wi-Fi
System information
Take screenshot
Start timer 10
Make a note buy a new notebook
Lock computer
Sleep computer
Restart computer
Exit
```

## 🇮🇳 Hindi Examples

Basic Hindi/English mixed commands can also be used:

```text
Canva kholo
Google kholo
YouTube kholo
Time batao
Date batao
Calculator kholo
Notepad kholo
Downloads kholo
Screenshot lo
Timer lagao 10
```

---

# 💻 Full JARVIS 3.4 Code

Save the following code as:

```text
jarvis.py
```

```python
import os
import sys
import time
import datetime
import webbrowser
import subprocess
import urllib.parse
import threading


HOME = os.path.expanduser("~")

DESKTOP = os.path.join(HOME, "Desktop")
DOWNLOADS = os.path.join(HOME, "Downloads")
DOCUMENTS = os.path.join(HOME, "Documents")
PICTURES = os.path.join(HOME, "Pictures")
VIDEOS = os.path.join(HOME, "Videos")
MUSIC = os.path.join(HOME, "Music")

NOTES_FILE = os.path.join(
    DESKTOP,
    "Vardaan_AI_Notes.txt"
)


def clear_screen():
    os.system("cls" if os.name == "nt" else "clear")


def main_header():
    clear_screen()

    print("=" * 62)
    print("              WELCOME TO VARDAAN AI")
    print("                   JARVIS 3.4")
    print("=" * 62)
    print()


def compact_help():

    print("-" * 62)
    print("WHAT I CAN DO")
    print("-" * 62)

    print(
        "Time/Date/Day | Canva | Google | YouTube | Search"
    )

    print(
        "Notepad | Calculator | Paint | CMD | Explorer"
    )

    print(
        "Downloads | Desktop | Documents | Pictures | Videos | Music"
    )

    print(
        "Battery | Wi-Fi | System Info | Screenshot"
    )

    print(
        "Timer | Notes | Recycle Bin | Lock | Sleep | Restart"
    )

    print(
        "Examples: 'open Canva' | 'what is the time' | "
        "'search Google Python'"
    )

    print(
        "Say/type HELP for commands or EXIT to close."
    )

    print("-" * 62)
    print()


def speak(text):

    print("JARVIS :", text)

    if os.name != "nt":
        return

    try:

        safe_text = str(text).replace("'", "''")

        ps_command = (
            "Add-Type -AssemblyName System.Speech; "
            "$voice = New-Object "
            "System.Speech.Synthesis.SpeechSynthesizer; "
            "$voice.Rate = 0; "
            "$voice.Volume = 100; "
            "$voice.Speak('" +
            safe_text +
            "')"
        )

        subprocess.run(
            [
                "powershell.exe",
                "-NoProfile",
                "-Command",
                ps_command
            ],
            stdout=subprocess.DEVNULL,
            stderr=subprocess.DEVNULL,
            timeout=30
        )

    except Exception:
        pass


def listen():

    print()
    print("🎤 Listening... Speak now.")

    ps_code = r'''
Add-Type -AssemblyName System.Speech

try {

    $recognizer = New-Object System.Speech.Recognition.SpeechRecognitionEngine

    $recognizer.SetInputToDefaultAudioDevice()

    $grammar = New-Object System.Speech.Recognition.DictationGrammar

    $recognizer.LoadGrammar($grammar)

    $result = $recognizer.Recognize(
        [TimeSpan]::FromSeconds(10)
    )

    if ($result -ne $null) {
        Write-Output $result.Text
    }

    $recognizer.Dispose()

}
catch {
    Write-Output ""
}
'''

    try:

        result = subprocess.run(
            [
                "powershell.exe",
                "-NoProfile",
                "-ExecutionPolicy",
                "Bypass",
                "-Command",
                ps_code
            ],
            capture_output=True,
            text=True,
            encoding="utf-8",
            errors="ignore",
            timeout=15
        )

        text = result.stdout.strip()

        if text:

            print("YOU    :", text)

            return normalize(text)

        print("JARVIS : I didn't hear anything.")

        return ""

    except subprocess.TimeoutExpired:

        print("JARVIS : Listening timed out.")

        return ""

    except Exception:

        print("JARVIS : Microphone could not be accessed.")

        return ""


def normalize(text):

    text = str(text).strip().lower()

    replacements = {
        "can va": "canva",
        "you tube": "youtube",
        "chat g p t": "chatgpt",
        "wi fi": "wifi",
        "wi-fi": "wifi",
        "गूगल": "google",
        "यूट्यूब": "youtube",
        "कैनवा": "canva",
        "कैलकुलेटर": "calculator",
        "नोटपैड": "notepad",
        "स्क्रीनशॉट": "screenshot",
        "बैटरी": "battery",
        "समय": "time",
        "तारीख": "date",
    }

    for old, new in replacements.items():

        text = text.replace(old, new)

    return text


def open_chrome(url=None):

    chrome_paths = [

        os.path.join(
            os.environ.get("PROGRAMFILES", ""),
            "Google",
            "Chrome",
            "Application",
            "chrome.exe"
        ),

        os.path.join(
            os.environ.get("PROGRAMFILES(X86)", ""),
            "Google",
            "Chrome",
            "Application",
            "chrome.exe"
        ),

        os.path.join(
            os.environ.get("LOCALAPPDATA", ""),
            "Google",
            "Chrome",
            "Application",
            "chrome.exe"
        )
    ]

    chrome = None

    for path in chrome_paths:

        if os.path.isfile(path):

            chrome = path
            break

    try:

        if chrome:

            if url:

                subprocess.Popen(
                    [chrome, url]
                )

            else:

                subprocess.Popen(
                    [chrome]
                )

        else:

            if url:

                webbrowser.open(url)

            else:

                webbrowser.open(
                    "https://www.google.com"
                )

        return True

    except Exception:

        return False


def open_site(name, url):

    if open_chrome(url):

        speak("Opening " + name)

    else:

        speak(
            "I could not open " + name
        )


def open_canva():

    open_site(
        "Canva",
        "https://www.canva.com"
    )


def open_google():

    open_site(
        "Google",
        "https://www.google.com"
    )


def open_youtube():

    open_site(
        "YouTube",
        "https://www.youtube.com"
    )


def open_gmail():

    open_site(
        "Gmail",
        "https://mail.google.com"
    )


def open_chatgpt():

    open_site(
        "ChatGPT",
        "https://chatgpt.com"
    )


def google_search(query):

    if not query:

        speak(
            "What should I search?"
        )

        return

    url = (
        "https://www.google.com/search?q=" +
        urllib.parse.quote_plus(query)
    )

    open_chrome(url)

    speak(
        "Searching Google for " +
        query
    )


def youtube_search(query):

    if not query:

        speak(
            "What should I search on YouTube?"
        )

        return

    url = (
        "https://www.youtube.com/results?search_query=" +
        urllib.parse.quote_plus(query)
    )

    open_chrome(url)

    speak(
        "Searching YouTube for " +
        query
    )


def tell_time():

    now = datetime.datetime.now()

    speak(
        "The time is " +
        now.strftime("%I:%M %p")
    )


def tell_date():

    now = datetime.datetime.now()

    speak(
        "Today's date is " +
        now.strftime("%d %B %Y")
    )


def tell_day():

    now = datetime.datetime.now()

    speak(
        "Today is " +
        now.strftime("%A")
    )


def tell_datetime():

    now = datetime.datetime.now()

    speak(
        "Today is " +
        now.strftime("%A") +
        ". The date is " +
        now.strftime("%d %B %Y") +
        ". The time is " +
        now.strftime("%I:%M %p")
    )


def open_app(command, name):

    try:

        subprocess.Popen(command)

        speak(
            "Opening " + name
        )

    except Exception:

        speak(
            name +
            " could not be opened."
        )


def open_notepad():

    open_app(
        ["notepad.exe"],
        "Notepad"
    )


def open_calculator():

    open_app(
        ["calc.exe"],
        "Calculator"
    )


def open_paint():

    open_app(
        ["mspaint.exe"],
        "Paint"
    )


def open_cmd():

    open_app(
        ["cmd.exe"],
        "Command Prompt"
    )


def open_explorer():

    open_app(
        ["explorer.exe"],
        "File Explorer"
    )


def open_folder(path, name):

    try:

        if os.path.exists(path):

            os.startfile(path)

            speak(
                "Opening " + name
            )

        else:

            speak(
                name +
                " folder was not found."
            )

    except Exception:

        speak(
            "I could not open " +
            name
        )


def open_recycle_bin():

    try:

        subprocess.Popen(
            [
                "explorer.exe",
                "shell:RecycleBinFolder"
            ]
        )

        speak(
            "Opening Recycle Bin."
        )

    except Exception:

        speak(
            "I could not open Recycle Bin."
        )


def battery_info():

    try:

        command = (
            "(Get-CimInstance Win32_Battery)"
            ".EstimatedChargeRemaining"
        )

        result = subprocess.run(
            [
                "powershell.exe",
                "-NoProfile",
                "-Command",
                command
            ],
            capture_output=True,
            text=True,
            encoding="utf-8",
            errors="ignore",
            timeout=10
        )

        value = result.stdout.strip()

        if value:

            speak(
                "Your battery is " +
                value +
                " percent."
            )

        else:

            speak(
                "Battery information is unavailable."
            )

    except Exception:

        speak(
            "Battery information is unavailable."
        )


def wifi_info():

    try:

        result = subprocess.run(
            [
                "netsh",
                "wlan",
                "show",
                "interfaces"
            ],
            capture_output=True,
            text=True,
            encoding="utf-8",
            errors="ignore",
            timeout=10
        )

        output = result.stdout

        ssid = ""

        for line in output.splitlines():

            line = line.strip()

            if (
                line.lower().startswith("ssid")
                and
                "bssid" not in line.lower()
            ):

                parts = line.split(
                    ":",
                    1
                )

                if len(parts) == 2:

                    ssid = parts[1].strip()

                    break

        if ssid:

            speak(
                "You are connected to " +
                ssid
            )

        else:

            speak(
                "I could not find the connected Wi-Fi."
            )

    except Exception:

        speak(
            "Wi-Fi information is unavailable."
        )


def system_info():

    try:

        computer = os.environ.get(
            "COMPUTERNAME",
            "Unknown"
        )

        print()
        print(
            "Computer :",
            computer
        )

        print(
            "Python   :",
            sys.version.split()[0]
        )

        print(
            "Operating System :",
            os.name
        )

        print()

        speak(
            "Your computer name is " +
            computer
        )

    except Exception:

        speak(
            "System information is unavailable."
        )


def take_screenshot():

    try:

        if not os.path.exists(PICTURES):

            os.makedirs(PICTURES)

        filename = (
            "Vardaan_AI_" +
            datetime.datetime.now().strftime(
                "%Y%m%d_%H%M%S"
            ) +
            ".png"
        )

        path = os.path.join(
            PICTURES,
            filename
        )

        ps = r'''
Add-Type -AssemblyName System.Windows.Forms
Add-Type -AssemblyName System.Drawing

$screen = [System.Windows.Forms.Screen]::PrimaryScreen

$bitmap = New-Object System.Drawing.Bitmap(
    $screen.Bounds.Width,
    $screen.Bounds.Height
)

$graphics = [System.Drawing.Graphics]::FromImage($bitmap)

$graphics.CopyFromScreen(
    $screen.Bounds.Location,
    [System.Drawing.Point]::Empty,
    $screen.Bounds.Size
)

$bitmap.Save(
    'PATHHERE',
    [System.Drawing.Imaging.ImageFormat]::Png
)

$graphics.Dispose()
$bitmap.Dispose()
'''

        ps = ps.replace(
            "PATHHERE",
            path.replace("'", "''")
        )

        subprocess.run(
            [
                "powershell.exe",
                "-NoProfile",
                "-Command",
                ps
            ],
            stdout=subprocess.DEVNULL,
            stderr=subprocess.DEVNULL,
            timeout=20
        )

        if os.path.exists(path):

            speak(
                "Screenshot saved successfully."
            )

        else:

            speak(
                "Screenshot could not be saved."
            )

    except Exception:

        speak(
            "Screenshot failed."
        )


def lock_pc():

    speak(
        "Locking the computer."
    )

    try:

        subprocess.run(
            [
                "rundll32.exe",
                "user32.dll,LockWorkStation"
            ]
        )

    except Exception:

        speak(
            "I could not lock the computer."
        )


def sleep_pc():

    speak(
        "Putting the computer to sleep."
    )

    try:

        subprocess.run(
            [
                "rundll32.exe",
                "powrprof.dll,SetSuspendState",
                "0,1,0"
            ]
        )

    except Exception:

        speak(
            "Sleep command failed."
        )


def restart_pc():

    speak(
        "Restarting the computer in ten seconds."
    )

    try:

        subprocess.Popen(
            [
                "shutdown",
                "/r",
                "/t",
                "10"
            ]
        )

    except Exception:

        speak(
            "Restart command failed."
        )


def save_note(text):

    if not text:

        speak(
            "Please tell me what to write."
        )

        return

    try:

        with open(
            NOTES_FILE,
            "a",
            encoding="utf-8"
        ) as file:

            file.write(
                "[" +
                datetime.datetime.now().strftime(
                    "%d-%m-%Y %I:%M %p"
                ) +
                "] " +
                text +
                "\n"
            )

        speak(
            "Your note has been saved."
        )

    except Exception:

        speak(
            "I could not save the note."
        )


def start_timer(seconds):

    try:

        seconds = int(seconds)

    except Exception:

        speak(
            "Please give a valid number."
        )

        return

    if seconds <= 0:

        speak(
            "Timer must be greater than zero."
        )

        return

    speak(
        "Timer started for " +
        str(seconds) +
        " seconds."
    )

    def timer_worker():

        time.sleep(seconds)

        speak(
            "Sir, your timer is finished."
        )

    thread = threading.Thread(
        target=timer_worker,
        daemon=True
    )

    thread.start()


def full_help():

    print()
    print("=" * 62)
    print("                 JARVIS COMMANDS")
    print("=" * 62)

    print(
        "TIME     : time | date | day | date and time"
    )

    print(
        "WEB      : open Canva | Google | YouTube | Gmail"
    )

    print(
        "SEARCH   : search Google <word>"
    )

    print(
        "           search YouTube <word>"
    )

    print(
        "APPS     : Notepad | Calculator | Paint | CMD"
    )

    print(
        "FOLDERS  : Downloads | Desktop | Documents | Pictures"
    )

    print(
        "           Videos | Music | Explorer"
    )

    print(
        "SYSTEM   : battery | Wi-Fi | system info | screenshot"
    )

    print(
        "CONTROL  : lock | sleep | restart"
    )

    print(
        "TOOLS    : timer 10 | make a note <text>"
    )

    print(
        "OTHER    : recycle bin | help | exit"
    )

    print("=" * 62)
    print()


def get_number(text):

    number = ""

    for char in text:

        if char.isdigit():

            number += char

    if number:

        return int(number)

    return None


def process_command(command):

    command = normalize(command)

    if not command:

        return True

    if (
        command in [
            "exit",
            "quit",
            "close"
        ]
        or
        "exit jarvis" in command
        or
        "बंद करो" in command
        or
        "बंद कर दो" in command
    ):

        speak(
            "Goodbye sir. Have a great day."
        )

        return False


    if (
        command == "help"
        or
        command == "show commands"
        or
        command == "commands"
    ):

        full_help()

        return True


    if command in [
        "hello",
        "hi",
        "hey",
        "नमस्ते"
    ]:

        speak(
            "Hello sir. I am ready."
        )

        return True


    if (
        "date and time" in command
        or
        "time and date" in command
    ):

        tell_datetime()

        return True


    if (
        command == "time"
        or
        "what is the time" in command
        or
        "current time" in command
        or
        "time batao" in command
    ):

        tell_time()

        return True


    if (
        command == "date"
        or
        "today date" in command
        or
        "today's date" in command
        or
        "todays date" in command
        or
        "date batao" in command
    ):

        tell_date()

        return True


    if (
        command == "day"
        or
        "what day" in command
        or
        "which day" in command
        or
        "day batao" in command
    ):

        tell_day()

        return True


    if "canva" in command:

        open_canva()

        return True


    if (
        "open google" in command
        or
        "google kholo" in command
    ):

        open_google()

        return True


    if (
        "open youtube" in command
        or
        "youtube kholo" in command
    ):

        open_youtube()

        return True


    if "open gmail" in command:

        open_gmail()

        return True


    if (
        "open chatgpt" in command
        or
        "open chat gpt" in command
    ):

        open_chatgpt()

        return True


    if command.startswith("search google"):

        query = command[
            len("search google"):
        ].strip()

        google_search(query)

        return True


    if command.startswith("search youtube"):

        query = command[
            len("search youtube"):
        ].strip()

        youtube_search(query)

        return True


    if (
        "open notepad" in command
        or
        "notepad kholo" in command
    ):

        open_notepad()

        return True


    if (
        "open calculator" in command
        or
        "calculator kholo" in command
    ):

        open_calculator()

        return True


    if (
        "open paint" in command
        or
        "paint kholo" in command
    ):

        open_paint()

        return True


    if (
        "open cmd" in command
        or
        "cmd kholo" in command
    ):

        open_cmd()

        return True


    if (
        "file explorer" in command
        or
        "open explorer" in command
        or
        "explorer kholo" in command
    ):

        open_explorer()

        return True


    if (
        "downloads" in command
        or
        "download folder" in command
        or
        "download kholo" in command
    ):

        open_folder(
            DOWNLOADS,
            "Downloads"
        )

        return True


    if (
        "desktop" in command
        or
        "desktop kholo" in command
    ):

        open_folder(
            DESKTOP,
            "Desktop"
        )

        return True


    if (
        "documents" in command
        or
        "documents folder" in command
    ):

        open_folder(
            DOCUMENTS,
            "Documents"
        )

        return True


    if (
        "pictures" in command
        or
        "photos folder" in command
    ):

        open_folder(
            PICTURES,
            "Pictures"
        )

        return True


    if (
        "videos" in command
        or
        "video folder" in command
    ):

        open_folder(
            VIDEOS,
            "Videos"
        )

        return True


    if (
        "music" in command
        or
        "music folder" in command
    ):

        open_folder(
            MUSIC,
            "Music"
        )

        return True


    if (
        "recycle bin" in command
        or
        "recyclebin" in command
    ):

        open_recycle_bin()

        return True


    if "battery" in command:

        battery_info()

        return True


    if (
        "wifi" in command
        or
        "wi fi" in command
    ):

        wifi_info()

        return True


    if (
        "system info" in command
        or
        "system information" in command
        or
        "computer information" in command
    ):

        system_info()

        return True


    if "screenshot" in command:

        take_screenshot()

        return True


    if (
        "lock computer" in command
        or
        "lock pc" in command
        or
        command == "lock"
    ):

        lock_pc()

        return True


    if (
        "sleep computer" in command
        or
        "sleep pc" in command
        or
        command == "sleep"
    ):

        sleep_pc()

        return True


    if (
        "restart computer" in command
        or
        "restart pc" in command
        or
        command == "restart"
    ):

        restart_pc()

        return True


    if (
        command.startswith("timer")
        or
        "set timer" in command
        or
        "timer lagao" in command
    ):

        seconds = get_number(command)

        if seconds is not None:

            start_timer(seconds)

        else:

            speak(
                "Please tell me the timer seconds."
            )

        return True


    if (
        command.startswith("make a note")
        or
        command.startswith("create note")
        or
        command.startswith("note ")
    ):

        if command.startswith("make a note"):

            note = command[
                len("make a note"):
            ].strip()

        elif command.startswith("create note"):

            note = command[
                len("create note"):
            ].strip()

        else:

            note = command[
                len("note"):
            ].strip()

        save_note(note)

        return True


    speak(
        "Sorry sir, I did not understand that command."
    )

    return True


def voice_mode():

    main_header()

    print("MODE : VOICE")
    print()

    compact_help()

    speak(
        "Welcome to Vardaan AI. "
        "What can I do for you?"
    )

    failed_attempts = 0

    while True:

        command = listen()

        if not command:

            failed_attempts += 1

            if failed_attempts >= 2:

                speak(
                    "I could not hear you. "
                    "Please speak clearly."
                )

                failed_attempts = 0

            continue

        failed_attempts = 0

        running = process_command(
            command
        )

        if not running:

            break

        print()
        print("-" * 62)


def typing_mode():

    main_header()

    print("MODE : TYPING")
    print()

    compact_help()

    speak(
        "Welcome to Vardaan AI. "
        "What can I do for you?"
    )

    while True:

        try:

            command = input(
                "YOU    : "
            ).strip()

        except KeyboardInterrupt:

            print()

            speak(
                "Goodbye sir."
            )

            break

        except EOFError:

            print()

            speak(
                "Goodbye sir."
            )

            break

        if not command:

            continue

        running = process_command(
            command
        )

        if not running:

            break

        print()
        print("-" * 62)


def choose_mode():

    main_header()

    print(
        "SELECT HOW YOU WANT TO CONTROL JARVIS"
    )

    print()

    print("  [1] VOICE")
    print("  [2] TYPING")

    print()

    print(
        "Type 1 or 2"
    )

    print()

    while True:

        try:

            choice = input(
                "YOUR CHOICE : "
            ).strip().lower()

        except KeyboardInterrupt:

            print()

            return

        except EOFError:

            return

        if choice in [
            "1",
            "voice",
            "v"
        ]:

            voice_mode()

            break

        if choice in [
            "2",
            "typing",
            "type",
            "t"
        ]:

            typing_mode()

            break

        print()

        print(
            "Please select 1 for VOICE or 2 for TYPING."
        )

        print()


def main():

    choose_mode()


if __name__ == "__main__":

    try:

        main()

    except KeyboardInterrupt:

        print()
        print(
            "JARVIS stopped."
        )

    except Exception as error:

        print()
        print("=" * 62)
        print("JARVIS ERROR")
        print("=" * 62)

        print(
            type(error).__name__,
            ":",
            error
        )

        print("=" * 62)

    finally:

        print()

        input(
            "Press ENTER to close JARVIS..."
        )
```

---

## 📁 Project Structure

```text
Vardaan-AI-JARVIS/
│
├── jarvis.py
├── README.md
├── LICENSE
└── .gitignore
```

## ⚠️ Important

This project is designed primarily for **Windows** because it uses Windows built-in features such as PowerShell, Windows Speech Recognition, Windows applications and Windows system commands.

Some commands such as Lock, Sleep and Restart directly control the computer. Use them carefully.

## 🔒 Privacy

This project does not require a third-party Python package or an external AI API.

Voice recognition is handled through Windows Speech Recognition.

Do not add passwords, API keys, personal tokens or other private information to the repository.

## 📜 License

This project is licensed under the MIT License.

## 👨‍💻 Author

**Vardaan**

Vardaan AI — JARVIS 3.4

---

⭐ If you like the project, consider giving the repository a star!


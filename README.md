Simple Python Countdown Timer

A lightweight, terminal-based countdown timer that accepts user input and provides real-time updates.

Features
Flexible Input: Accepts time in `hh:mm:ss` format.
Error Handling: Validates input to ensure it is numeric, non-negative, and correctly formatted.
In-Place Updates: Uses carriage returns to update the timer on a single line rather than spamming the terminal history.

How to Use
1.  Run the script via your terminal:
    ```bash
    python timer.py
    ```
2.  When prompted, enter the desired time (e.g., `00:01:30` for 90 seconds).
3.  The timer will count down to zero and notify you when finished.

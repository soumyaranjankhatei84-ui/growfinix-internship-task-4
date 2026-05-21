# growfinix-internship-task-4
Digital Clock with Tkinter
import tkinter as tk
import time

# ================== FUNCTION ==================
def update_time():
    """Update the time every second"""
    current_time = time.strftime("%I:%M:%S %p")  # 12-hour format
    current_date = time.strftime("%A, %d %B %Y")

    time_label.config(text=current_time)
    date_label.config(text=current_date)

    # Call this function again after 1000 ms (1 second)
    root.after(1000, update_time)


def center_window(window, width=400, height=200):
    """Center the window on the screen"""
    screen_width = window.winfo_screenwidth()
    screen_height = window.winfo_screenheight()

    x = int((screen_width / 2) - (width / 2))
    y = int((screen_height / 2) - (height / 2))

    window.geometry(f"{width}x{height}+{x}+{y}")


# ================== GUI ==================
root = tk.Tk()
root.title("Digital Clock")
root.resizable(False, False)  # Non-resizable window

# Center window
center_window(root, 400, 200)

# Background color
root.configure(bg="#1e1e2f")

# Time Label
time_label = tk.Label(
    root,
    text="",
    font=("Helvetica", 36, "bold"),
    fg="#00ffcc",
    bg="#1e1e2f"
)
time_label.pack(pady=20)

# Date Label
date_label = tk.Label(
    root,
    text="",
    font=("Arial", 14),
    fg="white",
    bg="#1e1e2f"
)
date_label.pack()

# Start Clock
update_time()

# Run App
root.mainloop()
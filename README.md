import tkinter as tk
from tkinter import messagebox

# Main window
root = tk.Tk()
root.title("Advanced Calculator")
root.geometry("350x500")
root.resizable(False, False)
root.config(bg="#EAF2F8")

# Display frame
display_frame = tk.Frame(root, bg="#D6EAF8")
display_frame.pack(pady=10)

equation = tk.StringVar()

# Display box
display = tk.Entry(display_frame, textvariable=equation, font=("Arial", 20, "bold"), bg="#FDFEFE", fg="#1B4F72", bd=5, relief="ridge", justify="right", width=15)
display.grid(row=0, column=0, ipadx=8, ipady=10)

# Function to update display
def press(num):
    equation.set(equation.get() + str(num))

# Function to clear input
def clear():
    equation.set("")

# Function to evaluate the expression
def equalpress():
    try:
        total = str(eval(equation.get()))
        equation.set(total)
        messagebox.showinfo("Success", "Calculation done successfully!")
    except ZeroDivisionError:
        equation.set("")
        messagebox.showerror("Error", "Cannot divide by zero!")
    except:
        equation.set("")
        messagebox.showerror("Error", "Invalid Input!")

# Frame for buttons
button_frame = tk.Frame(root, bg="#EAF2F8")
button_frame.pack()

# Button design
button_style = {
    "font": ("Arial", 14, "bold"),
    "width": 6,
    "height": 2,
    "bd": 2,
    "relief": "ridge"
}

# Button colors
colors = {
    "num": "#D4E6F1",
    "op": "#AED6F1",
    "equal": "#5DADE2",
    "clear": "#E74C3C"
}

# Button layout
buttons = [
    ('7', 1, 0, colors["num"]), ('8', 1, 1, colors["num"]), ('9', 1, 2, colors["num"]), ('/', 1, 3, colors["op"]),
    ('4', 2, 0, colors["num"]), ('5', 2, 1, colors["num"]), ('6', 2, 2, colors["num"]), ('*', 2, 3, colors["op"]),
    ('1', 3, 0, colors["num"]), ('2', 3, 1, colors["num"]), ('3', 3, 2, colors["num"]), ('-', 3, 3, colors["op"]),
    ('0', 4, 0, colors["num"]), ('.', 4, 1, colors["num"]), ('+', 4, 2, colors["op"]), ('=', 4, 3, colors["equal"])
]

# Create buttons dynamically
for (text, row, col, color) in buttons:
    if text == "=":
        tk.Button(button_frame, text=text, command=equalpress, bg=color, fg="white", **button_style).grid(row=row, column=col, padx=5, pady=5)
    else:
        tk.Button(button_frame, text=text, command=lambda t=text: press(t), bg=color, fg="#154360", **button_style).grid(row=row, column=col, padx=5, pady=5)

# Clear button
tk.Button(root, text="Clear", command=clear, bg=colors["clear"], fg="white", font=("Arial", 14, "bold"), width=26, height=2, bd=3, relief="ridge").pack(pady=10)

root.mainloop()

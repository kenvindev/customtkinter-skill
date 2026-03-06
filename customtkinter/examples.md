# CustomTkinter – Mẫu code

## 1. App cơ bản

```python
import customtkinter

app = customtkinter.CTk()
app.geometry("600x500")
app.title("CTk example")

def button_click():
    print("button click")

button = customtkinter.CTkButton(app, text="Click", command=button_click)
button.pack(padx=20, pady=20)

app.mainloop()
```

## 2. App với class

```python
import customtkinter

class App(customtkinter.CTk):
    def __init__(self):
        super().__init__()
        self.geometry("600x500")
        self.title("CTk example")
        self.grid_rowconfigure(0, weight=1)
        self.grid_columnconfigure(0, weight=1)

        self.button = customtkinter.CTkButton(self, text="Click", command=self.button_click)
        self.button.grid(row=0, column=0, padx=20, pady=10)

    def button_click(self):
        print("button click")

app = App()
app.mainloop()
```

## 3. Form đơn giản

```python
import customtkinter

app = customtkinter.CTk()
app.geometry("400x200")

entry = customtkinter.CTkEntry(app, placeholder_text="Nhập tên")
entry.pack(padx=20, pady=10)

label = customtkinter.CTkLabel(app, text="", fg_color="transparent")
label.pack(padx=20, pady=5)

def submit():
    label.configure(text=f"Xin chào, {entry.get()}!")

button = customtkinter.CTkButton(app, text="Gửi", command=submit)
button.pack(padx=20, pady=10)

app.mainloop()
```

## 4. CTkToplevel – cửa sổ phụ

```python
import customtkinter

class ToplevelWindow(customtkinter.CTkToplevel):
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        self.geometry("400x300")
        self.label = customtkinter.CTkLabel(self, text="ToplevelWindow")
        self.label.pack(padx=20, pady=20)

class App(customtkinter.CTk):
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        self.geometry("500x400")
        self.button = customtkinter.CTkButton(self, text="Mở cửa sổ phụ", command=self.open_toplevel)
        self.button.pack(side="top", padx=20, pady=20)
        self.toplevel_window = None

    def open_toplevel(self):
        if self.toplevel_window is None or not self.toplevel_window.winfo_exists():
            self.toplevel_window = ToplevelWindow(self)
        else:
            self.toplevel_window.focus()

app = App()
app.mainloop()
```

## 5. CTkTabview

```python
import customtkinter

app = customtkinter.CTk()
app.geometry("500x400")

tabview = customtkinter.CTkTabview(master=app)
tabview.pack(padx=20, pady=20)
tabview.add("Tab 1")
tabview.add("Tab 2")
tabview.set("Tab 1")

button = customtkinter.CTkButton(master=tabview.tab("Tab 1"), text="Nút trên Tab 1")
button.pack(padx=20, pady=20)

label = customtkinter.CTkLabel(master=tabview.tab("Tab 2"), text="Nội dung Tab 2")
label.pack(padx=20, pady=20)

app.mainloop()
```

## 6. CTkScrollableFrame

```python
import customtkinter

class App(customtkinter.CTk):
    def __init__(self):
        super().__init__()
        self.grid_rowconfigure(0, weight=1)
        self.grid_columnconfigure(0, weight=1)

        self.scrollable_frame = customtkinter.CTkScrollableFrame(
            self, width=300, height=200, corner_radius=0, fg_color="transparent"
        )
        self.scrollable_frame.grid(row=0, column=0, sticky="nsew")

        for i in range(20):
            label = customtkinter.CTkLabel(self.scrollable_frame, text=f"Item {i+1}")
            label.grid(row=i, column=0, padx=20, pady=5, sticky="w")

app = App()
app.mainloop()
```

## 7. Theme và Appearance

```python
import customtkinter

customtkinter.set_appearance_mode("dark")
customtkinter.set_default_color_theme("green")

app = customtkinter.CTk()
app.geometry("400x300")
app.title("Theme example")

label = customtkinter.CTkLabel(app, text="Dark mode + Green theme")
label.pack(padx=20, pady=20)

app.mainloop()
```

## 8. CTkInputDialog

```python
import customtkinter

app = customtkinter.CTk()
app.geometry("400x300")

def button_click_event():
    dialog = customtkinter.CTkInputDialog(text="Nhập số:", title="Test")
    result = dialog.get_input()
    print("Kết quả:", result)

button = customtkinter.CTkButton(app, text="Mở Dialog", command=button_click_event)
button.pack(padx=20, pady=20)

app.mainloop()
```

## 9. Menu – tkinter.Menu (built-in)

CustomTkinter không có CTkMenu. Dùng `tkinter.Menu` (native) – gọi `config(menu=...)` trên CTk:

```python
import customtkinter
import tkinter as tk

app = customtkinter.CTk()
app.geometry("500x400")

menubar = tk.Menu(app)
app.configure(menu=menubar)

file_menu = tk.Menu(menubar, tearoff=0)
menubar.add_cascade(label="File", menu=file_menu)
file_menu.add_command(label="Mở", command=lambda: print("Mở"))
file_menu.add_command(label="Lưu", command=lambda: print("Lưu"))
file_menu.add_separator()
file_menu.add_command(label="Thoát", command=app.quit)

edit_menu = tk.Menu(menubar, tearoff=0)
menubar.add_cascade(label="Edit", menu=edit_menu)
edit_menu.add_command(label="Sao chép", command=lambda: print("Sao chép"))
edit_menu.add_command(label="Dán", command=lambda: print("Dán"))

label = customtkinter.CTkLabel(app, text="Menu bar phía trên")
label.pack(padx=20, pady=20)

app.mainloop()
```

## 10. Menu – CTkMenuBarPlus (thư viện bên thứ 3)

Menu bar hiện đại, khớp giao diện CustomTkinter. Cài: `pip install CTkMenuBarPlus`

```python
from CTkMenuBarPlus import CTkMenuBar, CustomDropdownMenu
import customtkinter

app = customtkinter.CTk()
app.geometry("500x400")

menu_bar = CTkMenuBar(app)
file_button = menu_bar.add_cascade("File")
edit_button = menu_bar.add_cascade("Edit")

file_dropdown = CustomDropdownMenu(widget=file_button)
file_dropdown.add_option(option="Mở", command=lambda: print("Mở"), accelerator="Ctrl+O")
file_dropdown.add_option(option="Lưu", command=lambda: print("Lưu"), accelerator="Ctrl+S")
file_dropdown.add_separator()
file_dropdown.add_option(option="Thoát", command=app.quit)

edit_dropdown = CustomDropdownMenu(widget=edit_button)
edit_dropdown.add_option(option="Sao chép", command=lambda: print("Sao chép"), accelerator="Ctrl+C")
edit_dropdown.add_option(option="Dán", command=lambda: print("Dán"), accelerator="Ctrl+V")

label = customtkinter.CTkLabel(app, text="CTkMenuBarPlus – menu hiện đại")
label.pack(padx=20, pady=20)

app.mainloop()
```

## 11. Candlestick chart – matplotlib + mplfinance

Nhúng biểu đồ nến vào CTkFrame. Cài: `pip install matplotlib mplfinance pandas`

```python
import customtkinter
import numpy as np
import pandas as pd
import mplfinance as mpf
from matplotlib.backends.backend_tkagg import FigureCanvasTkAgg

app = customtkinter.CTk()
app.geometry("800x600")
app.grid_rowconfigure(0, weight=1)
app.grid_columnconfigure(0, weight=1)

# Dữ liệu mẫu OHLCV (Open, High, Low, Close, Volume)
dates = pd.date_range("2024-01-01", periods=30, freq="D")
np.random.seed(42)
close = 100 + np.cumsum(np.random.randn(30) * 2)
high = close + np.abs(np.random.randn(30) * 1.5)
low = close - np.abs(np.random.randn(30) * 1.5)
open_ = np.roll(close, 1)
open_[0] = 100
volume = np.random.randint(1000, 5000, 30)
df = pd.DataFrame({"Open": open_, "High": high, "Low": low, "Close": close, "Volume": volume}, index=dates)
df.index.name = "Date"

frame = customtkinter.CTkFrame(app, fg_color="transparent")
frame.grid(row=0, column=0, sticky="nsew", padx=10, pady=10)
frame.grid_rowconfigure(0, weight=1)
frame.grid_columnconfigure(0, weight=1)

fig, axlist = mpf.plot(df, type="candle", volume=True, style="charles", returnfig=True, figsize=(8, 5))
canvas = FigureCanvasTkAgg(fig, master=frame)
canvas.draw()
canvas.get_tk_widget().grid(row=0, column=0, sticky="nsew")

app.mainloop()
```

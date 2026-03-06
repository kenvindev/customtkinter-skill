# CustomTkinter – Tài liệu tham khảo API

## Windows

### CTk

Cửa sổ chính. Chỉ một instance, gọi `.mainloop()` một lần.

| Tham số | Mô tả |
|---------|-------|
| fg_color | Màu nền: tuple (light, dark) hoặc single color |

**Phương thức**: `.configure()`, `.cget()`, `.title(string)`, `.geometry("WxH" hoặc "WxH+X+Y")`, `.minsize(w,h)`, `.maxsize(w,h)`, `.resizable(w,h)`, `.after(ms, command)`, `.withdraw()`, `.deiconify()`, `.iconify()`, `.state("normal"|"iconic"|"withdrawn"|"zoomed")`

### CTkToplevel

Cửa sổ phụ. Không gọi mainloop. Luôn kiểm tra `winfo_exists()` trước khi tạo mới để tránh mở trùng.

### CTkInputDialog

Dialog nhập chuỗi/số. `.get_input()` – blocking, trả về giá trị nhập hoặc None khi Cancel.

---

## Widgets

| Widget | Mục đích | Tham số/Method quan trọng |
|--------|----------|---------------------------|
| CTkButton | Nút bấm | command, text, state, image, compound, anchor |
| CTkLabel | Hiển thị text | text, fg_color="transparent", textvariable |
| CTkEntry | Nhập text 1 dòng | placeholder_text, get(), insert(), delete(), state |
| CTkFrame | Container | width, height, fg_color, border_width |
| CTkCheckBox | Checkbox | variable, onvalue, offvalue, command; select(), deselect(), toggle() |
| CTkSwitch | Toggle on/off | variable, onvalue, offvalue; select(), deselect(), toggle() |
| CTkRadioButton | Radio | variable, value; select(), deselect(), invoke() |
| CTkComboBox | Dropdown có thể gõ | values, command, variable; set(), get(); state="readonly" |
| CTkOptionMenu | Dropdown chỉ chọn | values, command, variable; set(), get() |
| CTkSlider | Thanh trượt số | from_, to, command(value), variable; set(), get() |
| CTkProgressBar | Thanh tiến trình | set(0-1), mode="determinate"/"indeterminate", start(), stop(), step() |
| CTkScrollableFrame | Frame cuộn | orientation="vertical"/"horizontal", label_text |
| CTkScrollbar | Thanh cuộn ngoài | command=widget.yview; widget.configure(yscrollcommand=scrollbar.set) |
| CTkSegmentedButton | Nút phân đoạn | values, command; set(), get(), insert(), move(), delete() |
| CTkTabview | Tab | add(name), tab(name), set(name), get(); tab là CTkFrame |
| CTkTextbox | Text nhiều dòng | insert("0.0", text), get(), delete(), wrap="char"/"word"/"none" |

**Chung**: Mọi widget có `.configure()`, `.cget()`. master: root, Frame, CTkFrame.

---

## CTkImage (Utility)

Không phải widget. Dùng với CTkLabel, CTkButton qua tham số `image`.

```python
from PIL import Image
img = customtkinter.CTkImage(light_image=Image.open("light.png"), dark_image=Image.open("dark.png"), size=(30, 30))
label = customtkinter.CTkLabel(app, image=img, text="")
```

Chỉ cần `light_image` hoặc `dark_image` nếu dùng chung cho cả hai mode.

---

## Appearance & Themes

### set_appearance_mode(mode)

- `"system"` – theo OS (mặc định; Linux hiện tại mặc định "light")
- `"dark"`
- `"light"`

### set_default_color_theme(theme)

- `"blue"` (mặc định), `"green"`, `"dark-blue"`
- Hoặc đường dẫn: `"path/to/custom_theme.json"`

Gọi **trước** khi tạo CTk().

### Định dạng màu

- Tên: `"red"`
- Hex: `"#FF0000"`
- Tuple: `("light_color", "dark_color")` – chọn theo appearance mode

---

## Menu

CustomTkinter không có CTkMenu built-in. Hai lựa chọn:

- **tkinter.Menu** (built-in): `menubar = tk.Menu(app)` rồi `app.configure(menu=menubar)`. Không khớp giao diện CTk.
- **CTkMenuBarPlus** (`pip install CTkMenuBarPlus`): Menu bar hiện đại, khớp theme. Dùng `CTkMenuBar`, `CustomDropdownMenu`, `add_cascade`, `add_option`.

## Nhúng biểu đồ (matplotlib)

Dùng `FigureCanvasTkAgg(fig, master=ctk_frame)` từ `matplotlib.backends.backend_tkagg`. Với candlestick: `mplfinance.plot(..., returnfig=True)` trả về `(fig, axlist)`. Cài: `pip install matplotlib mplfinance pandas`.

---

## Packaging (PyInstaller)

- **Bắt buộc** `--onedir` – không dùng `--onefile` (customtkinter có file .json, .otf).
- Thêm thư mục customtkinter: `--add-data "<path>/customtkinter;customtkinter/"`

Tìm path: `pip show customtkinter` → Location.

Ví dụ:

```
pyinstaller --noconfirm --onedir --windowed --add-data "C:/Users/.../site-packages/customtkinter;customtkinter/" script.py
```

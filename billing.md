# Medical Billing Desk — Small-Block Video Tutorial Guide

This guide breaks the entire `medical_billing_pro.py` project into **24 small, bite-sized code blocks**.
Each block is meant for **live side-by-side coding on video**: type a small piece of code, save `medical_billing_pro.py`, run `python medical_billing_pro.py`, and immediately show the output on screen before moving to the next block.

## Start Here: How to Use This Guide

There are two ways to follow along:

- **Building the app from an empty file:** follow Blocks 1–24 in order. Each block says where to add code and what to run.
- **Changing an app that already works:** use the maps below to find the right section or function. Change the existing code there; do not paste a second copy of a class or function.

The finished program is one file, `medical_billing_pro.py`. Read it from top to bottom in this order:

| File section | What belongs there |
| --- | --- |
| Imports, settings, colors, fonts | Python imports and values you may customize, such as clinic name, currency, and low-stock threshold |
| `Database` | SQLite table setup, starter items, and shared database queries |
| Receipt helpers | `invoice_data`, `slip_lines`, `slip_text`, `slip_widget`, `paint_slip`, and `TornEdge` |
| Styles and UI helpers | `setup_styles`, `card`, `lab_stack`, `make_tree`, and `fill_tree` |
| Page base and navigation | `Page` and `NavItem`, shared by the screens |
| Screen classes | `DashboardPage`, `BillingPage`, `PatientsPage`, `ItemsPage`, and `InvoicesPage` |
| `App` | Creates the database, builds the screens and sidebar, switches screens, and displays messages |
| Main guard | `if __name__ == "__main__":` starts the app |

### Find the Right Place to Make a Change

| If you want to change… | Edit this location |
| --- | --- |
| Clinic name, address, phone, currency, categories, or stock warning level | The constants near the top of the file |
| Fonts or currency formatting | `init_fonts()` or `money()` near the top |
| Database tables or starter catalog items | `Database.__init__()`; database query helpers stay inside `Database` |
| Receipt content or line order | `slip_lines()`; the receipt's plain-text layout is produced by `slip_text()` |
| Receipt appearance or popup buttons | `slip_widget()`, `paint_slip()`, `TornEdge`, or `show_invoice_window()` |
| Shared button, entry, table, or card appearance | `setup_styles()` or the UI helper named for that widget |
| A screen's layout | That screen class's `__init__()` |
| A screen's table contents or refreshed totals | That screen class's `refresh()` |
| Patient validation, saving, editing, or deletion | `PatientsPage.save()`, `on_select()`, `clear()`, or `delete()` |
| Service/medicine validation, saving, or deletion | `ItemsPage.save()`, `on_select()`, `clear()`, or `delete()` |
| Bill quantity checks or adding/removing cart items | `BillingPage.add_item()` or `remove_item()` |
| Discount, tax, or total calculation | `BillingPage.calc()` |
| Draft receipt details | `BillingPage.draft()` |
| Saving an invoice or deducting medicine stock | `BillingPage.save()` |
| Invoice search, payment status, or invoice deletion/restocking | `InvoicesPage.refresh()`, `mark_paid()`, or `delete()` |
| Dashboard greeting, chart, latest invoices, or stock alerts | `DashboardPage.refresh()`; chart drawing is in `draw_chart()` |
| Sidebar destinations or screen switching | Page registration and `show()` in `App` |
| A message shown to the user | `App.toast()`; call it from the relevant page method |

### Exact Placement Rules

- **Top-level functions and constants** have no indentation and go outside every class. Keep constants with the other settings; keep shared helpers beside their related helpers.
- **Screen-specific behavior** is a method inside its screen class, indented one level under `class ...:`. Put it alongside related methods and before the next top-level class or section.
- **Widget construction** belongs in that screen's `__init__()`. **Loading or updating displayed data** belongs in its `refresh()`.
- **Shared database operations** belong in `Database`. **Screen actions** call the database and then refresh the UI as needed.
- When a requested method already exists, edit its body rather than adding another method with the same name. In Python, a later method with the same name replaces the earlier one.
- Keep the order of the 24 tutorial blocks when building from scratch. Some later blocks extend a class or replace temporary page registration; follow their placement notes rather than appending code at the very bottom of the file.

### What Happens When the App Runs

1. Python loads the imports, constants, helpers, and class definitions from top to bottom. This defines the app; it does not yet show a window.
2. The main guard runs `App().mainloop()`. `App.__init__()` configures the window, opens `medical_billing.db`, creates the screens, refreshes their data, and opens the dashboard.
3. Clicking a sidebar item calls `App.show(key)`, which displays that page and calls its `refresh()` method.
4. A page action (for example, saving a patient or invoice) validates its input, writes to SQLite, refreshes the relevant screens, and shows a toast message.
5. Saving a bill writes the invoice and its line items, deducts medicine stock, refreshes the screens, and opens the receipt window. Deleting an invoice restores its medicine stock.

`medical_billing.db` is a relative path: it is created or opened in the folder from which you run `python medical_billing_pro.py`. Back up this file before testing changes that add, remove, or alter database data.

---

## Quick Index (24 Micro-Steps)

- **Window & Shell (Blocks 1–7):** Minimal `Tk` window → Settings & Colors → Fonts → Sidebar Frame → Medical Cross Logo → Navigation Buttons → `Page` Base & Toast
- **Styles, Helpers & Database (Blocks 8–10):** `ttk` Theme Styles → UI Helpers (`card`, `lab_stack`, `make_tree`) → SQLite `Database` & Seed Data
- **Patients Screen (Blocks 11–12):** Search & Table → Add/Edit/Delete Form
- **Services & Medicines Screen (Blocks 13–14):** Catalog Table & Category Filter → Add/Edit/Delete Form & Low-Stock Highlight
- **Receipt Slip Engine (Blocks 15–16):** Slip Renderer & `TornEdge` Canvas → Popup Window & Text/Clipboard Export
- **New Bill Screen (Blocks 17–19):** Patient/Item Pickers & Cart → Payment Options & Live Slip Preview → Save Invoice & Stock Deduction
- **Invoices History Screen (Blocks 20–21):** Search, Summary Chips & Table → Open, Mark Paid & Delete (Restock)
- **Dashboard Screen (Blocks 22–24):** Greeting, Hero Card & 7-Day Bar Chart → KPI Tiles → Latest Invoices & Low-Stock Alerts

---

## Block 1: Import Tkinter & Create the Main Window

Start with an empty `medical_billing_pro.py`. Just import `tkinter` and launch the empty `App` window.

```python
import tkinter as tk


class App(tk.Tk):
    def __init__(self):
        super().__init__()


if __name__ == "__main__":
    App().mainloop()
```

**Run & Check Output:**
`python medical_billing_pro.py` → A small blank default window opens.

---

## Block 2: Settings, Color Palette & Window Geometry

Add the clinic configuration constants, the color palette, and configure the window title, size (`1240x780`), minimum size, and background color.

### 2A. Add below `import tkinter as tk`:

```python
# --------------------------------------------------------------------------
# Settings you will most likely want to change
# --------------------------------------------------------------------------
DB_FILE = "medical_billing.db"
CLINIC_NAME = "City Care Clinic"
CLINIC_ADDRESS = "12, Main Road, Salem - 636001"
CLINIC_PHONE = "Ph: 0427-0000000"
CURRENCY = "Rs."
CATEGORIES = ["Consultation", "Medicine", "Lab Test", "Procedure", "Other"]
LOW_STOCK = 20
SLIP_W = 44  # characters per line on the receipt

# --------------------------------------------------------------------------
# Palette
# --------------------------------------------------------------------------
SIDEBAR = "#0E3B43"      # deep petrol
SIDEBAR_HI = "#165059"
SIDEBAR_TXT = "#B9D3D2"
MINT = "#8FE0C8"
CORAL = "#EE5F3A"        # the medical cross
BG = "#EDF2F0"           # cool paper grey
CARD = "#FFFFFF"
BORDER = "#D5DFDC"
TEXT = "#183033"
MUTED = "#68807F"
PRIMARY = "#0E7C86"
PRIMARY_D = "#0A636B"
AMBER, AMBER_BG = "#B76E00", "#FFF1D6"
GREEN, GREEN_BG = "#1C8A5A", "#DDF3E7"
DANGER = "#B3374A"
PAPER = "#FEFEFC"
ZEBRA = "#F6F9F8"
```

### 2B. Update `App.__init__`:

```python
class App(tk.Tk):
    def __init__(self):
        super().__init__()
        self.title(f"{CLINIC_NAME} - Billing desk")
        self.geometry("1240x780")
        self.minsize(1080, 680)
        self.configure(bg=BG)
```

**Run & Check Output:**
`python medical_billing_pro.py` → A `1240x780` window opens with title **`City Care Clinic - Billing desk`** and a cool paper-grey (`#EDF2F0`) background.

---

## Block 3: Cross-Platform Fonts & Currency Formatter

Update your Tkinter import to pull `font as tkfont`, add the `Fonts` helper + `money()`, and call `init_fonts()` inside `App.__init__`.

### 3A. Update line 1:

```python
import tkinter as tk
from tkinter import ttk, messagebox, filedialog, font as tkfont
```

### 3B. Add below the Palette section:

```python
class Fonts:
    ui, serif, mono = "Helvetica", "Times", "Courier"


def init_fonts():
    fams = set(tkfont.families())

    def pick(options, fallback):
        return next((o for o in options if o in fams), fallback)

    Fonts.ui = pick(["Segoe UI", "SF Pro Text", "Helvetica Neue", "Ubuntu", "Noto Sans", "DejaVu Sans"], "Helvetica")
    Fonts.serif = pick(["Georgia", "Cambria", "Palatino", "Noto Serif", "DejaVu Serif"], "Times")
    Fonts.mono = pick(["Consolas", "Menlo", "DejaVu Sans Mono", "Liberation Mono", "Courier New"], "Courier")


def F(size, weight="normal"):
    return (Fonts.ui, size, weight)


def FS(size, weight="normal"):
    return (Fonts.serif, size, weight)


def FM(size, weight="normal"):
    return (Fonts.mono, size, weight)


def money(v):
    return f"{CURRENCY} {v:,.2f}"
```

### 3C. Call `init_fonts()` at the start of `App.__init__`:

```python
        super().__init__()
        init_fonts()
```

**Run & Check Output:**
`python medical_billing_pro.py` → Window runs cleanly with OS-appropriate UI, serif, and monospace fonts ready.

---

## Block 4: Left Sidebar Frame & Right Content Area

Split the window into a fixed-width (`232px`) petrol sidebar on the left and a flexible content container on the right.

Add at the bottom of `App.__init__`:

```python
        side = tk.Frame(self, bg=SIDEBAR, width=232)
        side.pack(side="left", fill="y")
        side.pack_propagate(False)

        self.content = tk.Frame(self, bg=BG)
        self.content.pack(side="right", fill="both", expand=True)
```

**Run & Check Output:**
`python medical_billing_pro.py` → You now see the deep petrol (`#0E3B43`) sidebar panel on the left and the light workspace area on the right.

---

## Block 5: Brand Header, Coral Medical Cross Logo & Footer

Draw the coral medical cross on a `42x42` `Canvas`, add the clinic name and `"Billing desk"` label, and pin the footer note to the bottom of the sidebar.

Add right after `side.pack_propagate(False)` (before `self.content`):

```python
        brand = tk.Frame(side, bg=SIDEBAR)
        brand.pack(fill="x", padx=20, pady=(26, 28))
        logo = tk.Canvas(brand, width=42, height=42, bg=SIDEBAR, highlightthickness=0)
        logo.create_rectangle(0, 0, 42, 42, fill=CORAL, outline="")
        logo.create_rectangle(17, 8, 25, 34, fill="white", outline="")
        logo.create_rectangle(8, 17, 34, 25, fill="white", outline="")
        logo.pack(side="left")
        names = tk.Frame(brand, bg=SIDEBAR)
        names.pack(side="left", padx=12)
        tk.Label(names, text=CLINIC_NAME, font=FS(13, "bold"), fg="white", bg=SIDEBAR,
                 wraplength=140, justify="left").pack(anchor="w")
        tk.Label(names, text="Billing desk", font=F(9), fg=SIDEBAR_TXT, bg=SIDEBAR).pack(anchor="w")
```

And add the footer right after `self.content.pack(...)`:

```python
        tk.Label(side, text="Data is saved on this computer\nin medical_billing.db", font=F(8), fg="#7FA3A5",
                 bg=SIDEBAR, justify="left").pack(side="bottom", anchor="w", padx=20, pady=18)
```

**Run & Check Output:**
`python medical_billing_pro.py` → The coral medical cross icon, **`City Care Clinic`**, **`Billing desk`**, and bottom database note appear on the sidebar.

---

## Block 6: Clickable Navigation Buttons (`NavItem`)

Create the custom `NavItem` widget with hover highlight and a mint active indicator bar, and attach the 5 menu items to the sidebar.

### 6A. Add `NavItem` right above `class App(tk.Tk):`:

```python
class NavItem(tk.Frame):
    def __init__(self, master, text, command):
        super().__init__(master, bg=SIDEBAR, cursor="hand2")
        self.active = False
        self.bar = tk.Frame(self, width=4, bg=SIDEBAR)
        self.bar.pack(side="left", fill="y")
        self.lbl = tk.Label(self, text=text, font=F(11), fg=SIDEBAR_TXT, bg=SIDEBAR,
                            anchor="w", padx=18, pady=11)
        self.lbl.pack(side="left", fill="x", expand=True)
        for w in (self, self.bar, self.lbl):
            w.bind("<Button-1>", lambda e: command())
            w.bind("<Enter>", lambda e: self.paint(True))
            w.bind("<Leave>", lambda e: self.paint(False))

    def set_active(self, active):
        self.active = active
        self.paint(False)

    def paint(self, hover):
        bg = SIDEBAR_HI if (self.active or hover) else SIDEBAR
        self.configure(bg=bg)
        self.bar.configure(bg=MINT if self.active else bg)
        self.lbl.configure(bg=bg, fg="white" if self.active else SIDEBAR_TXT,
                           font=F(11, "bold" if self.active else "normal"))
```

### 6B. Add the 5 nav items in `App.__init__` and a temporary `show(key)` method:

```python
        self.nav, self.current = {}, None
        for key, label in (("dashboard", "Dashboard"), ("bill", "New bill"),
                           ("patients", "Patients"), ("items", "Services and medicines"),
                           ("invoices", "Invoices")):
            item = NavItem(side, label, lambda k=key: self.show(k))
            item.pack(fill="x")
            self.nav[key] = item
        self.show("dashboard")
```

Add inside `App`:

```python
    def show(self, key):
        if self.current:
            self.nav[self.current].set_active(False)
        self.current = key
        self.nav[key].set_active(True)
```

**Run & Check Output:**
`python medical_billing_pro.py` → All 5 sidebar tabs appear. Hovering lights up the row, and clicking switches the mint active bar between tabs.

---

## Block 7: `Page` Base Class, Page Switching & `toast()` Banner

Create the `Page` base class (header title, subtitle, right-side action slot, body container) and wire `self.pages` + `toast()` in `App`.

### 7A. Add `Page` right above `class NavItem`:

```python
# --------------------------------------------------------------------------
# Page base + sidebar
# --------------------------------------------------------------------------
class Page(tk.Frame):
    def __init__(self, master, app, title, subtitle=""):
        super().__init__(master, bg=BG)
        self.app, self.db = app, getattr(app, "db", None)
        head = tk.Frame(self, bg=BG)
        head.pack(fill="x", padx=32, pady=(26, 16))
        left = tk.Frame(head, bg=BG)
        left.pack(side="left")
        self.title_lbl = tk.Label(left, text=title, font=FS(22, "bold"), bg=BG, fg=TEXT)
        self.title_lbl.pack(anchor="w")
        self.sub_lbl = tk.Label(left, text=subtitle, font=F(10), bg=BG, fg=MUTED)
        self.sub_lbl.pack(anchor="w", pady=(2, 0))
        self.actions = tk.Frame(head, bg=BG)
        self.actions.pack(side="right")
        self.body = tk.Frame(self, bg=BG)
        self.body.pack(fill="both", expand=True, padx=32, pady=(0, 26))

    def refresh(self):
        pass
```

### 7B. Update `App.__init__`, `show()`, and add `toast()`:

Replace the nav setup in `App.__init__` with:

```python
        self.pages, self.nav, self.current = {}, {}, None
        for key, label in (("dashboard", "Dashboard"), ("bill", "New bill"),
                           ("patients", "Patients"), ("items", "Services and medicines"),
                           ("invoices", "Invoices")):
            self.pages[key] = Page(self.content, self, label, f"{label} screen")
            item = NavItem(side, label, lambda k=key: self.show(k))
            item.pack(fill="x")
            self.nav[key] = item

        self.toast_lbl = tk.Label(self.content, font=F(10, "bold"), padx=16, pady=10)
        self._toast_job = None
        self.show("dashboard")
```

Update `show()` and add `toast()` in `App`:

```python
    def show(self, key):
        if self.current:
            self.pages[self.current].pack_forget()
            self.nav[self.current].set_active(False)
        self.current = key
        self.pages[key].pack(fill="both", expand=True)
        self.pages[key].refresh()
        self.nav[key].set_active(True)

    def toast(self, text, kind="ok"):
        bg = {"ok": GREEN, "warn": AMBER, "error": DANGER}[kind]
        self.toast_lbl.config(text=text, bg=bg, fg="white")
        self.toast_lbl.place(relx=1.0, rely=1.0, x=-28, y=-24, anchor="se")
        self.toast_lbl.lift()
        if self._toast_job:
            self.after_cancel(self._toast_job)
        self._toast_job = self.after(3000, self.toast_lbl.place_forget)
```

**Run & Check Output:**
`python medical_billing_pro.py` → Clicking each sidebar tab swaps the serif page heading and subtitle on the right.

---

## Block 8: `ttk` Theme Styling (`setup_styles`)

Configure flat modern `Primary`, `Ghost`, and `Danger` buttons, clean focus borders on inputs/dropdowns, and a styled `Treeview` + scrollbar.

### 8A. Add `setup_styles(root)` just above `# Page base + sidebar`:

```python
# --------------------------------------------------------------------------
# Styling
# --------------------------------------------------------------------------
def setup_styles(root):
    s = ttk.Style(root)
    s.theme_use("clam")
    root.option_add("*TCombobox*Listbox.font", (Fonts.ui, 10))
    root.option_add("*TCombobox*Listbox.background", "white")
    root.option_add("*TCombobox*Listbox.foreground", TEXT)
    root.option_add("*TCombobox*Listbox.selectBackground", PRIMARY)
    root.option_add("*TCombobox*Listbox.selectForeground", "white")
    s.configure(".", font=(Fonts.ui, 10))

    base = dict(relief="flat", borderwidth=1, padding=(16, 8), font=F(10, "bold"))

    def button(name, bg, fg, border, hover_bg):
        s.configure(name, background=bg, foreground=fg, bordercolor=border,
                    lightcolor=border, darkcolor=border, **base)
        s.map(name, background=[("active", hover_bg), ("disabled", "#E3EAE8")],
              foreground=[("disabled", "#9FB0AD")])

    button("Primary.TButton", PRIMARY, "white", PRIMARY, PRIMARY_D)
    button("Ghost.TButton", CARD, PRIMARY, BORDER, "#EEF5F4")
    button("Danger.TButton", CARD, DANGER, BORDER, "#FBEDEF")

    focus = [("focus", PRIMARY)]
    s.configure("App.TEntry", fieldbackground="white", foreground=TEXT, padding=(8, 7),
                bordercolor=BORDER, lightcolor=BORDER, darkcolor=BORDER, insertcolor=TEXT)
    s.map("App.TEntry", bordercolor=focus, lightcolor=focus, darkcolor=focus)
    s.configure("App.TCombobox", fieldbackground="white", background="white", foreground=TEXT,
                arrowcolor=MUTED, padding=(8, 7), bordercolor=BORDER, lightcolor=BORDER, darkcolor=BORDER)
    s.map("App.TCombobox", fieldbackground=[("readonly", "white")],
          selectbackground=[("readonly", "white")], selectforeground=[("readonly", TEXT)],
          bordercolor=focus, lightcolor=focus, darkcolor=focus)

    s.configure("App.Treeview", background="white", fieldbackground="white", foreground=TEXT,
                rowheight=34, borderwidth=0, font=F(10))
    s.layout("App.Treeview", [("Treeview.treearea", {"sticky": "nswe"})])
    s.configure("App.Treeview.Heading", background="#E7EEEC", foreground=MUTED, relief="flat",
                font=F(9, "bold"), padding=(10, 9))
    s.map("App.Treeview.Heading", background=[("active", "#E7EEEC")])
    s.map("App.Treeview", background=[("selected", "#CFE8E5")], foreground=[("selected", TEXT)])

    s.layout("App.Vertical.TScrollbar", [("Vertical.Scrollbar.trough", {
        "sticky": "ns", "children": [("Vertical.Scrollbar.thumb", {"expand": "1", "sticky": "nswe"})]})])
    s.configure("App.Vertical.TScrollbar", background=BORDER, troughcolor=CARD, bordercolor=CARD,
                lightcolor=BORDER, darkcolor=BORDER, width=10)
```

### 8B. Call `setup_styles(self)` in `App.__init__` right after `self.configure(bg=BG)`:

```python
        self.configure(bg=BG)
        setup_styles(self)
```

**Run & Check Output:**
`python medical_billing_pro.py` → App runs cleanly with `clam` theme and custom `App.*` widget styles active.

---

## Block 9: Reusable UI Helpers (`card`, `lab_stack`, `make_tree`, `fill_tree`)

Add the 4 small helper functions used across all pages so we never repeat boilerplate card/label/table code.

Add right below `setup_styles`:

```python
def card(parent, **kw):
    return tk.Frame(parent, bg=CARD, highlightthickness=1, highlightbackground=BORDER, **kw)


def lab_stack(parent, text, factory, bg=CARD):
    f = tk.Frame(parent, bg=bg)
    tk.Label(f, text=text, font=F(9), fg=MUTED, bg=bg).pack(anchor="w", pady=(0, 3))
    w = factory(f)
    w.pack(fill="x")
    return f, w


def make_tree(parent, spec, **kw):
    frame = tk.Frame(parent, bg=CARD)
    tree = ttk.Treeview(frame, columns=[c[0] for c in spec], show="headings",
                        style="App.Treeview", selectmode="browse", **kw)
    for cid, head, width, anchor in spec:
        tree.heading(cid, text=head, anchor=anchor)
        tree.column(cid, width=width, minwidth=40, anchor=anchor)
    sb = ttk.Scrollbar(frame, orient="vertical", style="App.Vertical.TScrollbar", command=tree.yview)
    tree.configure(yscrollcommand=sb.set)
    tree.pack(side="left", fill="both", expand=True)
    sb.pack(side="right", fill="y")
    tree.tag_configure("odd", background=ZEBRA)
    tree.tag_configure("pending", foreground=AMBER)
    tree.tag_configure("low", foreground=AMBER)
    return frame, tree


def fill_tree(tree, rows):
    tree.delete(*tree.get_children())
    for i, (iid, vals, tags) in enumerate(rows):
        tree.insert("", "end", iid=str(iid), values=vals, tags=tuple(tags) + (("odd",) if i % 2 else ()))
```

**Run & Check Output:**
`python medical_billing_pro.py` → Launches with zero errors; ready for the database and pages.

---

## Block 10: SQLite `Database` Class & Seed Data

Add `sqlite3`, create the 4 tables (`patients`, `items`, `invoices`, `invoice_items`), seed 8 clinic services/medicines if `items` is empty, and connect `self.db` inside `App`.

### 10A. Add at the very top of the file:

```python
import sqlite3
```

### 10B. Add `Database` right after `money(v)`:

```python
# --------------------------------------------------------------------------
# Database
# --------------------------------------------------------------------------
class Database:
    def __init__(self, path=DB_FILE):
        self.conn = sqlite3.connect(path)
        self.conn.row_factory = sqlite3.Row
        self.conn.execute("PRAGMA foreign_keys = ON")
        self.conn.executescript(
            """
            CREATE TABLE IF NOT EXISTS patients (
                id INTEGER PRIMARY KEY AUTOINCREMENT, name TEXT NOT NULL,
                age INTEGER, gender TEXT, phone TEXT, address TEXT);
            CREATE TABLE IF NOT EXISTS items (
                id INTEGER PRIMARY KEY AUTOINCREMENT, name TEXT NOT NULL,
                category TEXT NOT NULL, price REAL NOT NULL, stock INTEGER DEFAULT 0);
            CREATE TABLE IF NOT EXISTS invoices (
                id INTEGER PRIMARY KEY AUTOINCREMENT, invoice_no TEXT,
                patient_id INTEGER NOT NULL, date TEXT NOT NULL, subtotal REAL,
                discount REAL, tax REAL, total REAL, payment_mode TEXT, status TEXT,
                FOREIGN KEY (patient_id) REFERENCES patients(id));
            CREATE TABLE IF NOT EXISTS invoice_items (
                id INTEGER PRIMARY KEY AUTOINCREMENT, invoice_id INTEGER NOT NULL,
                item_id INTEGER, name TEXT, category TEXT, qty INTEGER,
                price REAL, amount REAL,
                FOREIGN KEY (invoice_id) REFERENCES invoices(id) ON DELETE CASCADE);
            """
        )
        self.conn.commit()
        if self.query("SELECT COUNT(*) AS c FROM items")[0]["c"] == 0:
            self.conn.executemany(
                "INSERT INTO items (name, category, price, stock) VALUES (?,?,?,?)",
                [("General Consultation", "Consultation", 300, 0),
                 ("Specialist Consultation", "Consultation", 600, 0),
                 ("Paracetamol 500mg (strip)", "Medicine", 30, 200),
                 ("Amoxicillin 500mg (strip)", "Medicine", 85, 100),
                 ("Complete Blood Count", "Lab Test", 350, 0),
                 ("Blood Sugar (Fasting)", "Lab Test", 120, 0),
                 ("ECG", "Procedure", 250, 0),
                 ("Dressing", "Procedure", 150, 0)])
            self.conn.commit()

    def query(self, sql, params=()):
        return self.conn.execute(sql, params).fetchall()

    def execute(self, sql, params=()):
        cur = self.conn.execute(sql, params)
        self.conn.commit()
        return cur.lastrowid

    def paid_on(self, day):
        r = self.query("SELECT COALESCE(SUM(total),0) AS s, COUNT(*) AS c FROM invoices "
                       "WHERE status='Paid' AND date LIKE ?", (day + "%",))[0]
        return r["s"], r["c"]

    def pending_total(self):
        return self.query("SELECT COALESCE(SUM(total),0) AS s FROM invoices WHERE status='Pending'")[0]["s"]
```

### 10C. Wire `self.db` and `refresh_all()` in `App` (and simplify `Page.__init__` to `self.db = app.db`):

In `App.__init__`:

```python
        init_fonts()
        self.db = Database()
```

And right before `self.show("dashboard")`:

```python
        self.refresh_all()
        self.show("dashboard")
```

Add `refresh_all` inside `App`:

```python
    def refresh_all(self):
        for p in self.pages.values():
            p.refresh()
```

**Run & Check Output:**
`python medical_billing_pro.py` → `medical_billing.db` appears in your folder with all 4 tables and 8 seeded clinic items.

---

## Block 11: Patients Page (Part 1 — Search Box & Table)

Build the left half of `PatientsPage` first so you can immediately see the styled card, search entry, and table headers on screen.

### 11A. Add `PatientsPage` right above `# App shell`:

```python
# --------------------------------------------------------------------------
# Patients
# --------------------------------------------------------------------------
class PatientsPage(Page):
    def __init__(self, master, app):
        super().__init__(master, app, "Patients", "Everyone registered at the clinic. Select a row to edit it.")
        self.selected = None
        self.search = tk.StringVar()

        b = self.body
        b.columnconfigure(0, weight=1)
        b.columnconfigure(1, minsize=340)
        b.rowconfigure(0, weight=1)
        left = card(b)
        left.grid(row=0, column=0, sticky="nsew", padx=(0, 20))
        f, _ = lab_stack(left, "Search by name or phone",
                         lambda p: ttk.Entry(p, textvariable=self.search, style="App.TEntry"))
        f.pack(fill="x", padx=18, pady=16)
        fr, self.tree = make_tree(left, [("name", "Name", 200, "w"), ("age", "Age", 50, "center"),
                                         ("gender", "Gender", 80, "w"), ("phone", "Phone", 120, "w"),
                                         ("address", "Address", 220, "w")])
        fr.pack(fill="both", expand=True)
        self.search.trace_add("write", lambda *a: self.refresh())

    def refresh(self):
        q = f"%{self.search.get().strip()}%"
        rows = self.db.query("SELECT * FROM patients WHERE name LIKE ? OR phone LIKE ? ORDER BY name", (q, q))
        fill_tree(self.tree, [(r["id"], (r["name"], r["age"] or "", r["gender"] or "", r["phone"] or "",
                                         r["address"] or ""), []) for r in rows])
```

### 11B. Register `PatientsPage` in `App.__init__`:

```python
        page_classes = {"patients": PatientsPage}
        for key, label in (("dashboard", "Dashboard"), ("bill", "New bill"),
                           ("patients", "Patients"), ("items", "Services and medicines"),
                           ("invoices", "Invoices")):
            cls = page_classes.get(key)
            self.pages[key] = cls(self.content, self) if cls else Page(self.content, self, label, f"{label} screen")
            item = NavItem(side, label, lambda k=key: self.show(k))
            item.pack(fill="x")
            self.nav[key] = item
```

**Run & Check Output:**
`python medical_billing_pro.py` → Click **Patients** in the sidebar to see the white card, search bar, and table columns.

---

## Block 12: Patients Page (Part 2 — Form, Save, Edit & Delete)

Add the right-hand form card, header **"Add patient"** button, row selection, validation, and delete protection.

### 12A. Add `self.v` and the `"Add patient"` button in `PatientsPage.__init__` (right after `self.search = tk.StringVar()`):

```python
        self.v = {k: tk.StringVar() for k in ("name", "age", "gender", "phone", "address")}
        ttk.Button(self.actions, text="Add patient", style="Primary.TButton", command=self.clear).pack()
```

### 12B. Bind row selection & build `form` at the end of `PatientsPage.__init__`:

```python
        self.tree.bind("<<TreeviewSelect>>", self.on_select)

        form = card(b)
        form.grid(row=0, column=1, sticky="nsew")
        self.form_title = tk.Label(form, text="New patient", font=FS(15, "bold"), bg=CARD, fg=TEXT)
        self.form_title.pack(anchor="w", padx=20, pady=(18, 12))
        fields = [("Full name", lambda p: ttk.Entry(p, textvariable=self.v["name"], style="App.TEntry")),
                  ("Phone", lambda p: ttk.Entry(p, textvariable=self.v["phone"], style="App.TEntry"))]
        f, _ = lab_stack(form, *fields[0])
        f.pack(fill="x", padx=20, pady=(0, 12))
        row = tk.Frame(form, bg=CARD)
        row.pack(fill="x", padx=20, pady=(0, 12))
        f, _ = lab_stack(row, "Age", lambda p: ttk.Entry(p, textvariable=self.v["age"], width=6, style="App.TEntry"))
        f.pack(side="left", padx=(0, 10))
        f, _ = lab_stack(row, "Gender", lambda p: ttk.Combobox(p, textvariable=self.v["gender"], state="readonly",
                                                              values=["Male", "Female", "Other"], style="App.TCombobox"))
        f.pack(side="left", fill="x", expand=True)
        f, _ = lab_stack(form, *fields[1])
        f.pack(fill="x", padx=20, pady=(0, 12))
        f, _ = lab_stack(form, "Address", lambda p: ttk.Entry(p, textvariable=self.v["address"], style="App.TEntry"))
        f.pack(fill="x", padx=20, pady=(0, 18))
        ttk.Button(form, text="Save patient", style="Primary.TButton", command=self.save).pack(fill="x", padx=20)
        ttk.Button(form, text="Delete patient", style="Danger.TButton", command=self.delete).pack(fill="x", padx=20, pady=(10, 0))
```

### 12C. Add `save`, `delete`, `clear`, and `on_select` to `PatientsPage`:

```python
    def save(self):
        name = self.v["name"].get().strip()
        age = self.v["age"].get().strip()
        if not name:
            return self.app.toast("Enter the patient's name to save.", "warn")
        if age and not age.isdigit():
            return self.app.toast("Age should be a whole number.", "warn")
        vals = (name, int(age) if age else None, self.v["gender"].get(),
                self.v["phone"].get().strip(), self.v["address"].get().strip())
        if self.selected:
            self.db.execute("UPDATE patients SET name=?, age=?, gender=?, phone=?, address=? WHERE id=?",
                            vals + (self.selected,))
        else:
            self.db.execute("INSERT INTO patients (name, age, gender, phone, address) VALUES (?,?,?,?,?)", vals)
        self.clear()
        self.app.refresh_all()
        self.app.toast("Patient saved")

    def delete(self):
        if not self.selected:
            return self.app.toast("Select a patient to delete.", "warn")
        if self.db.query("SELECT COUNT(*) AS c FROM invoices WHERE patient_id=?", (self.selected,))[0]["c"]:
            return self.app.toast("This patient has invoices, so they can't be deleted.", "warn")
        if messagebox.askyesno("Delete patient", "Delete this patient permanently?"):
            self.db.execute("DELETE FROM patients WHERE id=?", (self.selected,))
            self.clear()
            self.app.refresh_all()
            self.app.toast("Patient deleted")

    def clear(self):
        self.selected = None
        for var in self.v.values():
            var.set("")
        self.form_title.config(text="New patient")
        self.tree.selection_remove(self.tree.selection())

    def on_select(self, _):
        sel = self.tree.selection()
        if not sel:
            return
        r = self.db.query("SELECT * FROM patients WHERE id=?", (int(sel[0]),))[0]
        self.selected = r["id"]
        for k in self.v:
            self.v[k].set("" if r[k] is None else str(r[k]))
        self.form_title.config(text=f"Editing {r['name']}")
```

**Run & Check Output:**
`python medical_billing_pro.py` → Click **Patients**, add 2 patients (watch the green `"Patient saved"` toast), click a row to edit, and test the live search box.

---

## Block 13: Services & Medicines Page (Part 1 — Catalog Table & Filter)

Build the left half of `ItemsPage` with search + category filter so the 8 seeded items from Block 10 appear on screen right away.

### 13A. Add `ItemsPage` right after `PatientsPage`:

```python
# --------------------------------------------------------------------------
# Services & medicines
# --------------------------------------------------------------------------
class ItemsPage(Page):
    def __init__(self, master, app):
        super().__init__(master, app, "Services and medicines",
                         "Your price list. Medicines also keep a stock count.")
        self.selected = None
        self.search, self.cat_filter = tk.StringVar(), tk.StringVar(value="All")

        b = self.body
        b.columnconfigure(0, weight=1)
        b.columnconfigure(1, minsize=340)
        b.rowconfigure(0, weight=1)
        left = card(b)
        left.grid(row=0, column=0, sticky="nsew", padx=(0, 20))
        bar = tk.Frame(left, bg=CARD)
        bar.pack(fill="x", padx=18, pady=16)
        f, _ = lab_stack(bar, "Search", lambda p: ttk.Entry(p, textvariable=self.search, style="App.TEntry"))
        f.pack(side="left", fill="x", expand=True)
        f, _ = lab_stack(bar, "Category", lambda p: ttk.Combobox(p, textvariable=self.cat_filter, state="readonly",
                                                               values=["All"] + CATEGORIES, width=14,
                                                               style="App.TCombobox"))
        f.pack(side="left", padx=(10, 0))
        fr, self.tree = make_tree(left, [("name", "Name", 260, "w"), ("category", "Category", 110, "w"),
                                         ("price", "Price", 90, "e"), ("stock", "In stock", 80, "e")])
        fr.pack(fill="both", expand=True)
        self.search.trace_add("write", lambda *a: self.refresh())
        self.cat_filter.trace_add("write", lambda *a: self.refresh())

    def refresh(self):
        q = f"%{self.search.get().strip()}%"
        cat = self.cat_filter.get()
        sql, params = "SELECT * FROM items WHERE name LIKE ?", [q]
        if cat != "All":
            sql, params = sql + " AND category = ?", params + [cat]
        rows = self.db.query(sql + " ORDER BY category, name", params)
        out = []
        for r in rows:
            is_med = r["category"] == "Medicine"
            out.append((r["id"], (r["name"], r["category"], f"{r['price']:,.2f}", r["stock"] if is_med else "-"),
                        ["low"] if is_med and r["stock"] <= LOW_STOCK else []))
        fill_tree(self.tree, out)
```

### 13B. Register `ItemsPage` in `App.__init__`:

```python
        page_classes = {"patients": PatientsPage, "items": ItemsPage}
```

**Run & Check Output:**
`python medical_billing_pro.py` → Click **Services and medicines** → all 8 seeded items show up, and changing the Category dropdown filters them live!

---

## Block 14: Services & Medicines Page (Part 2 — Form & Low-Stock Highlight)

Add the right-hand item form (`Name`, `Category`, `Price`, `Stock`) and `Save` / `Delete` / `Add item` logic.

### 14A. Add `self.v` and `"Add item"` button in `ItemsPage.__init__` (right after `self.cat_filter = ...`):

```python
        self.v = {k: tk.StringVar() for k in ("name", "category", "price", "stock")}
        ttk.Button(self.actions, text="Add item", style="Primary.TButton", command=self.clear).pack()
```

### 14B. Bind row selection & build `form` at the end of `ItemsPage.__init__`:

```python
        self.tree.bind("<<TreeviewSelect>>", self.on_select)

        form = card(b)
        form.grid(row=0, column=1, sticky="nsew")
        self.form_title = tk.Label(form, text="New item", font=FS(15, "bold"), bg=CARD, fg=TEXT)
        self.form_title.pack(anchor="w", padx=20, pady=(18, 12))
        f, _ = lab_stack(form, "Name", lambda p: ttk.Entry(p, textvariable=self.v["name"], style="App.TEntry"))
        f.pack(fill="x", padx=20, pady=(0, 12))
        f, _ = lab_stack(form, "Category", lambda p: ttk.Combobox(p, textvariable=self.v["category"], state="readonly",
                                                                values=CATEGORIES, style="App.TCombobox"))
        f.pack(fill="x", padx=20, pady=(0, 12))
        row = tk.Frame(form, bg=CARD)
        row.pack(fill="x", padx=20, pady=(0, 18))
        f, _ = lab_stack(row, f"Price ({CURRENCY})", lambda p: ttk.Entry(p, textvariable=self.v["price"], width=10, style="App.TEntry"))
        f.pack(side="left", padx=(0, 10))
        f, _ = lab_stack(row, "Stock (medicines)", lambda p: ttk.Entry(p, textvariable=self.v["stock"], width=10, style="App.TEntry"))
        f.pack(side="left")
        ttk.Button(form, text="Save item", style="Primary.TButton", command=self.save).pack(fill="x", padx=20)
        ttk.Button(form, text="Delete item", style="Danger.TButton", command=self.delete).pack(fill="x", padx=20, pady=(10, 0))
```

### 14C. Add `save`, `delete`, `clear`, and `on_select` to `ItemsPage`:

```python
    def save(self):
        name = self.v["name"].get().strip()
        try:
            price = float(self.v["price"].get())
            stock = int(self.v["stock"].get() or 0)
            if price < 0 or stock < 0:
                raise ValueError
        except ValueError:
            return self.app.toast("Price should be a number and stock a whole number, both zero or more.", "warn")
        if not name:
            return self.app.toast("Enter a name for the item.", "warn")
        vals = (name, self.v["category"].get() or "Other", price, stock)
        if self.selected:
            self.db.execute("UPDATE items SET name=?, category=?, price=?, stock=? WHERE id=?", vals + (self.selected,))
        else:
            self.db.execute("INSERT INTO items (name, category, price, stock) VALUES (?,?,?,?)", vals)
        self.clear()
        self.app.refresh_all()
        self.app.toast("Item saved")

    def delete(self):
        if not self.selected:
            return self.app.toast("Select an item to delete.", "warn")
        if messagebox.askyesno("Delete item", "Delete this item? Past invoices keep their records."):
            self.db.execute("DELETE FROM items WHERE id=?", (self.selected,))
            self.clear()
            self.app.refresh_all()
            self.app.toast("Item deleted")

    def clear(self):
        self.selected = None
        for var in self.v.values():
            var.set("")
        self.form_title.config(text="New item")
        self.tree.selection_remove(self.tree.selection())

    def on_select(self, _):
        sel = self.tree.selection()
        if not sel:
            return
        r = self.db.query("SELECT * FROM items WHERE id=?", (int(sel[0]),))[0]
        self.selected = r["id"]
        self.v["name"].set(r["name"])
        self.v["category"].set(r["category"])
        self.v["price"].set(f"{r['price']:g}")
        self.v["stock"].set(str(r["stock"]))
        self.form_title.config(text=f"Editing {r['name']}")
```

**Run & Check Output:**
`python medical_billing_pro.py` → Add a medicine with stock `10` (≤ 20) and watch its row turn amber in the table!

---

## Block 15: Receipt Slip Renderer (Part 1 — Layout, `tk.Text` & `TornEdge`)

Create the receipt slip formatter (`slip_lines`), styled `tk.Text` widget (`slip_widget`, `paint_slip`), and the zig-zag `TornEdge` canvas.

Add right after `Database`:

```python
# --------------------------------------------------------------------------
# Receipt ("bill slip") - one renderer for live preview, saved invoices, export
# --------------------------------------------------------------------------
def slip_lines(d):
    W = SLIP_W
    dots = "- " * (W // 2)
    L = [(CLINIC_NAME, "title"), (CLINIC_ADDRESS, "muted_c"), (CLINIC_PHONE, "muted_c"),
         ("", "mono"), (dots, "rule"),
         (f"{'Invoice':<10}{d['no']}", "mono"),
         (f"{'Date':<10}{d['date']}", "mono"),
         (f"{'Patient':<10}{(d['patient'] or 'Not chosen yet')[:W - 10]}", "mono")]
    if d.get("meta"):
        L.append((f"{'':<10}{d['meta']}", "mono"))
    if d.get("phone"):
        L.append((f"{'Phone':<10}{d['phone']}", "mono"))
    L += [(dots, "rule"), (f"{'Item':<22}{'Qty':>4}{'Rate':>8}{'Amount':>10}", "head"), (dots, "rule")]
    if d["items"]:
        for name, qty, price, amt in d["items"]:
            L.append((f"{name[:21]:<22}{qty:>4}{price:>8.2f}{amt:>10.2f}", "mono"))
    else:
        L.append(("Nothing on this bill yet.\nPick an item and select Add to bill.", "empty"))

    def row(label, value):
        return f"{label:<{W - 12}}{value:>12}"

    L += [(dots, "rule"),
          (row("Subtotal", f"{d['subtotal']:,.2f}"), "mono"),
          (row("Discount", f"-{d['discount']:,.2f}" if d["discount"] else "0.00"), "mono"),
          (row("GST", f"{d['tax']:,.2f}"), "mono"),
          ("=" * W, "rule"),
          (f"{'Total':<8}{money(d['total']):>{(W * 3) // 4 - 8}}", "total"),
          ("=" * W, "rule"), ("", "mono")]
    if d["status"] == "Paid":
        L.append((f"Paid by {d['mode']}", "paid"))
    else:
        L.append(("Payment pending", "pending"))
    L += [("", "mono"), ("Thank you. Wishing you good health.", "muted_c")]
    return L


def slip_widget(parent):
    t = tk.Text(parent, width=SLIP_W + 2, height=10, bg=PAPER, fg=TEXT, bd=0, relief="flat",
                highlightthickness=1, highlightbackground=BORDER, padx=22, pady=20,
                font=FM(10), wrap="word", cursor="arrow", takefocus=0, state="disabled")
    t.tag_configure("title", font=FS(16, "bold"), justify="center", foreground=TEXT, spacing3=4)
    t.tag_configure("muted_c", font=FM(9), justify="center", foreground=MUTED)
    t.tag_configure("mono", font=FM(10), foreground=TEXT)
    t.tag_configure("rule", font=FM(10), foreground="#AFC0BC")
    t.tag_configure("head", font=FM(10, "bold"), foreground=MUTED)
    t.tag_configure("total", font=FM(12, "bold"), foreground=TEXT, spacing1=4, spacing3=4)
    t.tag_configure("paid", font=FM(10, "bold"), foreground=GREEN)
    t.tag_configure("pending", font=FM(10, "bold"), foreground=AMBER)
    t.tag_configure("empty", font=F(10, "italic"), foreground=MUTED, justify="center",
                    spacing1=14, spacing3=14)
    return t


def paint_slip(t, d):
    t.config(state="normal")
    t.delete("1.0", "end")
    for text, tag in slip_lines(d):
        t.insert("end", text + "\n", tag)
    t.config(state="disabled")


class TornEdge(tk.Canvas):
    """Zig-zag bottom edge that makes the receipt look torn off a roll."""

    def __init__(self, master, height=12):
        super().__init__(master, height=height, bg=BG, highlightthickness=0)
        self.h = height
        self.bind("<Configure>", self.draw)

    def draw(self, e):
        self.delete("all")
        pts, x, i = [0, 0, e.width, 0], e.width, 0
        while x >= -10:
            pts += [x, self.h if i % 2 == 0 else 2]
            x -= 10
            i += 1
        self.create_polygon(pts, fill=PAPER, outline="")
```

**Run & Check Output:**
`python medical_billing_pro.py` → Runs cleanly with the slip renderer ready.

---

## Block 16: Receipt Slip Renderer (Part 2 — DB Loader & Popup Window)

Add `invoice_data`, plain-text `slip_text`, and `show_invoice_window` (with **Save as text**, **Copy**, and **Close**).

Add right after `TornEdge` (and place `invoice_data` right above `slip_lines`):

```python
def invoice_data(db, inv_id):
    inv = db.query("""SELECT i.*, p.name AS pname, p.age, p.gender, p.phone
                      FROM invoices i JOIN patients p ON p.id = i.patient_id
                      WHERE i.id = ?""", (inv_id,))[0]
    rows = db.query("SELECT * FROM invoice_items WHERE invoice_id = ?", (inv_id,))
    meta = " / ".join(x for x in (f"{inv['age']} yrs" if inv["age"] else "", inv["gender"] or "") if x)
    return dict(no=inv["invoice_no"], date=inv["date"], patient=inv["pname"], meta=meta,
                phone=inv["phone"] or "", subtotal=inv["subtotal"], discount=inv["discount"],
                tax=inv["tax"], total=inv["total"], mode=inv["payment_mode"], status=inv["status"],
                items=[(r["name"], r["qty"], r["price"], r["amount"]) for r in rows])
```

And right below `TornEdge`:

```python
def slip_text(d):
    out = []
    for text, tag in slip_lines(d):
        out.append(text.center(SLIP_W) if tag in ("title", "muted_c") else text)
    return "\n".join(out)


def show_invoice_window(app, inv_id):
    d = invoice_data(app.db, inv_id)
    text = slip_text(d)
    win = tk.Toplevel(app)
    win.title(f"Invoice {d['no']}")
    win.configure(bg=BG)
    win.geometry("500x720")
    win.transient(app)
    wrap = tk.Frame(win, bg=BG)
    wrap.pack(fill="both", expand=True, padx=26, pady=(24, 0))
    t = slip_widget(wrap)
    t.pack(fill="both", expand=True)
    TornEdge(wrap).pack(fill="x")
    paint_slip(t, d)

    def save():
        path = filedialog.asksaveasfilename(parent=win, defaultextension=".txt",
                                            filetypes=[("Text file", "*.txt")],
                                            initialfile=f"{d['no']}.txt")
        if path:
            with open(path, "w", encoding="utf-8") as f:
                f.write(text)
            app.toast("Invoice saved as text file")

    def copy():
        win.clipboard_clear()
        win.clipboard_append(text)
        app.toast("Invoice copied")

    bar = tk.Frame(win, bg=BG)
    bar.pack(pady=16)
    ttk.Button(bar, text="Save as text", style="Primary.TButton", command=save).pack(side="left", padx=5)
    ttk.Button(bar, text="Copy", style="Ghost.TButton", command=copy).pack(side="left", padx=5)
    ttk.Button(bar, text="Close", style="Ghost.TButton", command=win.destroy).pack(side="left", padx=5)
```

**Run & Check Output:**
`python medical_billing_pro.py` → Runs cleanly; next we plug this straight into the live **New bill** screen.

---

## Block 17: New Bill Page (Part 1 — Patient/Item Pickers & Cart Table)

Build the cart builder on the left side of `BillingPage`: choose patient, choose service/medicine + qty, add/remove items, and validate medicine stock.

### 17A. Add `datetime` import at the top of the file:

```python
from datetime import datetime, timedelta
```

### 17B. Add `BillingPage` right above `PatientsPage`:

```python
# --------------------------------------------------------------------------
# Billing (with live receipt)
# --------------------------------------------------------------------------
class BillingPage(Page):
    def __init__(self, master, app):
        super().__init__(master, app, "New bill", "Choose a patient, add what they received, then save the invoice.")
        self.cart = []
        self.patient_var, self.item_var = tk.StringVar(), tk.StringVar()
        self.qty_var = tk.StringVar(value="1")

        b = self.body
        b.columnconfigure(0, weight=3)
        b.columnconfigure(1, weight=2, minsize=440)
        b.rowconfigure(0, weight=1)
        left = card(b)
        left.grid(row=0, column=0, sticky="nsew", padx=(0, 20))
        self.left = left

        r1 = tk.Frame(left, bg=CARD)
        r1.pack(fill="x", padx=20, pady=(18, 10))
        f, self.patient_cb = lab_stack(r1, "Patient", lambda p: ttk.Combobox(
            p, textvariable=self.patient_var, state="readonly", style="App.TCombobox"))
        f.pack(side="left", fill="x", expand=True)
        ttk.Button(r1, text="New patient", style="Ghost.TButton",
                   command=lambda: app.show("patients")).pack(side="left", padx=(10, 0), anchor="s")

        r2 = tk.Frame(left, bg=CARD)
        r2.pack(fill="x", padx=20, pady=(0, 12))
        f, self.item_cb = lab_stack(r2, "Service or medicine", lambda p: ttk.Combobox(
            p, textvariable=self.item_var, state="readonly", style="App.TCombobox"))
        f.pack(side="left", fill="x", expand=True)
        f, _ = lab_stack(r2, "Qty", lambda p: ttk.Entry(p, textvariable=self.qty_var, width=5, style="App.TEntry"))
        f.pack(side="left", padx=10)
        ttk.Button(r2, text="Add to bill", style="Primary.TButton", command=self.add_item).pack(side="left", anchor="s")

        fr, self.tree = make_tree(left, [("item", "Item", 180, "w"), ("qty", "Qty", 44, "center"),
                                         ("rate", "Rate", 80, "e"), ("amount", "Amount", 90, "e")], height=7)
        for col, w in (("qty", 44), ("rate", 80), ("amount", 90)):
            self.tree.column(col, width=w, stretch=False)
        fr.pack(fill="both", expand=True, padx=20)
        ttk.Button(left, text="Remove selected item", style="Danger.TButton",
                   command=self.remove_item).pack(anchor="w", padx=20, pady=(10, 0))

    @staticmethod
    def parse_id(text):
        return int(text.split(" - ")[0])

    def refresh(self):
        pts = self.db.query("SELECT id, name, phone FROM patients ORDER BY name")
        self.patient_cb["values"] = [f"{p['id']} - {p['name']} ({p['phone'] or 'no phone'})" for p in pts]
        items = self.db.query("SELECT * FROM items ORDER BY category, name")
        self.item_cb["values"] = [f"{i['id']} - {i['name']}  [{CURRENCY} {i['price']:.2f}]" for i in items]

    def add_item(self):
        if not self.item_var.get():
            return self.app.toast("Choose a service or medicine to add.", "warn")
        try:
            qty = int(self.qty_var.get())
            if qty <= 0:
                raise ValueError
        except ValueError:
            return self.app.toast("Quantity should be a whole number above zero.", "warn")
        item = self.db.query("SELECT * FROM items WHERE id=?", (self.parse_id(self.item_var.get()),))[0]
        have = sum(c["qty"] for c in self.cart if c["id"] == item["id"])
        if item["category"] == "Medicine" and have + qty > item["stock"]:
            return self.app.toast(f"Only {item['stock']} of {item['name']} left in stock.", "warn")
        for c in self.cart:
            if c["id"] == item["id"]:
                c["qty"] += qty
                c["amount"] = c["qty"] * c["price"]
                break
        else:
            self.cart.append(dict(id=item["id"], name=item["name"], category=item["category"],
                                  qty=qty, price=item["price"], amount=qty * item["price"]))
        self.qty_var.set("1")
        self.redraw()

    def remove_item(self):
        sel = self.tree.selection()
        if sel:
            del self.cart[self.tree.index(sel[0])]
            self.redraw()
        else:
            self.app.toast("Select an item in the list to remove it.", "warn")

    def redraw(self):
        fill_tree(self.tree, [(i, (c["name"], c["qty"], f"{c['price']:.2f}", f"{c['amount']:.2f}"), [])
                              for i, c in enumerate(self.cart)])
```

### 17C. Register `BillingPage` in `App.__init__`:

```python
        page_classes = {"bill": BillingPage, "patients": PatientsPage, "items": ItemsPage}
```

**Run & Check Output:**
`python medical_billing_pro.py` → Click **New bill** → choose a patient, add items to the cart table, and test removing an item.

---

## Block 18: New Bill Page (Part 2 — Discount, GST & Live Torn-Paper Receipt)

Add the 4-column payment row (`Discount %`, `GST %`, `Payment`, `Status`) and connect the live receipt slip + `TornEdge` on the right side of `BillingPage`.

### 18A. Add variables in `BillingPage.__init__` (right after `self.qty_var = ...`):

```python
        self.disc_var = tk.StringVar(value="0")
        self.tax_var, self.mode_var = tk.StringVar(value="0"), tk.StringVar(value="Cash")
        self.status_var = tk.StringVar(value="Paid")
```

### 18B. Add the payment row and live slip at the end of `BillingPage.__init__`:

```python
        pay = tk.Frame(left, bg=CARD)
        pay.pack(fill="x", padx=20, pady=14)
        for c in range(4):
            pay.columnconfigure(c, weight=1, uniform="pay")
        specs = [("Discount %", lambda p: ttk.Entry(p, textvariable=self.disc_var, style="App.TEntry")),
                 ("GST %", lambda p: ttk.Entry(p, textvariable=self.tax_var, style="App.TEntry")),
                 ("Payment", lambda p: ttk.Combobox(p, textvariable=self.mode_var, state="readonly", style="App.TCombobox",
                                                   values=["Cash", "Card", "UPI", "Insurance"])),
                 ("Status", lambda p: ttk.Combobox(p, textvariable=self.status_var, state="readonly", style="App.TCombobox",
                                                  values=["Paid", "Pending"]))]
        for i, (label, factory) in enumerate(specs):
            f, _ = lab_stack(pay, label, factory)
            f.grid(row=0, column=i, sticky="ew", padx=(0, 10 if i < 3 else 0))

        right = tk.Frame(b, bg=BG)
        right.grid(row=0, column=1, sticky="nsew")
        self.slip = slip_widget(right)
        self.slip.pack(fill="both", expand=True)
        TornEdge(right).pack(fill="x")

        for v in (self.patient_var, self.disc_var, self.tax_var, self.mode_var, self.status_var):
            v.trace_add("write", lambda *a: self.paint())
```

### 18C. Add `calc`, `draft`, `paint`, and call `self.paint()` at the end of `refresh()` and `redraw()`:

```python
    def calc(self):
        try:
            dp = max(0.0, min(100.0, float(self.disc_var.get() or 0)))
            tp = max(0.0, float(self.tax_var.get() or 0))
        except ValueError:
            dp = tp = 0.0
        sub = sum(c["amount"] for c in self.cart)
        disc = sub * dp / 100
        tax = (sub - disc) * tp / 100
        return sub, disc, tax, sub - disc + tax

    def draft(self):
        sub, disc, tax, total = self.calc()
        name = meta = phone = ""
        if self.patient_var.get():
            p = self.db.query("SELECT * FROM patients WHERE id=?", (self.parse_id(self.patient_var.get()),))
            if p:
                p = p[0]
                name, phone = p["name"], p["phone"] or ""
                meta = " / ".join(x for x in (f"{p['age']} yrs" if p["age"] else "", p["gender"] or "") if x)
        return dict(no="Draft", date=datetime.now().strftime("%Y-%m-%d %H:%M"), patient=name, meta=meta,
                    phone=phone, subtotal=sub, discount=disc, tax=tax, total=total, mode=self.mode_var.get(),
                    status=self.status_var.get(), items=[(c["name"], c["qty"], c["price"], c["amount"]) for c in self.cart])

    def paint(self):
        paint_slip(self.slip, self.draft())
```

**Run & Check Output:**
`python medical_billing_pro.py` → Click **New bill** → watch the torn-paper receipt on the right update live as you select a patient, add items, or type Discount % / GST %!

---

## Block 19: New Bill Page (Part 3 — Save Invoice & Deduct Stock)

Add the **Save invoice** and **Clear bill** buttons, persist invoices to SQLite, deduct medicine stock, and pop open the saved invoice window.

### 19A. Add the action buttons right after the `pay` block in `BillingPage.__init__` (before `right = tk.Frame(b, bg=BG)`):

```python
        act = tk.Frame(left, bg=CARD)
        act.pack(fill="x", padx=20, pady=(0, 18))
        ttk.Button(act, text="Save invoice", style="Primary.TButton", command=self.save).pack(side="left")
        ttk.Button(act, text="Clear bill", style="Ghost.TButton", command=self.clear).pack(side="left", padx=10)
```

### 19B. Add `save()` and `clear()` to `BillingPage`:

```python
    def save(self):
        if not self.patient_var.get():
            return self.app.toast("Choose a patient before saving.", "warn")
        if not self.cart:
            return self.app.toast("Add at least one item before saving.", "warn")
        sub, disc, tax, total = self.calc()
        inv_id = self.db.execute(
            """INSERT INTO invoices (patient_id, date, subtotal, discount, tax, total, payment_mode, status)
               VALUES (?,?,?,?,?,?,?,?)""",
            (self.parse_id(self.patient_var.get()), datetime.now().strftime("%Y-%m-%d %H:%M"),
             sub, disc, tax, total, self.mode_var.get(), self.status_var.get()))
        no = f"INV{inv_id:05d}"
        self.db.conn.execute("UPDATE invoices SET invoice_no=? WHERE id=?", (no, inv_id))
        for c in self.cart:
            self.db.conn.execute(
                """INSERT INTO invoice_items (invoice_id, item_id, name, category, qty, price, amount)
                   VALUES (?,?,?,?,?,?,?)""",
                (inv_id, c["id"], c["name"], c["category"], c["qty"], c["price"], c["amount"]))
            if c["category"] == "Medicine":
                self.db.conn.execute("UPDATE items SET stock = stock - ? WHERE id=?", (c["qty"], c["id"]))
        self.db.conn.commit()
        self.clear()
        self.app.refresh_all()
        self.app.toast(f"Invoice {no} saved")
        show_invoice_window(self.app, inv_id)

    def clear(self):
        self.cart = []
        self.patient_var.set("")
        self.item_var.set("")
        self.disc_var.set("0")
        self.tax_var.set("0")
        self.qty_var.set("1")
        self.redraw()
```

**Run & Check Output:**
`python medical_billing_pro.py` → Build a bill and click **Save invoice** → `INV00001` saves, medicine stock drops, and the receipt popup opens with **Save as text** and **Copy** buttons!

---

## Block 20: Invoices Page (Part 1 — Search, Summary Chips & Table)

Build the **Invoices** history screen showing the green `Collected today` chip, amber `Pending` chip, search bar, and invoice table.

### 20A. Add `InvoicesPage` right after `ItemsPage`:

```python
# --------------------------------------------------------------------------
# Invoices
# --------------------------------------------------------------------------
class InvoicesPage(Page):
    def __init__(self, master, app):
        super().__init__(master, app, "Invoices", "Every bill you have saved. Double-click one to open it.")
        self.search = tk.StringVar()
        b = self.body
        b.columnconfigure(0, weight=1)
        b.rowconfigure(0, weight=1)
        box = card(b)
        box.grid(row=0, column=0, sticky="nsew")
        self.box = box

        bar = tk.Frame(box, bg=CARD)
        bar.pack(fill="x", padx=18, pady=16)
        f, _ = lab_stack(bar, "Search by invoice number, patient or date (2026-12-18)",
                         lambda p: ttk.Entry(p, textvariable=self.search, style="App.TEntry"))
        f.pack(side="left", fill="x", expand=True)
        self.chip_pending = tk.Label(bar, font=F(10, "bold"), bg=AMBER_BG, fg=AMBER, padx=12, pady=7)
        self.chip_pending.pack(side="right", anchor="s", padx=(10, 0))
        self.chip_paid = tk.Label(bar, font=F(10, "bold"), bg=GREEN_BG, fg=GREEN, padx=12, pady=7)
        self.chip_paid.pack(side="right", anchor="s")

        fr, self.tree = make_tree(box, [("no", "Invoice", 100, "w"), ("date", "Date", 140, "w"),
                                        ("patient", "Patient", 220, "w"), ("total", "Total", 110, "e"),
                                        ("mode", "Payment", 90, "w"), ("status", "Status", 90, "w")])
        fr.pack(fill="both", expand=True)
        self.search.trace_add("write", lambda *a: self.refresh())

    def refresh(self):
        q = f"%{self.search.get().strip()}%"
        rows = self.db.query("""SELECT i.*, p.name AS pname FROM invoices i JOIN patients p ON p.id = i.patient_id
                                WHERE i.invoice_no LIKE ? OR p.name LIKE ? OR i.date LIKE ?
                                ORDER BY i.id DESC""", (q, q, q))
        fill_tree(self.tree, [(r["id"], (r["invoice_no"], r["date"], r["pname"], f"{r['total']:,.2f}",
                                         r["payment_mode"], r["status"]),
                               ["pending"] if r["status"] == "Pending" else []) for r in rows])
        today = datetime.now().strftime("%Y-%m-%d")
        self.chip_paid.config(text=f"Collected today  {money(self.db.paid_on(today)[0])}")
        self.chip_pending.config(text=f"Pending  {money(self.db.pending_total())}")
```

### 20B. Register `InvoicesPage` in `App.__init__`:

```python
        page_classes = {"bill": BillingPage, "patients": PatientsPage, "items": ItemsPage, "invoices": InvoicesPage}
```

**Run & Check Output:**
`python medical_billing_pro.py` → Click **Invoices** → see your saved invoice and the live `Collected today` / `Pending` chips!

---

## Block 21: Invoices Page (Part 2 — Open, Mark as Paid & Delete/Restock)

Add double-click to open an invoice plus the **Open invoice**, **Mark as paid**, and **Delete invoice** (restores medicine stock) buttons.

### 21A. Add double-click bind and bottom action bar at the end of `InvoicesPage.__init__`:

```python
        self.tree.bind("<Double-1>", lambda e: self.view())

        act = tk.Frame(box, bg=CARD)
        act.pack(fill="x", padx=18, pady=14)
        ttk.Button(act, text="Open invoice", style="Primary.TButton", command=self.view).pack(side="left")
        ttk.Button(act, text="Mark as paid", style="Ghost.TButton", command=self.mark_paid).pack(side="left", padx=10)
        ttk.Button(act, text="Delete invoice", style="Danger.TButton", command=self.delete).pack(side="left")
```

### 21B. Add `selected_id`, `view`, `mark_paid`, and `delete` to `InvoicesPage`:

```python
    def selected_id(self):
        sel = self.tree.selection()
        if not sel:
            self.app.toast("Select an invoice first.", "warn")
            return None
        return int(sel[0])

    def view(self):
        i = self.selected_id()
        if i:
            show_invoice_window(self.app, i)

    def mark_paid(self):
        i = self.selected_id()
        if i:
            self.db.execute("UPDATE invoices SET status='Paid' WHERE id=?", (i,))
            self.app.refresh_all()
            self.app.toast("Invoice marked as paid")

    def delete(self):
        i = self.selected_id()
        if not i or not messagebox.askyesno("Delete invoice", "Delete this invoice and put medicine stock back?"):
            return
        for r in self.db.query("SELECT item_id, qty FROM invoice_items WHERE invoice_id=? AND category='Medicine'", (i,)):
            self.db.conn.execute("UPDATE items SET stock = stock + ? WHERE id=?", (r["qty"], r["item_id"]))
        self.db.conn.execute("DELETE FROM invoice_items WHERE invoice_id=?", (i,))
        self.db.conn.execute("DELETE FROM invoices WHERE id=?", (i,))
        self.db.conn.commit()
        self.app.refresh_all()
        self.app.toast("Invoice deleted")
```

**Run & Check Output:**
`python medical_billing_pro.py` → Double-click an invoice to view its slip, mark a pending bill as paid, or delete an invoice and see medicine stock restored.

---

## Block 22: Dashboard Page (Part 1 — Greeting, Hero Card & 7-Day Bar Chart)

Build the top-left of `DashboardPage`: dynamic time-of-day greeting, `"Start a new bill"` button, and the petrol hero card with a responsive 7-day `Canvas` bar chart.

### 22A. Add `DashboardPage` right after `NavItem`:

```python
# --------------------------------------------------------------------------
# Dashboard
# --------------------------------------------------------------------------
class DashboardPage(Page):
    def __init__(self, master, app):
        super().__init__(master, app, "Good day", "")
        ttk.Button(self.actions, text="Start a new bill", style="Primary.TButton",
                   command=lambda: app.show("bill")).pack()
        b = self.body
        b.columnconfigure(0, weight=3)
        b.columnconfigure(1, weight=2, minsize=300)
        b.rowconfigure(0, weight=3)
        b.rowconfigure(1, weight=2)

        hero = tk.Frame(b, bg=SIDEBAR)
        hero.grid(row=0, column=0, sticky="nsew", padx=(0, 16), pady=(0, 16))
        tk.Label(hero, text="Collected today", font=F(10), fg=MINT, bg=SIDEBAR).pack(anchor="w", padx=24, pady=(20, 0))
        self.hero_amt = tk.Label(hero, text="", font=FS(34, "bold"), fg="white", bg=SIDEBAR)
        self.hero_amt.pack(anchor="w", padx=24)
        self.hero_sub = tk.Label(hero, text="", font=F(10), fg=SIDEBAR_TXT, bg=SIDEBAR)
        self.hero_sub.pack(anchor="w", padx=24)
        self.chart = tk.Canvas(hero, bg=SIDEBAR, highlightthickness=0, height=140)
        self.chart.pack(fill="both", expand=True, padx=24, pady=(10, 16))
        self.chart.bind("<Configure>", lambda e: self.draw_chart())
        self.week = []

    def draw_chart(self):
        c = self.chart
        c.delete("all")
        w, h = c.winfo_width(), c.winfo_height()
        if w < 60 or not self.week:
            return
        mx = max(v for _, v in self.week) or 1
        n = len(self.week)
        slot = w / n
        bw = min(slot * 0.5, 54)
        for i, (label, v) in enumerate(self.week):
            x0 = i * slot + (slot - bw) / 2
            bh = max(3, (h - 48) * v / mx) if v else 3
            last = i == n - 1
            c.create_rectangle(x0, h - 22 - bh, x0 + bw, h - 22, fill=MINT if last else "#3F7F86", outline="")
            c.create_text(x0 + bw / 2, h - 9, text=label, fill="white" if last else SIDEBAR_TXT, font=F(9))
            if v:
                c.create_text(x0 + bw / 2, h - 26 - bh, text=f"{v:,.0f}", fill="white", font=F(8), anchor="s")

    def refresh(self):
        now = datetime.now()
        greet = "Good morning" if now.hour < 12 else "Good afternoon" if now.hour < 17 else "Good evening"
        self.title_lbl.config(text=greet)
        self.sub_lbl.config(text=now.strftime("%A, %d %B %Y") + f"  -  {CLINIC_NAME}")
        today = now.strftime("%Y-%m-%d")
        amt, cnt = self.db.paid_on(today)
        self.hero_amt.config(text=money(amt))
        self.hero_sub.config(text=f"{cnt} paid invoice{'s' if cnt != 1 else ''} today. The last seven days are below.")
        self.week = []
        for i in range(6, -1, -1):
            day = now.date() - timedelta(days=i)
            self.week.append(("Today" if i == 0 else day.strftime("%a"), self.db.paid_on(day.strftime("%Y-%m-%d"))[0]))
        self.draw_chart()
```

### 22B. Register `DashboardPage` in `App.__init__`:

```python
        page_classes = {"dashboard": DashboardPage, "bill": BillingPage, "patients": PatientsPage,
                        "items": ItemsPage, "invoices": InvoicesPage}
```

**Run & Check Output:**
`python medical_billing_pro.py` → Opens directly to **Dashboard** with your greeting, today's total collected, and the 7-day bar chart!

---

## Block 23: Dashboard Page (Part 2 — Right-Side KPI Tiles)

Add the 3 stacked KPI cards (`Pending dues`, `Invoices today`, `Patients on record`) beside the hero chart.

### 23A. Add at the end of `DashboardPage.__init__`:

```python
        side = tk.Frame(b, bg=BG)
        side.grid(row=0, column=1, sticky="nsew", pady=(0, 16))
        side.columnconfigure(0, weight=1)
        self.tiles = {}
        for i, (key, color, caption) in enumerate((("pending", AMBER, "Pending dues"),
                                                   ("count", PRIMARY, "Invoices today"),
                                                   ("patients", MUTED, "Patients on record"))):
            side.rowconfigure(i, weight=1)
            t = card(side)
            t.grid(row=i, column=0, sticky="nsew", pady=(0, 10 if i < 2 else 0))
            tk.Frame(t, width=6, bg=color).pack(side="left", fill="y")
            inner = tk.Frame(t, bg=CARD)
            inner.pack(side="left", fill="both", expand=True, padx=18, pady=10)
            val = tk.Label(inner, text="", font=FS(20, "bold"), bg=CARD, fg=TEXT)
            val.pack(anchor="w")
            tk.Label(inner, text=caption, font=F(10), bg=CARD, fg=MUTED).pack(anchor="w")
            self.tiles[key] = val
```

### 23B. Add at the end of `DashboardPage.refresh()`:

```python
        n_today = self.db.query("SELECT COUNT(*) AS c FROM invoices WHERE date LIKE ?", (today + "%",))[0]["c"]
        self.tiles["pending"].config(text=money(self.db.pending_total()))
        self.tiles["count"].config(text=str(n_today))
        self.tiles["patients"].config(text=str(self.db.query("SELECT COUNT(*) AS c FROM patients")[0]["c"]))
```

**Run & Check Output:**
`python medical_billing_pro.py` → The 3 KPI tiles with colored accent bars now populate next to the hero chart.

---

## Block 24: Dashboard Page (Part 3 — Latest Invoices & Running Low Alerts)

Finish the bottom row of `DashboardPage` (`Latest invoices` table + `Running low` stock badges) and clean up the final route loop in `App.__init__`.

### 24A. Add at the end of `DashboardPage.__init__`:

```python
        recent = card(b)
        recent.grid(row=1, column=0, sticky="nsew", padx=(0, 16))
        tk.Label(recent, text="Latest invoices", font=FS(13, "bold"), bg=CARD, fg=TEXT).pack(anchor="w", padx=18, pady=(14, 8))
        fr, self.tree = make_tree(recent, [("no", "Invoice", 90, "w"), ("patient", "Patient", 190, "w"),
                                           ("total", "Total", 100, "e"), ("status", "Status", 80, "w")], height=5)
        fr.pack(fill="both", expand=True)
        self.tree.bind("<Double-1>", lambda e: self.open_invoice())

        self.low = card(b)
        self.low.grid(row=1, column=1, sticky="nsew")
```

### 24B. Add `open_invoice()` to `DashboardPage` and add the bottom-row queries to `DashboardPage.refresh()`:

```python
    def open_invoice(self):
        sel = self.tree.selection()
        if sel:
            show_invoice_window(self.app, int(sel[0]))
```

Append to `DashboardPage.refresh()`:

```python
        rows = self.db.query("""SELECT i.id, i.invoice_no, i.total, i.status, p.name FROM invoices i
                                JOIN patients p ON p.id = i.patient_id ORDER BY i.id DESC LIMIT 8""")
        fill_tree(self.tree, [(r["id"], (r["invoice_no"], r["name"], f"{r['total']:,.2f}", r["status"]),
                               ["pending"] if r["status"] == "Pending" else []) for r in rows])

        for child in self.low.winfo_children():
            child.destroy()
        tk.Label(self.low, text="Running low", font=FS(13, "bold"), bg=CARD, fg=TEXT).pack(anchor="w", padx=18, pady=(14, 8))
        low = self.db.query("SELECT name, stock FROM items WHERE category='Medicine' AND stock <= ? "
                            "ORDER BY stock LIMIT 6", (LOW_STOCK,))
        if not low:
            tk.Label(self.low, text=f"Every medicine has more than {LOW_STOCK} in stock.", font=F(10),
                     bg=CARD, fg=MUTED, wraplength=260, justify="left").pack(anchor="w", padx=18)
        for r in low:
            line = tk.Frame(self.low, bg=CARD)
            line.pack(fill="x", padx=18, pady=3)
            tk.Label(line, text=r["name"], font=F(10), bg=CARD, fg=TEXT).pack(side="left")
            tk.Label(line, text=f"{r['stock']} left", font=F(9, "bold"), bg=AMBER_BG, fg=AMBER,
                     padx=8, pady=2).pack(side="right")
```

### 24C. Clean up the page registration loop in `App.__init__`:

```python
        self.pages, self.nav, self.current = {}, {}, None
        for key, label, cls in (("dashboard", "Dashboard", DashboardPage), ("bill", "New bill", BillingPage),
                                ("patients", "Patients", PatientsPage),
                                ("items", "Services and medicines", ItemsPage),
                                ("invoices", "Invoices", InvoicesPage)):
            self.pages[key] = cls(self.content, self)
            item = NavItem(side, label, lambda k=key: self.show(k))
            item.pack(fill="x")
            self.nav[key] = item
```

**Run & Check Output:**
`python medical_billing_pro.py` → The complete **Medical Billing Desk** application is finished and live!

"""Retail Product Discovery System (CSC531) - Python, Gradio, SQLite."""
import math
import os
import re
import sqlite3
from difflib import SequenceMatcher

import gradio as gr
from matplotlib.figure import Figure
from matplotlib.patches import Rectangle

DB = "retail.db"
ADMIN_PASSWORD = os.getenv("ADMIN_PASSWORD", "admin123")

# Customer starting points (latitude, longitude)
AREAS = {
    "Shah Alam": (3.0733, 101.5185), "Petaling Jaya": (3.1073, 101.6067),
    "Kuala Lumpur": (3.1390, 101.6869), "Seremban": (2.7297, 101.9381),
    "Johor Bahru": (1.4927, 103.7414), "George Town": (5.4141, 100.3288),
    "Ipoh": (4.5975, 101.0901),
}


def query(sql, args=()):
    con = sqlite3.connect(DB)
    con.execute("PRAGMA foreign_keys = ON")
    with con:
        rows = con.execute(sql, args).fetchall()
    con.close()
    return rows


def init_db():
    new = not os.path.exists(DB)
    for sql in (
        "CREATE TABLE IF NOT EXISTS products(id INTEGER PRIMARY KEY, name TEXT UNIQUE, category TEXT, price REAL)",
        "CREATE TABLE IF NOT EXISTS branches(name TEXT PRIMARY KEY, lat REAL, lon REAL)",
        "CREATE TABLE IF NOT EXISTS shelves(branch TEXT, code TEXT, x INTEGER, y INTEGER, PRIMARY KEY(branch, code))",
        "CREATE TABLE IF NOT EXISTS stock(product_id INTEGER REFERENCES products(id) ON DELETE CASCADE,"
        " branch TEXT, qty INTEGER, shelf TEXT, PRIMARY KEY(product_id, branch))",
    ):
        query(sql)
    if not new:
        return
    # Sample data for testing
    products = [
        ("Full Cream Milk 1L", "Dairy", 7.50, "A1"), ("Chocolate Milk 1L", "Dairy", 8.20, "A1"),
        ("Wholemeal Bread", "Bakery", 4.50, "A2"), ("Instant Noodles Curry", "Dry Food", 5.90, "B1"),
        ("Jasmine Rice 5kg", "Dry Food", 28.90, "B2"), ("Mineral Water 1.5L", "Beverages", 2.20, "C1"),
        ("Orange Juice 1L", "Beverages", 9.90, "C1"), ("Laundry Detergent", "Household", 18.50, "D1"),
        ("Toothpaste", "Personal Care", 8.90, "D2"), ("Shampoo 650ml", "Personal Care", 17.90, "D2"),
    ]
    layout = {"A1": (2, 6), "A2": (2, 3), "B1": (4, 6), "B2": (4, 3),
              "C1": (6, 6), "C2": (6, 3), "D1": (8, 6), "D2": (8, 3)}
    branches = ["Shah Alam", "Kuala Lumpur", "Johor Bahru", "George Town"]
    for name, cat, price, _ in products:
        query("INSERT INTO products(name, category, price) VALUES(?,?,?)", (name, cat, price))
    for b_index, branch in enumerate(branches):
        query("INSERT INTO branches VALUES(?,?,?)", (branch, *AREAS[branch]))
        for code, (x, y) in layout.items():
            query("INSERT INTO shelves VALUES(?,?,?,?)", (branch, code, x, y))
        for i, (*_, shelf) in enumerate(products):
            # Toothpaste is out of stock everywhere, to test that case
            qty = 0 if i == 8 or (i + b_index) % 4 == 0 else 5 + i * 2
            query("INSERT INTO stock VALUES(?,?,?,?)", (i + 1, branch, qty, shelf))


# ---------- Text processing ----------
def preprocess(text):
    """Lowercase, remove symbols and extra spaces."""
    text = re.sub(r"[^a-z0-9. ]", " ", (text or "").lower())
    return " ".join(text.split())


def match_products(text, threshold=0.72):
    """Keyword matching with tolerance for spelling mistakes."""
    tokens = preprocess(text).split()
    if not tokens:
        return []
    scored = []
    for name, category in query("SELECT name, category FROM products"):
        words = preprocess(f"{name} {category}").split()
        scores = [max(1.0 if len(t) >= 3 and t in w else SequenceMatcher(None, t, w).ratio()
                      for w in words) for t in tokens]
        score = sum(scores) / len(scores)
        if score >= threshold:
            scored.append((score, name))
    return [name for _, name in sorted(scored, key=lambda s: (-s[0], s[1]))]


def distance_km(a, b):
    """Haversine (straight-line) distance."""
    lat1, lon1, lat2, lon2 = map(math.radians, (*a, *b))
    h = math.sin((lat2 - lat1) / 2) ** 2 + math.cos(lat1) * math.cos(lat2) * math.sin((lon2 - lon1) / 2) ** 2
    return 12742 * math.asin(math.sqrt(h))


# ---------- Store map ----------
def draw_map(branch, target):
    fig = Figure(figsize=(7, 5))
    ax = fig.subplots()
    for code, x, y in query("SELECT code, x, y FROM shelves WHERE branch=?", (branch,)):
        colour = "#e4572e" if code == target else "#9db4c0"
        ax.add_patch(Rectangle((x - .3, y - .8), .6, 1.6, color=colour))
        ax.text(x, y, code, ha="center", va="center", weight="bold")
        if code == target:
            # Walk the front corridor, up the aisle left of the shelf, then to the shelf
            ax.plot([0, x - .5, x - .5, x - .3], [0, 0, y, y], "--", color="#17604b", lw=3)
    ax.plot(0, 0, "s", color="#17604b", ms=14)
    ax.text(0, .4, "Entrance", ha="center")
    ax.set(xlim=(-1, 11), ylim=(-.7, 9), xticks=[], yticks=[], aspect="equal",
           title=f"{branch} store: shelf {target}")
    return fig


# ---------- Customer ----------
def search(text):
    found = match_products(text)
    message = f"{len(found)} product(s) found." if found else "No matching product. Try another keyword."
    return message, gr.update(choices=found, value=found[0] if found else None)


def show(product, area):
    if not product:
        return "", [], None
    rows = query(
        "SELECT b.name, b.lat, b.lon, s.qty, s.shelf, p.price FROM stock s "
        "JOIN products p ON p.id=s.product_id JOIN branches b ON b.name=s.branch WHERE p.name=?", (product,))
    rows.sort(key=lambda r: distance_km(AREAS[area], r[1:3]))
    table = [[r[0], round(distance_km(AREAS[area], r[1:3]), 1), r[3], r[4] if r[3] else "-"] for r in rows]
    nearest = next((r for r in rows if r[3] > 0), None)
    if not nearest:
        return f"### {product} is out of stock at all branches", table, None
    name, lat, lon, qty, shelf, price = nearest
    info = (f"### Go to the {name} branch\n{product}, RM {price:.2f}. {qty} in stock on shelf {shelf}, "
            f"about {distance_km(AREAS[area], (lat, lon)):.1f} km away (straight line).")
    return info, table, draw_map(name, shelf)


# ---------- Admin ----------
def inventory():
    return query("SELECT p.name, p.category, p.price, s.branch, s.qty, s.shelf FROM products p "
                 "LEFT JOIN stock s ON s.product_id=p.id ORDER BY p.name, s.branch")


def admin(action):
    """Wrap an admin action with password check and a status message."""
    def run(password, *args):
        if password != ADMIN_PASSWORD:
            return "Wrong password.", gr.update()
        try:
            return action(*args), inventory()
        except ValueError as error:
            return str(error), gr.update()
    return run


def save_product(name, category, price):
    name = (name or "").strip()
    if not name or price is None or price < 0:
        raise ValueError("Enter a name and a price of 0 or more.")
    query("INSERT INTO products(name, category, price) VALUES(?,?,?) "
          "ON CONFLICT(name) DO UPDATE SET category=excluded.category, price=excluded.price",
          (name, category, price))
    return f"Saved {name}."


def remove_product(name, *_):
    if not query("SELECT 1 FROM products WHERE name=?", ((name or "").strip(),)):
        raise ValueError("Product not found. Use the exact name.")
    query("DELETE FROM products WHERE name=?", (name.strip(),))
    return f"Removed {name}."


def save_stock(name, branch, qty, shelf):
    product = query("SELECT id FROM products WHERE name=?", ((name or "").strip(),))
    shelf = (shelf or "").strip().upper()
    if not product:
        raise ValueError("Product not found. Use the exact name.")
    if qty is None or qty < 0:
        raise ValueError("Quantity must be 0 or more.")
    if not query("SELECT 1 FROM shelves WHERE branch=? AND code=?", (branch, shelf)):
        raise ValueError("That shelf is not in this branch's layout.")
    query("INSERT OR REPLACE INTO stock VALUES(?,?,?,?)", (product[0][0], branch, int(qty), shelf))
    return f"Updated {name} at {branch}."


def save_shelf(branch, code, x, y):
    code = (code or "").strip().upper()
    if not code or x is None or y is None or not (1 <= x <= 10 and 1 <= y <= 8):
        raise ValueError("Enter a shelf code, x from 1 to 10 and y from 1 to 8.")
    if query("SELECT 1 FROM shelves WHERE branch=? AND x=? AND y=? AND code<>?", (branch, int(x), int(y), code)):
        raise ValueError("Another shelf is already there.")
    query("INSERT OR REPLACE INTO shelves VALUES(?,?,?,?)", (branch, code, int(x), int(y)))
    return f"Layout saved: {code} at {branch}."


# ---------- Interface ----------
init_db()
BRANCHES = [r[0] for r in query("SELECT name FROM branches")]

with gr.Blocks(title="Retail Product Discovery System") as demo:
    gr.Markdown("# Retail Product Discovery System\nFind a product, the nearest branch and its shelf.")

    with gr.Tab("Find a product"):
        with gr.Row():
            text = gr.Textbox(label="What are you looking for?", placeholder="e.g. milk, noodle, shampo", scale=3)
            area = gr.Dropdown(list(AREAS), value="Shah Alam", label="Your location")
        button = gr.Button("Search", variant="primary")
        status = gr.Markdown()
        product = gr.Dropdown([], label="Matching products", interactive=True)
        result = gr.Markdown()
        table = gr.Dataframe(headers=["Branch", "Distance (km)", "Stock", "Shelf"], interactive=False)
        store_map = gr.Plot(label="Store map")
        outputs = [result, table, store_map]
        for event in (button.click, text.submit):
            event(search, text, [status, product]).then(show, [product, area], outputs)
        product.change(show, [product, area], outputs)
        area.change(show, [product, area], outputs)

    with gr.Tab("Admin"):
        password = gr.Textbox(label="Admin password", type="password")
        message = gr.Markdown()
        with gr.Accordion("Add, update or remove a product", open=True):
            name = gr.Textbox(label="Product name")
            category = gr.Textbox(label="Category")
            price = gr.Number(label="Price (RM)")
            add = gr.Button("Save product")
            delete = gr.Button("Remove product", variant="stop")
        with gr.Accordion("Stock and shelf location (uses product name above)", open=False):
            branch = gr.Dropdown(BRANCHES, value=BRANCHES[0], label="Branch")
            qty = gr.Number(label="Quantity", precision=0)
            shelf = gr.Textbox(label="Shelf code, e.g. A1")
            stock_button = gr.Button("Save stock")
        with gr.Accordion("Store layout (uses branch above)", open=False):
            code = gr.Textbox(label="Shelf code (new or existing)")
            x = gr.Number(label="x position (1-10)", precision=0)
            y = gr.Number(label="y position (1-8)", precision=0)
            layout_button = gr.Button("Save shelf position")
        records = gr.Dataframe(headers=["Product", "Category", "Price", "Branch", "Stock", "Shelf"],
                               interactive=False)
        show_button = gr.Button("Show all records")

        out = [message, records]
        add.click(admin(save_product), [password, name, category, price], out)
        delete.click(admin(remove_product), [password, name], out)
        stock_button.click(admin(save_stock), [password, name, branch, qty, shelf], out)
        layout_button.click(admin(save_shelf), [password, branch, code, x, y], out)
        show_button.click(admin(lambda: "Records loaded."), password, out)

if __name__ == "__main__":
    demo.launch()
    

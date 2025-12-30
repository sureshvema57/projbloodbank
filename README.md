from tkinter import *
from tkinter import messagebox
import sqlite3

# ---------------- DATABASE ---------------- #

def connect_db():
    conn = sqlite3.connect("bloodbank.db")
    cur = conn.cursor()
    cur.execute("""
        CREATE TABLE IF NOT EXISTS donors (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            name TEXT,
            age INTEGER,
            blood_group TEXT,
            contact TEXT,
            city TEXT
        )
    """)
    conn.commit()
    conn.close()

def add_donor_db(name, age, bg, contact, city):
    conn = sqlite3.connect("bloodbank.db")
    cur = conn.cursor()
    cur.execute("INSERT INTO donors VALUES (NULL,?,?,?,?,?)",
                (name, age, bg, contact, city))
    conn.commit()
    conn.close()

def view_donors_db():
    conn = sqlite3.connect("bloodbank.db")
    cur = conn.cursor()
    cur.execute("SELECT * FROM donors")
    rows = cur.fetchall()
    conn.close()
    return rows

def search_donor_db(bg):
    conn = sqlite3.connect("bloodbank.db")
    cur = conn.cursor()
    cur.execute("SELECT * FROM donors WHERE blood_group=?", (bg,))
    rows = cur.fetchall()
    conn.close()
    return rows

def delete_donor_db(donor_id):
    conn = sqlite3.connect("bloodbank.db")
    cur = conn.cursor()
    cur.execute("DELETE FROM donors WHERE id=?", (donor_id,))
    conn.commit()
    conn.close()

# ---------------- GUI FUNCTIONS ---------------- #

def add_donor():
    if name_entry.get() == "" or bg_entry.get() == "":
        messagebox.showerror("Error", "Please fill required fields")
        return
    add_donor_db(
        name_entry.get(),
        age_entry.get(),
        bg_entry.get(),
        contact_entry.get(),
        city_entry.get()
    )
    messagebox.showinfo("Success", "Donor Added Successfully")
    clear_fields()
    view_donors()

def view_donors():
    donor_list.delete(0, END)
    for row in view_donors_db():
        donor_list.insert(END, row)

def search_donor():
    donor_list.delete(0, END)
    for row in search_donor_db(bg_entry.get()):
        donor_list.insert(END, row)

def delete_donor():
    try:
        selected = donor_list.get(donor_list.curselection())
        delete_donor_db(selected[0])
        messagebox.showinfo("Deleted", "Donor Record Deleted")
        view_donors()
    except:
        messagebox.showerror("Error", "Please select a donor")

def clear_fields():
    name_entry.delete(0, END)
    age_entry.delete(0, END)
    bg_entry.delete(0, END)
    contact_entry.delete(0, END)
    city_entry.delete(0, END)

# ---------------- MAIN WINDOW ---------------- #

root = Tk()
root.title("Blood Bank Management System")
root.geometry("650x450")
root.config(bg="#f2f2f2")

# ---------------- LABELS ---------------- #

Label(root, text="Blood Bank Management System",
      font=("Arial", 18, "bold"), bg="#f2f2f2").grid(row=0, column=0, columnspan=4, pady=10)

Label(root, text="Name").grid(row=1, column=0)
Label(root, text="Age").grid(row=2, column=0)
Label(root, text="Blood Group").grid(row=3, column=0)
Label(root, text="Contact").grid(row=4, column=0)
Label(root, text="City").grid(row=5, column=0)

# ---------------- ENTRIES ---------------- #

name_entry = Entry(root)
age_entry = Entry(root)
bg_entry = Entry(root)
contact_entry = Entry(root)
city_entry = Entry(root)

name_entry.grid(row=1, column=1)
age_entry.grid(row=2, column=1)
bg_entry.grid(row=3, column=1)
contact_entry.grid(row=4, column=1)
city_entry.grid(row=5, column=1)

# ---------------- BUTTONS ---------------- #

Button(root, text="Add Donor", width=15, command=add_donor).grid(row=6, column=0, pady=10)
Button(root, text="View All", width=15, command=view_donors).grid(row=6, column=1)
Button(root, text="Search Blood", width=15, command=search_donor).grid(row=6, column=2)
Button(root, text="Delete Donor", width=15, command=delete_donor).grid(row=6, column=3)

# ---------------- LISTBOX ---------------- #

donor_list = Listbox(root, width=90)
donor_list.grid(row=7, column=0, columnspan=4, padx=10, pady=10)

# ---------------- RUN ---------------- #

connect_db()
view_donors()
root.mainloop()

import sqlite3

conn = sqlite3.connect("AnimalKingdom.db")
cursor = conn.cursor()

cursor.execute("""
CREATE TABLE IF NOT EXISTS Animals (
    ID INTEGER PRIMARY KEY AUTOINCREMENT,
    Name TEXT,
    Type TEXT
)
""")

animals = [
    ("Лев", "Ссавець"),
    ("Крокодил", "Плазун"),
    ("Орел", "Птах"),
    ("Морська черепаха", "Плазун"),
    ("Мавпа", "Ссавець")
]

cursor.executemany("INSERT INTO Animals (Name, Type) VALUES (?, ?)", animals)
conn.commit()

cursor.execute("UPDATE Animals SET Name = 'Сокіл' WHERE Name = 'Орел'")
conn.commit()

print("Тварини типу 'Ссавець':")
cursor.execute("SELECT * FROM Animals WHERE Type = 'Ссавець'")
for row in cursor.fetchall():
    print(row)

print("\nУсі тварини:")
cursor.execute("SELECT * FROM Animals")
for row in cursor.fetchall():
    print(row)

import sqlite3

# Створюємо або підключаємось до БД
conn = sqlite3.connect("AnimalKingdom.db")
cursor = conn.cursor()

# Створення таблиці
cursor.execute("""
CREATE TABLE IF NOT EXISTS Animals (
    ID INTEGER PRIMARY KEY AUTOINCREMENT,
    Name TEXT,
    Type TEXT
)
""")

# Вставка 5 тварин
animals = [
    ("Лев", "Ссавець"),
    ("Крокодил", "Плазун"),
    ("Орел", "Птах"),
    ("Морська черепаха", "Плазун"),
    ("Мавпа", "Ссавець")
]

cursor.executemany("INSERT INTO Animals (Name, Type) VALUES (?, ?)", animals)
conn.commit()

# 1. Змінити "Орел" → "Сокіл"
cursor.execute("UPDATE Animals SET Name = 'Сокіл' WHERE Name = 'Орел'")
conn.commit()

# 2. Вибрати всіх ссавців
print("Тварини типу 'Ссавець':")
cursor.execute("SELECT * FROM Animals WHERE Type = 'Ссавець'")
for row in cursor.fetchall():
    print(row)

print("\nУсі тварини:")
cursor.execute("SELECT * FROM Animals")
for row in cursor.fetchall():
    print(row)

conn.close()

conn.close()

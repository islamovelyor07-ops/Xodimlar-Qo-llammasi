"""Poliklinika xodimlari bazasi (SQLite + konsol menyu)."""
import sqlite3, os

BASE = os.path.dirname(os.path.abspath(__file__))
DB = os.path.join(BASE, "poliklinika.db")
KUNLAR = ["", "Dushanba", "Seshanba", "Chorshanba", "Payshanba", "Juma", "Shanba", "Yakshanba"]
TURLAR = ["shifokor", "hamshira", "qorovul", "oddiy ishchi", "ma'muriyat"]
REJIMLAR = ["5 kunlik", "6 kunlik", "Smenali", "Sutkalik (24/72)"]


def son(matn, default=None):
    s = input(matn).strip().replace(",", ".").replace(" ", "")
    return default if s == "" and default is not None else float(s)


def pul(x):
    return f"{int(x or 0):,}".replace(",", " ")


def ulanish():
    con = sqlite3.connect(DB)
    con.execute("PRAGMA foreign_keys = ON")
    con.row_factory = sqlite3.Row
    with open(os.path.join(BASE, "schema.sql"), encoding="utf-8") as f:
        con.executescript(f.read())
    # eski bazalarni yangilash (yangi ustunlar)
    def ustunlar(t): return [r[1] for r in con.execute(f"PRAGMA table_info({t})")]
    for t, u, d in [("lavozimlar", "shtat_soni", "INTEGER NOT NULL DEFAULT 1"),
                    ("lavozimlar", "stavka_oylik", "REAL NOT NULL DEFAULT 0"),
                    ("xodimlar", "ish_rejimi", "TEXT NOT NULL DEFAULT '5 kunlik'"),
                    ("xodimlar", "oylik_qolda", "REAL")]:
        if u not in ustunlar(t):
            con.execute(f"ALTER TABLE {t} ADD COLUMN {u} {d}")
    with open(os.path.join(BASE, "views.sql"), encoding="utf-8") as f:
        con.executescript(f.read())
    return con


def lavozim_qosh(con):
    nomi = input("Lavozim nomi (Terapevt, Qorovul, Farrosh...): ").strip()
    for i, t in enumerate(TURLAR, 1):
        print(f"  {i}. {t}")
    turi = TURLAR[int(input("Turi raqami: ")) - 1]
    shtat = int(son("Shtat bo'yicha xodimlar soni: "))
    oylik = son("1 stavka uchun oylik (so'm): ")
    con.execute("INSERT INTO lavozimlar(nomi, turi, shtat_soni, stavka_oylik) VALUES (?,?,?,?)",
                (nomi, turi, shtat, oylik))
    con.commit()
    print("Qo'shildi.")


def lavozim_tanla(con):
    rows = con.execute("SELECT * FROM lavozimlar ORDER BY nomi").fetchall()
    if not rows:
        print("Avval lavozim qo'shing (menyudan 1).")
        return None
    for r in rows:
        print(f"  {r['id']}. {r['nomi']} ({r['turi']}) - shtat: {r['shtat_soni']}, 1 stavka: {pul(r['stavka_oylik'])} so'm")
    return int(input("Lavozim raqami: "))


def lavozim_tahrir(con):
    lid = lavozim_tanla(con)
    if lid is None:
        return
    shtat = int(son("Yangi shtat soni: "))
    oylik = son("Yangi oylik (1 stavka, so'm): ")
    con.execute("UPDATE lavozimlar SET shtat_soni=?, stavka_oylik=? WHERE id=?", (shtat, oylik, lid))
    con.commit()
    print("Yangilandi.")


def rejim_tanla():
    for i, r in enumerate(REJIMLAR, 1):
        print(f"  {i}. {r}")
    print("  yoki o'zingiz yozing")
    s = input("Ish rejimi: ").strip()
    return REJIMLAR[int(s) - 1] if s.isdigit() and 1 <= int(s) <= len(REJIMLAR) else (s or REJIMLAR[0])


def xodim_qosh(con):
    lid = lavozim_tanla(con)
    if lid is None:
        return
    familiya = input("Familiya: ").strip()
    ism = input("Ism: ").strip()
    otasi = input("Otasining ismi: ").strip()
    stavka = son("Stavka (0.25 / 0.5 / 0.75 / 1): ")
    rejim = rejim_tanla()
    qolda = input("Oylik (bo'sh qoldirsangiz: lavozim oyligi x stavka): ").strip()
    qolda = float(qolda.replace(" ", "").replace(",", ".")) if qolda else None
    tel = input("Telefon: ").strip()
    con.execute("""INSERT INTO xodimlar(familiya, ism, otasining_ismi, lavozim_id, stavka, ish_rejimi, oylik_qolda, telefon)
                   VALUES (?,?,?,?,?,?,?,?)""", (familiya, ism, otasi, lid, stavka, rejim, qolda, tel))
    con.commit()
    print("Xodim qo'shildi.")


def royxat(con):
    rows = con.execute("SELECT * FROM xodim_oylik ORDER BY turi, fio").fetchall()
    print(f"\n{'ID':<4}{'F.I.Sh.':<26}{'Lavozim':<16}{'Stavka':<8}{'Rejim':<18}{'Oylik (so`m)':<14}Telefon")
    for r in rows:
        print(f"{r['id']:<4}{r['fio']:<26}{r['lavozim']:<16}{r['stavka']:<8}{r['ish_rejimi']:<18}{pul(r['oylik']):<14}{r['telefon'] or ''}")
    print(f"\nJami xodimlar: {len(rows)}")


def stavka_ozgartir(con):
    royxat(con)
    xid = int(input("Xodim ID: "))
    s = son("Yangi stavka: ")
    con.execute("UPDATE xodimlar SET stavka=? WHERE id=?", (s, xid))
    con.commit()
    print("Yangilandi.")


def rejim_ozgartir(con):
    royxat(con)
    xid = int(input("Xodim ID: "))
    con.execute("UPDATE xodimlar SET ish_rejimi=? WHERE id=?", (rejim_tanla(), xid))
    con.commit()
    print("Yangilandi.")


def jadval_qosh(con):
    royxat(con)
    xid = int(input("Xodim ID: "))
    for i in range(1, 8):
        print(f"  {i}. {KUNLAR[i]}")
    kun = int(input("Hafta kuni raqami: "))
    b = input("Boshlanish (08:00): ").strip()
    t = input("Tugash (14:00): ").strip()
    con.execute("""INSERT INTO ish_jadvali(xodim_id, hafta_kuni, boshlanish, tugash) VALUES (?,?,?,?)
                   ON CONFLICT(xodim_id, hafta_kuni) DO UPDATE SET boshlanish=excluded.boshlanish, tugash=excluded.tugash""",
                (xid, kun, b, t))
    con.commit()
    print("Jadval saqlandi.")


def jadval_korish(con):
    royxat(con)
    xid = int(input("Xodim ID: "))
    for r in con.execute("SELECT * FROM ish_jadvali WHERE xodim_id=? ORDER BY hafta_kuni", (xid,)):
        print(f"  {KUNLAR[r['hafta_kuni']]:<12}{r['boshlanish']} - {r['tugash']}")


def hisobot(con):
    print(f"\n{'LAVOZIM':<18}{'Shtat':<7}{'Haqiqiy':<9}{'Bo`sh':<7}{'Stavka':<8}Oylik fondi (so`m)")
    for r in con.execute("SELECT * FROM lavozim_hisobot ORDER BY turi, lavozim"):
        print(f"{r['lavozim']:<18}{r['shtat_soni']:<7}{r['haqiqiy_soni']:<9}{r['bosh_orin']:<7}{r['jami_stavka']:<8}{pul(r['oylik_fondi'])}")
    print(f"\n{'TUR':<18}{'Shtat':<7}{'Haqiqiy':<9}{'':<7}{'Stavka':<8}Oylik fondi (so`m)")
    for r in con.execute("SELECT * FROM hisobot"):
        print(f"{r['tur']:<18}{r['shtat_soni']:<7}{r['xodimlar_soni']:<9}{'':<7}{r['jami_stavka']:<8}{pul(r['oylik_fondi'])}")
    j = con.execute("""SELECT SUM(shtat_soni) sh, SUM(xodimlar_soni) x, ROUND(SUM(jami_stavka),2) s, SUM(oylik_fondi) o
                       FROM hisobot""").fetchone()
    print(f"{'JAMI':<18}{j['sh'] or 0:<7}{j['x'] or 0:<9}{'':<7}{j['s'] or 0:<8}{pul(j['o'])}")


def ochirish(con):
    royxat(con)
    xid = int(input("Ishdan ketgan xodim ID: "))
    con.execute("UPDATE xodimlar SET faol=0 WHERE id=?", (xid,))
    con.commit()
    print("Xodim faol emas deb belgilandi.")


MENYU = [
    ("Lavozim qo'shish (shtat soni va oylik bilan)", lavozim_qosh),
    ("Lavozim shtati va oyligini o'zgartirish", lavozim_tahrir),
    ("Xodim qo'shish", xodim_qosh),
    ("Xodimlar ro'yxati (stavka, rejim, oylik)", royxat),
    ("Stavkani o'zgartirish", stavka_ozgartir),
    ("Ish rejimini o'zgartirish", rejim_ozgartir),
    ("Ish jadvalini kiritish", jadval_qosh),
    ("Ish jadvalini ko'rish", jadval_korish),
    ("Hisobot (soni, stavka, oylik fondi)", hisobot),
    ("Xodimni ishdan bo'shatish", ochirish),
]


def main():
    con = ulanish()
    while True:
        print("\n=== POLIKLINIKA XODIMLARI BAZASI ===")
        for i, (nom, _) in enumerate(MENYU, 1):
            print(f"{i}. {nom}")
        print("0. Chiqish")
        tanlov = input("Tanlang: ").strip()
        if tanlov == "0":
            break
        try:
            MENYU[int(tanlov) - 1][1](con)
        except (ValueError, IndexError, sqlite3.Error) as e:
            print("Xatolik:", e)


if __name__ == "__main__":
    main()
PRAGMA foreign_keys = ON;

CREATE TABLE IF NOT EXISTS lavozimlar (
    id            INTEGER PRIMARY KEY AUTOINCREMENT,
    nomi          TEXT NOT NULL UNIQUE,
    turi          TEXT NOT NULL CHECK (turi IN ('shifokor','hamshira','qorovul','oddiy ishchi','ma''muriyat')),
    shtat_soni    INTEGER NOT NULL DEFAULT 1,     -- shtat bo'yicha nechta xodim kerak
    stavka_oylik  REAL    NOT NULL DEFAULT 0      -- 1 stavka uchun oylik (so'm)
);

CREATE TABLE IF NOT EXISTS xodimlar (
    id               INTEGER PRIMARY KEY AUTOINCREMENT,
    familiya         TEXT NOT NULL,
    ism              TEXT NOT NULL,
    otasining_ismi   TEXT,
    lavozim_id       INTEGER NOT NULL REFERENCES lavozimlar(id),
    stavka           REAL NOT NULL CHECK (stavka > 0 AND stavka <= 1.5),  -- 0.25, 0.5, 0.75, 1 ...
    ish_rejimi       TEXT NOT NULL DEFAULT '5 kunlik',
    oylik_qolda      REAL,            -- bo'sh bo'lsa: lavozim oyligi x stavka
    telefon          TEXT,
    ishga_kirgan     TEXT DEFAULT (date('now')),
    faol             INTEGER NOT NULL DEFAULT 1
);

CREATE TABLE IF NOT EXISTS ish_jadvali (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    xodim_id    INTEGER NOT NULL REFERENCES xodimlar(id) ON DELETE CASCADE,
    hafta_kuni  INTEGER NOT NULL CHECK (hafta_kuni BETWEEN 1 AND 7), -- 1=Dushanba ... 7=Yakshanba
    boshlanish  TEXT NOT NULL,
    tugash      TEXT NOT NULL,
    UNIQUE (xodim_id, hafta_kuni)
);
DROP VIEW IF EXISTS xodim_oylik;
CREATE VIEW xodim_oylik AS
SELECT x.id, x.familiya || ' ' || x.ism AS fio, l.nomi AS lavozim, l.turi,
       x.stavka, x.ish_rejimi, x.telefon,
       ROUND(COALESCE(x.oylik_qolda, l.stavka_oylik * x.stavka)) AS oylik
FROM xodimlar x JOIN lavozimlar l ON l.id = x.lavozim_id
WHERE x.faol = 1;

-- Lavozim bo'yicha: shtat, haqiqiy son, bo'sh o'rin, stavka, oylik fondi
DROP VIEW IF EXISTS lavozim_hisobot;
CREATE VIEW lavozim_hisobot AS
SELECT l.nomi AS lavozim, l.turi, l.shtat_soni,
       COUNT(o.id) AS haqiqiy_soni,
       l.shtat_soni - COUNT(o.id) AS bosh_orin,
       ROUND(COALESCE(SUM(o.stavka),0),2) AS jami_stavka,
       COALESCE(SUM(o.oylik),0) AS oylik_fondi
FROM lavozimlar l LEFT JOIN xodim_oylik o ON o.lavozim = l.nomi
GROUP BY l.id;

-- Tur bo'yicha (shifokor, qorovul, ...)
DROP VIEW IF EXISTS hisobot;
CREATE VIEW hisobot AS
SELECT turi AS tur, SUM(shtat_soni) AS shtat_soni, SUM(haqiqiy_soni) AS xodimlar_soni,
       ROUND(SUM(jami_stavka),2) AS jami_stavka, SUM(oylik_fondi) AS oylik_fondi
FROM lavozim_hisobot GROUP BY turi;
"""Namuna ma'lumotlar: python seed.py  (summalar faqat misol uchun)"""
from app import ulanish
con = ulanish()
lavozimlar = [  # nomi, turi, shtat, 1 stavka oylik
    ("Terapevt", "shifokor", 3, 6000000), ("Pediatr", "shifokor", 2, 6000000),
    ("Hamshira", "hamshira", 4, 3500000), ("Qorovul", "qorovul", 2, 2200000),
    ("Farrosh", "oddiy ishchi", 2, 2000000)]
for n, t, sh, o in lavozimlar:
    con.execute("INSERT OR IGNORE INTO lavozimlar(nomi, turi, shtat_soni, stavka_oylik) VALUES (?,?,?,?)", (n, t, sh, o))
lid = {r["nomi"]: r["id"] for r in con.execute("SELECT * FROM lavozimlar")}
data = [("Karimov","Aziz","Terapevt",1,"5 kunlik"), ("Rahimova","Dilnoza","Pediatr",0.75,"5 kunlik"),
        ("Yusupova","Malika","Hamshira",1,"Smenali"), ("Toshmatov","Bobur","Qorovul",0.5,"Sutkalik (24/72)"),
        ("Aliyeva","Zarina","Farrosh",0.25,"6 kunlik")]
for f, i, l, s, r in data:
    con.execute("INSERT INTO xodimlar(familiya, ism, lavozim_id, stavka, ish_rejimi) VALUES (?,?,?,?,?)", (f, i, lid[l], s, r))
con.commit()
print("Namuna ma'lumotlar qo'shildi.")


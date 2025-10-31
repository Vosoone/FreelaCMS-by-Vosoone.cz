# FreeLaCMS

Lehký CMS systém pro články, komentáře a uživatele, postavený na PHP + SQLite.  
Frontend je separátní a komunikuje s backendem pouze přes API.

---

## ⚡ Hlavní vlastnosti

- Správa článků, komentářů a uživatelů.
- Databáze **SQLite** – jediný soubor (`freelacms/db/freelacms.db`).
- Frontend mimo složku `freelacms/`, volá API pro zobrazení článků.
- Lehký editor článků pro admin panel.
- Obsah článků může obsahovat text, tabulky, obrázky, odkazy a srovnání (JSON nebo Markdown).

---

## 📂 Struktura projektu

```
freelacms/ # Backend + admin panel
├─ db/
│ └─ freelacms.db # SQLite databázový soubor
├─ src/
│ ├─ controllers/
│ │ ├─ ArticleController.php
│ │ ├─ CommentController.php
│ │ └─ UserController.php
│ ├─ models/
│ │ ├─ Article.php
│ │ ├─ Comment.php
│ │ └─ User.php
│ └─ routes/
│ └─ api.php # API pro frontend
└─ admin/
└─ index.php # Admin panel (editor článků)

frontend/ # Separátní frontend
├─ index.html # Hlavní stránka webu
├─ article.html # Stránka konkrétního článku
└─ js/app.js # Volání API a render článků
```

---

## 🗄️ Databázové tabulky (SQLite)

``` sql
CREATE TABLE users (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  username TEXT NOT NULL,
  password_hash TEXT NOT NULL,
  role TEXT NOT NULL
);

CREATE TABLE articles (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  title TEXT NOT NULL,
  content TEXT NOT NULL,        -- JSON/Markdown pro strukturovaný obsah
  author_id INTEGER,
  created_at TEXT NOT NULL,
  FOREIGN KEY(author_id) REFERENCES users(id)
);

CREATE TABLE comments (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  article_id INTEGER,
  user TEXT NOT NULL,
  content TEXT NOT NULL,
  created_at TEXT NOT NULL,
  FOREIGN KEY(article_id) REFERENCES articles(id)
); 
```
---

🌐 API Endpoints (pro frontend)
Seznam článků
GET /freelacms/src/routes/api.php?action=list
Vrací seznam článků (id, title, krátký popis).

Konkrétní článek + komentáře
GET /freelacms/src/routes/api.php?action=article&id={id}
Vrací celý článek včetně komentářů.

⚠️ Backend API je jen pro čtení. Tvorba článků probíhá přes admin panel.

📝 Formát obsahu článku
JSON struktura pro bloky:

``` json
{
  "blocks": [
    {"type":"paragraph","text":"Úvod článku..."},
    {"type":"table","rows":[["Hlavička1","Hlavička2"],["Data1","Data2"]]},
    {"type":"image","src":"/media/obrazek.png","alt":"Popis obrázku"},
    {"type":"comparison","items":["Možnost A","Možnost B"]}
  ]
}
```
Frontend načítá a vykresluje jednotlivé bloky podle typu.

---

🚀 Použití
Nahraj freelacms/ na server (PHP + SQLite).

Otevři admin/index.php a spravuj články.

Frontend (mimo složku freelacms/) načítá články přes API a vykresluje je.

API pouze čte data, zápis probíhá přes admin panel.

---

Autor: Vojta
Licence: Přísná, s uvedením autora a povinným sdílením změn (doporučeno AGPLv3 nebo vlastní přísná licence).

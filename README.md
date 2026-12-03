# תרגול 7 · שרת פתקים + אפליקציית Flutter

- `server/` · שרת FastAPI שמחזיק פתקים בזיכרון
- `notes_app/` · אפליקציית Flutter שמתחברת לשרת

## נקודות קצה

| שיטה | נתיב | מה עושה |
|------|------|---------|
| GET | `/notes` | כל הפתקים |
| GET | `/notes/{id}` | פתק אחד |
| POST | `/notes` | הוספת פתק |
| DELETE | `/notes/{id}` | מחיקת פתק (204, או 404 אם אין פתק כזה) |

## הרצה

**השרת:**

```bash
cd server
py run.py        # Windows
python3 run.py   # Mac / WSL
```

Swagger: http://127.0.0.1:8000/docs

**האפליקציה:**

```bash
cd notes_app
flutter pub get
flutter run -d chrome
```

במסך: רשימת הפתקים, שדה להוספת פתק, ופח ליד כל פתק למחיקה.

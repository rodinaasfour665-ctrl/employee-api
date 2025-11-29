# Employee Management API

Simple CRUD API to manage employees using Django REST Framework.

---

##  Tools Used
- Python 3.13
- Django
- Django REST Framework
- SQLite (default Django database)

---

## Database Schema

**Employee Table:**

| Field      | Type          |
|------------|---------------|
| id         | AutoField     |
| name       | CharField     |
| email      | EmailField    |
| phone      | CharField     |
| position   | CharField     |
| salary     | FloatField    |
| hire_date  | DateField     |

---

##  How to Run the Project:

1. Clone the repository:

```bash
git clone <repo_link>
cd <project_folder>
```
2. Create and activate a virtual environment:

```bash
python -m venv venv
# On Windows
venv\Scripts\activate
# On macOS/Linux
source venv/bin/activate
```
3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. Apply migrations:
```bash
python manage.py migrate
```
5. Run the server:
```bash
python manage.py runserver
```

6. API base URL:
```bash
http://127.0.0.1:8000/api/employees/
```
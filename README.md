# Python, FastAPI & Terminal Commands Cheat Sheet

## 📌 Virtual Environment (venv)

### Create a Virtual Environment

```bash
python -m venv venv
```

### Activate Virtual Environment

```bash
source venv/bin/activate
```

### Deactivate Virtual Environment

```bash
deactivate
```

---

## 📌 Package Management

### Install a Package

```bash
pip install package_name
```

Example:

```bash
pip install fastapi
pip install uvicorn
pip install sqlalchemy
```

### Install Multiple Packages

```bash
pip install fastapi uvicorn sqlalchemy
```

### Install Packages from requirements.txt

```bash
pip install -r requirements.txt
```

### Generate requirements.txt

```bash
pip freeze > requirements.txt
```

### List Installed Packages

```bash
pip list
```

### Upgrade a Package

```bash
pip install --upgrade package_name
```

---

## 📌 FastAPI Commands

### Run FastAPI Application

```bash
uvicorn blog.main:app --reload
```

### Run on a Custom Port

```bash
uvicorn blog.main:app --reload --port 8080
```

### Run on All Network Interfaces

```bash
uvicorn blog.main:app --reload --host 0.0.0.0
```

### Stop FastAPI Server

```bash
Ctrl + C
```

### Run Python Module

```bash
python -m blog.main
```

---

## 📌 FastAPI Documentation

### Swagger UI

```
http://127.0.0.1:8000/docs
```

### ReDoc Documentation

```
http://127.0.0.1:8000/redoc
```

---

## 📌 Directory Navigation

### Show Current Directory

```bash
pwd
```

### List Files and Folders

```bash
ls
```

### Detailed List

```bash
ls -l
```

### Show Hidden Files

```bash
ls -a
```

### Change Directory

```bash
cd folder_name
```

Example:

```bash
cd blog
```

### Move Back One Directory

```bash
cd ..
```

### Move Back Two Directories

```bash
cd ../..
```

### Go to Home Directory

```bash
cd ~
```

### Go to Desktop

```bash
cd ~/Desktop
```

### Go to Project Directory

```bash
cd ~/Desktop/FASTAPI
```

---

## 📌 Creating Files and Directories

### Create a Directory

```bash
mkdir folder_name
```

### Create Nested Directories

```bash
mkdir -p blog/routers
```

### Create a File

```bash
touch main.py
```

### Create Multiple Files

```bash
touch main.py database.py models.py schemas.py
```

---

## 📌 Project Structure Commands

### View Directory Tree

```bash
tree
```

### Install Tree Utility (macOS)

```bash
brew install tree
```

### Alternative Commands

```bash
find .
```

```bash
ls -R
```

---

## 📌 Python Commands

### Run a Python File

```bash
python main.py
```

### Open Python Interpreter

```bash
python
```

### Exit Python Interpreter

```python
exit()
```

### Check Python Version

```bash
python --version
```

### Locate Python Installation

```bash
which python
```

---

## 📌 Pip Commands

### Check Pip Version

```bash
pip --version
```

### Locate Pip Installation

```bash
which pip
```

---

## 📌 Git Commands

### Initialize Repository

```bash
git init
```

### Check Repository Status

```bash
git status
```

### Add All Files

```bash
git add .
```

### Commit Changes

```bash
git commit -m "Commit Message"
```

### View Commit History

```bash
git log
```

### Clone Repository

```bash
git clone REPOSITORY_URL
```

### Pull Latest Changes

```bash
git pull
```

### Push Changes

```bash
git push origin main
```

---

## 📌 Database Dependencies

### Install SQLAlchemy

```bash
pip install sqlalchemy
```

### Install PostgreSQL Driver

```bash
pip install psycopg2-binary
```

### Install MySQL Driver

```bash
pip install pymysql
```

---

## 📌 Environment & Debugging Commands

### View Environment Variables

```bash
env
```

### Check Active Python Environment

```bash
which python
```

### Check Installed Packages

```bash
pip list
```

---

# 🚀 FastAPI Project Setup from Scratch

```bash
# Create Project Folder
mkdir FASTAPI

# Enter Project Folder
cd FASTAPI

# Create Virtual Environment
python -m venv venv

# Activate Virtual Environment
source venv/bin/activate

# Install Dependencies
pip install fastapi uvicorn

# Create Application Folder
mkdir blog

# Create Required Files
touch blog/__init__.py
touch blog/main.py

# Run FastAPI Server
uvicorn blog.main:app --reload
```

---

# ⭐ Most Frequently Used Commands

```bash
cd ~/Desktop/FASTAPI

source venv/bin/activate

pip install -r requirements.txt

uvicorn blog.main:app --reload

pwd

ls

cd ..

mkdir folder_name

touch filename.py

git status

git add .

git commit -m "message"

git push
```

---

# 🔥 Commands Every FastAPI Developer Should Memorize

```bash
pwd
ls
cd
cd ..
source venv/bin/activate
deactivate
pip install package_name
pip freeze > requirements.txt
uvicorn blog.main:app --reload
python -m package.module
git status
```

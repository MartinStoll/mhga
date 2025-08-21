# 🚀 GitHub Upload Anleitung

## Schritt-für-Schritt Anleitung zum Hochladen auf GitHub

### 1. GitHub Repository erstellen

1. **Gehe zu GitHub.com** und melde dich in deinem Account an
2. **Klicke auf das "+" Symbol** oben rechts und wähle "New repository"
3. **Fülle die Felder aus:**
   - **Repository name**: `hamburg-activities-guide` (oder einen anderen Namen)
   - **Description**: `Make Hamburg Great Again - Intelligent activity guide for Hamburg tourists`
   - **Wähle "Public"** (damit andere das Projekt sehen können)
   - **Lass alle anderen Optionen unmarkiert**
4. **Klicke auf "Create repository"**

### 2. Git Repository lokal initialisieren

Öffne die Kommandozeile (PowerShell) im Projektordner und führe diese Befehle aus:

```bash
# Git Repository initialisieren
git init

# Alle Dateien zum Staging-Bereich hinzufügen
git add .

# Ersten Commit erstellen
git commit -m "Initial commit: Hamburg Activities Guide - Make Hamburg Great Again"

# GitHub Repository als Remote hinzufügen (ersetze USERNAME und REPO-NAME)
git remote add origin https://github.com/USERNAME/REPO-NAME.git

# Code auf GitHub hochladen
git branch -M main
git push -u origin main
```

### 3. Alternative: GitHub Desktop verwenden

Falls du GitHub Desktop installiert hast:

1. **GitHub Desktop öffnen**
2. **"Add an Existing Repository from your hard drive"** wählen
3. **Projektordner auswählen** (`C:\Users\mstoll\Desktop\create\mhga`)
4. **"Create Repository"** klicken
5. **Repository-Name eingeben** und auf "Create Repository" klicken
6. **"Publish repository"** klicken
7. **Repository-Einstellungen bestätigen** und auf "Publish Repository" klicken

### 4. Nach dem Upload

Nach dem erfolgreichen Upload kannst du:

1. **GitHub Pages aktivieren** (für Live-Demo):
   - Gehe zu Repository-Einstellungen
   - Scrolle zu "Pages"
   - Wähle "Deploy from a branch"
   - Wähle "main" Branch
   - Klicke "Save"

2. **README.md anpassen** (falls gewünscht):
   - Klicke auf die README.md Datei
   - Klicke auf das Stift-Symbol zum Bearbeiten
   - Änderungen vornehmen
   - "Commit changes" klicken

### 5. Projekt teilen

Dein Projekt ist jetzt verfügbar unter:
- **Repository**: `https://github.com/USERNAME/REPO-NAME`
- **Live Demo** (falls GitHub Pages aktiviert): `https://USERNAME.github.io/REPO-NAME`

### 6. Nützliche Git-Befehle für die Zukunft

```bash
# Änderungen anzeigen
git status

# Änderungen hinzufügen
git add .

# Commit erstellen
git commit -m "Beschreibung der Änderungen"

# Auf GitHub hochladen
git push

# Neueste Änderungen herunterladen
git pull
```

---

**Tipp**: Falls du Probleme mit der Authentifizierung hast, erstelle ein Personal Access Token auf GitHub unter Settings > Developer settings > Personal access tokens. 
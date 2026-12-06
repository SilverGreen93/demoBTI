# Demo Proiect BTI 2026

Un proiect Python minimal care afișează mesajul `Demo Proiect BTI 2026`.

## Cerințe

- Python 3.9 sau o versiune mai nouă
- `venv` (inclus implicit în Python 3)

Verifică versiunea instalată:

```bash
python --version
```

## Crearea unui mediu virtual (venv)

### Windows (PowerShell)

```powershell
# 1. Creează mediul virtual în folderul .venv
python -m venv .venv

# 2. Activează mediul virtual
.\.venv\Scripts\Activate.ps1

# Dacă primești o eroare de politici de execuție, rulează o singură dată:
# Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
```

### Windows (Command Prompt)

```bat
python -m venv .venv
.venv\Scripts\activate.bat
```

### macOS / Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
```

După activare, promptul terminalului va fi prefixat cu `(.venv)`.

## Instalarea dependențelor

Proiectul nu are dependențe externe. Dacă vei adăuga unele, instalează-le astfel:

```bash
pip install -r requirements.txt
```

## Rularea proiectului

```bash
python main.py
```

Rezultat așteptat:

```
Demo Proiect BTI 2026
```

## Oprirea mediului virtual

```bash
deactivate
```

## Structura proiectului

```
.
├── main.py            # Punctul de intrare al aplicației
├── requirements.txt   # Dependențe (momentan gol)
├── .gitignore         # Fișiere ignorate de Git
└── README.md          # Acest fișier
```

# Programadores para la Paz – Semana 2 Día 5

## Project Overview
A static HTML web project for a community participation form activity. Students build and adjust a basic web form applying accessibility criteria, clear language, data minimization, and responsible information verification.

## Structure
- `semana2/` — Main project folder students work in
  - `index.html` — The participation form (Formulario Participa)
  - `styles.css` — Styles for the form
  - `checklist-accesibilidad.txt` — Accessibility checklist
  - `reflexion-verificacion.txt` — Responsible verification reflection
- `instrucciones/` — Activity guide
  - `guia-practica-semana2-dia5.txt` — Practical guide for the activity
- `README.md` — Project instructions including Git workflow for students

## Running the App
The app is served as a static site using Python's built-in HTTP server:
```
python3 -m http.server 5000 --directory semana2
```
Runs on port 5000.

## Deployment
Configured as a **static** deployment with `publicDir: "semana2"`.

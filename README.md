# Florian Hafner — Portfolio (Astro)

Dieses Repository enthält die persönliche Portfolio-Website von Florian Hafner, gebaut mit Astro und einzelnen React-Komponenten.

Kurz: statische Seite (Astro) • Tailwind CSS • kleine React-Komponenten für interaktive Teile

---

## Features

- Statische Seiten mit Astro
- Wiederverwendbare React-/JSX-Komponenten
- Projektfilter (Kategorie-Filter)
- Dark / Light Theme mit persistierendem Toggle
- Zertifikate und Lebenslauf zum direkten Download

---

## Verwendete Technologien

- Astro
- React (für einzelne UI-Komponenten)
- Tailwind CSS
- Vite (Build- & Dev-Server)

---

## 📂 Projektstruktur



## 🚀 Project Structure

Inside of your Astro project, you'll see the following folders and files:

```text
/
├── public/
│ └── images/ # Recursos estáticos
├── src/
│ ├── components/ # Componentes reutilizables
│ ├── layouts/ # Layout base
│ ├── pages/ # Hauptseiten (index, projekte, etc.)
│ ├── scripts/ # JS para interactividad (filtro, animaciones)
│ ├── styles/ # CSS global o módulos
│ └── data/ # Daten (projekte, erfahrung)
└── astro.config.mjs
```

To learn more about the folder structure of an Astro project, refer to [our guide on project structure](https://docs.astro.build/en/basics/project-structure/).

## 🧞 Commands

All commands are run from the root of the project, from a terminal:

| Command                   | Action                                           |
| :------------------------ | :----------------------------------------------- |
| `npm install`             | Installs dependencies                            |
| `npm run dev`             | Starts local dev server at `localhost:4321`      |
| `npm run build`           | Build your production site to `./dist/`          |
| `npm run preview`         | Preview your build locally, before deploying     |
| `npm run astro ...`       | Run CLI commands like `astro add`, `astro check` |
| `npm run astro -- --help` | Get help using the Astro CLI                     |

---
![Portfolio](https://github.com/user-attachments/assets/8c01d06f-2d36-46c1-a3ff-a6f7bf73ab67)


## Wie du deinen Lebenslauf und Zertifikate hinzufügst

- Lege deine PDF-Version des Lebenslaufs in `public/` mit dem Namen `Florian_Hafner_CV.pdf` ab. Der Download-Link auf der About-Seite verweist auf `/Florian_Hafner_CV.pdf`.
- Lege deine Zertifikatsbilder in `src/assets/img/` mit den Namen `cert-cybersecurity.png` und `cert-iot.png` (oder passe die Referenzen in `src/components/about/certificates.astro` an).

Nach dem Hinzufügen der Dateien starte die Dev-Umgebung:

```powershell
npm install
npm run dev
```

Öffne anschließend `http://localhost:4321/about` um die Änderungen zu prüfen.



# 🎨 Interactive CV Template - Angular 17

<div align="center">

![Angular](https://img.shields.io/badge/Angular-17-DD0031?style=for-the-badge&logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.4-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)

**Template profesional de CV interactivo con tema oscuro/claro, i18n y exportación a PDF**

[English](#english) | [Español](#español)

</div>

---

## 📸 Screenshots

<div align="center">

### Tema Claro
![Tema Claro](docs/screenshots/light-theme.png)

### Tema Oscuro
![Tema Oscuro](docs/screenshots/dark-theme.png)

### Vista Móvil
<img src="docs/screenshots/mobile-view.png" alt="Vista Móvil" width="300">

### Exportación PDF
![PDF Export](docs/screenshots/pdf-export.png)

</div>

---

## Español

### 📋 Descripción

Template moderno y profesional de currículum vitae interactivo desarrollado con Angular 17. Incluye cambio de tema, traducción automática entre español e inglés, y exportación optimizada a PDF.

Perfecto para desarrolladores, diseñadores y profesionales tech que quieren destacar con un CV digital moderno y funcional.

### ✨ Características

- 🌓 **Tema Oscuro/Claro**: Alternancia suave entre temas con persistencia
- 🌍 **Bilingüe**: Español e inglés con cambio instantáneo
- 📄 **Exportación PDF**: Optimizado para impresión profesional en 2 páginas
- 🎨 **Diseño Moderno**: Paleta de colores Midnight con degradados
- 📱 **Totalmente Responsive**: Adaptado para móvil, tablet y escritorio
- ⚡ **Angular 17**: Componentes standalone, últimas características
- 💾 **Persistencia**: Guarda automáticamente tema e idioma
- 🔤 **Fuentes Google**: Poppins y Montserrat
- ✨ **Iconos Font Awesome**: Más de 1000 iconos disponibles
- 🖨️ **Print-Friendly**: Estilos específicos para impresión perfecta

### 🚀 Inicio Rápido

```bash
# 1. Clonar el repositorio
git clone https://github.com/Arjones97/interactive-cv-template.git
cd interactive-cv-template

# 2. Instalar dependencias
npm install

# 3. Personalizar con tus datos
# Edita: src/assets/i18n/es.json y en.json

# 4. Iniciar servidor de desarrollo
npm start

# 5. Abrir en navegador
# http://localhost:4200
```

### 📝 Personalización

**¡Es muy fácil! Solo edita archivos JSON:**

1. **Datos personales**: Edita `src/assets/i18n/es.json`
2. **Traducción inglés**: Edita `src/assets/i18n/en.json`
3. **Colores (opcional)**: Edita `src/styles.css`

👉 **[Ver guía detallada de personalización](PERSONALIZACION.md)**

#### Estructura de datos:

```json
{
  "header": {
    "name": "Tu Nombre",
    "title": "Tu Cargo",
    "email": "email@ejemplo.com",
    "phone": "+34 XXX XXX XXX",
    "location": "Ciudad, País",
    "linkedin": "tu-linkedin",
    "github": "tu-github"
  },
  "experience": { ... },
  "education": { ... },
  "skills": { ... },
  "languages": { ... }
}
```

### 🛠️ Tecnologías

| Categoría | Tecnologías |
|-----------|-------------|
| **Framework** | Angular 17.3.17, TypeScript 5.4 |
| **Internacionalización** | @ngx-translate/core v17 |
| **Estilos** | CSS Variables, Responsive Design |
| **Iconos** | Font Awesome 7.1.0 |
| **Fuentes** | Google Fonts (Poppins, Montserrat) |

### 📂 Estructura del Proyecto

```
interactive-cv-template/
├── src/
│   ├── app/
│   │   ├── app.component.ts      # Lógica principal
│   │   ├── app.component.html    # Estructura HTML
│   │   ├── app.component.css     # Estilos del componente
│   │   └── app.config.ts         # Configuración i18n
│   ├── assets/
│   │   └── i18n/
│   │       ├── es.json           # 👈 EDITA AQUÍ (Español)
│   │       └── en.json           # 👈 EDITA AQUÍ (Inglés)
│   └── styles.css                # Estilos globales y temas
├── LICENSE                        # Licencia MIT
├── PERSONALIZACION.md            # Guía de personalización
└── README.md                     # Este archivo
```

### 🎨 Personalizar Colores

Edita las variables CSS en `src/styles.css`:

```css
:root {
  --midnight-dark: #2c3e50;    /* Color principal oscuro */
  --midnight-light: #3498db;   /* Color de acento */
  --accent-primary: #3498db;   /* Color de énfasis */
}
```

### 🖨️ Exportar a PDF

1. Click en botón "Descargar PDF"
2. Se abre diálogo de impresión
3. Selecciona "Guardar como PDF"
4. **Recomendado**: Desmarcar "Encabezados y pies de página"
5. ¡Listo! PDF profesional de 2 páginas

### 📦 Comandos Disponibles

```bash
npm start          # Servidor de desarrollo (puerto 4200)
npm run build      # Compilar para producción
npm test           # Ejecutar tests
npm run watch      # Compilar en modo watch
```

### 🎯 Casos de Uso

✅ Desarrolladores web buscando un CV moderno  
✅ Diseñadores que quieren mostrar su trabajo  
✅ Profesionales tech con experiencia internacional  
✅ Freelancers que necesitan CV en múltiples idiomas  
✅ Estudiantes que quieren destacar en procesos de selección  

### 🤝 Contribuciones

¡Las contribuciones son bienvenidas! Si tienes ideas para mejorar el template:

1. Fork el proyecto
2. Crea una rama (`git checkout -b feature/mejora`)
3. Commit tus cambios (`git commit -m 'Agrega nueva característica'`)
4. Push a la rama (`git push origin feature/mejora`)
5. Abre un Pull Request

### 📜 Licencia

Este proyecto está bajo la Licencia MIT. Ver archivo [LICENSE](LICENSE) para más detalles.

Esto significa que puedes:
- ✅ Usar comercialmente
- ✅ Modificar
- ✅ Distribuir
- ✅ Uso privado

### ⭐ Agradecimientos

- Diseño inspirado en la paleta Midnight
- Fuentes de [Google Fonts](https://fonts.google.com/)
- Iconos de [Font Awesome](https://fontawesome.com/)
- Framework [Angular](https://angular.io/)

### 📧 Contacto

¿Dudas o sugerencias?

- 📫 Abre un [Issue](https://github.com/Arjones97/interactive-cv-template/issues)
- 💬 Comparte tu CV creado con este template
- ⭐ Da una estrella si te fue útil

### 🗺️ Roadmap

- [ ] Generador interactivo de datos
- [ ] Más temas de color predefinidos
- [ ] Exportación a Word
- [ ] Panel de administración
- [ ] Integración con LinkedIn API
- [ ] Múltiples layouts

---

## English

### 📋 Description

Modern and professional interactive resume template built with Angular 17. Features theme switching, automatic translation between Spanish and English, and optimized PDF export.

Perfect for developers, designers, and tech professionals who want to stand out with a modern and functional digital resume.

### ✨ Features

- 🌓 **Dark/Light Theme**: Smooth theme switching with persistence
- 🌍 **Bilingual**: Spanish and English with instant switching
- 📄 **PDF Export**: Optimized for professional 2-page printing
- 🎨 **Modern Design**: Midnight color palette with gradients
- 📱 **Fully Responsive**: Adapted for mobile, tablet, and desktop
- ⚡ **Angular 17**: Standalone components, latest features
- 💾 **Persistence**: Automatically saves theme and language
- 🔤 **Google Fonts**: Poppins and Montserrat
- ✨ **Font Awesome Icons**: Over 1000 icons available
- 🖨️ **Print-Friendly**: Specific styles for perfect printing

### 🚀 Quick Start

```bash
# 1. Clone repository
git clone https://github.com/Arjones97/interactive-cv-template.git
cd interactive-cv-template

# 2. Install dependencies
npm install

# 3. Customize with your data
# Edit: src/assets/i18n/es.json and en.json

# 4. Start development server
npm start

# 5. Open in browser
# http://localhost:4200
```

### 📝 Customization

**It's very easy! Just edit JSON files:**

1. **Personal data**: Edit `src/assets/i18n/en.json`
2. **Spanish translation**: Edit `src/assets/i18n/es.json`
3. **Colors (optional)**: Edit `src/styles.css`

👉 **[See detailed customization guide](PERSONALIZACION.md)**

### 🛠️ Tech Stack

| Category | Technologies |
|----------|-------------|
| **Framework** | Angular 17.3.17, TypeScript 5.4 |
| **Internationalization** | @ngx-translate/core v17 |
| **Styling** | CSS Variables, Responsive Design |
| **Icons** | Font Awesome 7.1.0 |
| **Fonts** | Google Fonts (Poppins, Montserrat) |

### 📦 Available Commands

```bash
npm start          # Development server (port 4200)
npm run build      # Build for production
npm test           # Run tests
npm run watch      # Build in watch mode
```

### 📜 License

This project is licensed under the MIT License. See [LICENSE](LICENSE) file for details.

You can:
- ✅ Commercial use
- ✅ Modification
- ✅ Distribution
- ✅ Private use

### 📧 Contact

Questions or suggestions?

- 📫 Open an [Issue](https://github.com/Arjones97/interactive-cv-template/issues)
- 💬 Share your CV created with this template
- ⭐ Give a star if you found it useful

---

<div align="center">

**Made with ❤️ using Angular 17**

⭐ Star this repo if you find it useful!

</div>

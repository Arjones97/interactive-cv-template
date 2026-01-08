# 📝 Guía de Personalización - CV Interactivo

Esta guía te ayudará a personalizar tu CV paso a paso. Es muy sencillo, solo necesitas editar archivos JSON.

## 🎯 Pasos Rápidos

### 1️⃣ Edita tus Datos Personales

**Archivo: `src/assets/i18n/es.json`** (Versión en español)

```json
{
  "header": {
    "name": "Tu Nombre Completo",           // ← Reemplaza con tu nombre
    "title": "Tu Título Profesional",       // ← Tu cargo o especialidad
    "email": "tu.email@ejemplo.com",        // ← Tu email
    "phone": "+34 XXX XXX XXX",             // ← Tu teléfono
    "location": "Tu Ciudad, País",          // ← Tu ubicación
    "linkedin": "linkedin.com/in/tu-usuario", // ← URL de tu LinkedIn
    "github": "github.com/tu-usuario"       // ← URL de tu GitHub
  }
}
```

### 2️⃣ Edita tu Perfil Profesional

```json
{
  "profile": {
    "description": "Escribe aquí una descripción de 3-4 líneas sobre ti, tu experiencia y especialización..."
  }
}
```

### 3️⃣ Agrega tu Experiencia Profesional

Puedes agregar tantos trabajos como quieras. Copia este bloque:

```json
{
  "experience": {
    "items": [
      {
        "position": "Desarrollador Frontend",      // Tu cargo
        "company": "Empresa XYZ",                  // Nombre empresa
        "location": "Madrid, España",              // Ubicación
        "period": "Ene 2023 - Presente",           // Período
        "description": "Breve descripción...",     // Responsabilidades
        "achievements": [                          // Logros (3-5)
          "Logro número 1",
          "Logro número 2",
          "Logro número 3"
        ],
        "technologies": [                          // Tecnologías usadas
          "Angular", "TypeScript", "RxJS"
        ]
      }
      // Puedes agregar más trabajos aquí...
    ]
  }
}
```

### 4️⃣ Agrega tu Formación Académica

```json
{
  "education": {
    "items": [
      {
        "degree": "Ingeniería en Informática",
        "institution": "Universidad de Madrid",
        "location": "Madrid, España",
        "period": "2018 - 2022",
        "description": "Especialización en desarrollo web..."
      }
    ]
  }
}
```

### 5️⃣ Personaliza tus Habilidades

```json
{
  "skills": {
    "frontend": {
      "title": "Frontend",
      "items": ["Angular", "React", "Vue.js", "HTML5", "CSS3"]
    },
    "backend": {
      "title": "Backend",
      "items": ["Node.js", "Express", "MongoDB", "PostgreSQL"]
    },
    "database": {
      "title": "Bases de Datos",
      "items": ["MySQL", "MongoDB", "Redis"]
    },
    "tools": {
      "title": "Herramientas",
      "items": ["Git", "Docker", "Jenkins", "Jira"]
    },
    "design": {
      "title": "Diseño",
      "items": ["Figma", "UI/UX", "Responsive Design"]
    }
  }
}
```

### 6️⃣ Agrega tus Idiomas

```json
{
  "languages": {
    "items": [
      {
        "name": "Español",
        "level": "Nativo"
      },
      {
        "name": "Inglés",
        "level": "C1 - Avanzado"
      }
    ]
  }
}
```

### 7️⃣ Repite para la Versión en Inglés

**Archivo: `src/assets/i18n/en.json`**

Traduce todo el contenido al inglés siguiendo la misma estructura.

## 🎨 Personalización Opcional

### Cambiar Colores del Tema

**Archivo: `src/styles.css`**

```css
:root {
  /* Cambia estos valores para personalizar los colores */
  --midnight-dark: #2c3e50;      /* Color oscuro principal */
  --midnight-light: #3498db;     /* Color claro/acento */
  --accent-primary: #3498db;     /* Color de acentos */
}
```

### Niveles de Idioma Comunes

- **A1-A2**: Básico
- **B1-B2**: Intermedio
- **C1-C2**: Avanzado
- **Nativo**: Lengua materna

## ✅ Checklist de Personalización

- [ ] Datos personales en `es.json` (header)
- [ ] Perfil profesional en `es.json`
- [ ] Experiencia profesional en `es.json`
- [ ] Formación académica en `es.json`
- [ ] Habilidades técnicas en `es.json`
- [ ] Idiomas en `es.json`
- [ ] Traducción completa a inglés en `en.json`
- [ ] (Opcional) Colores personalizados en `styles.css`

## 🚀 Probar tus Cambios

1. Guarda todos los archivos
2. Ejecuta: `npm start`
3. Abre: `http://localhost:4200`
4. Revisa que todo se vea bien
5. Prueba cambiar el tema (oscuro/claro)
6. Prueba cambiar el idioma (ES/EN)
7. Prueba descargar el PDF

## 💡 Consejos

- **Mantén la consistencia**: Usa el mismo formato de fechas en toda la experiencia
- **Sé específico**: Menciona tecnologías y logros concretos
- **Sé conciso**: Cada sección debe ser clara y directa
- **Revisa ortografía**: Especialmente en ambos idiomas
- **Prueba el PDF**: Asegúrate de que todo se ve bien al imprimir

## ❓ ¿Problemas?

Si algo no funciona:
1. Verifica que la sintaxis JSON sea correcta (comas, llaves, corchetes)
2. Usa un validador JSON online si tienes dudas
3. Revisa la consola del navegador para ver errores

## 📧 Soporte

Si tienes dudas, puedes:
- Revisar el README.md principal
- Abrir un issue en GitHub
- Consultar la documentación de Angular

---

¡Disfruta de tu nuevo CV interactivo! 🎉

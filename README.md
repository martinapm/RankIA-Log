# 🎬 RankIA Log

> Tu diario personal de películas y series.

RankIA Log es una plataforma web inspirada en Letterboxd que permite a los usuarios registrar, valorar y reseñar el contenido audiovisual que consumen. Con un sistema de recomendaciones personalizado basado en preferencias, listas organizadas y un perfil de usuario completo, RankIA Log es el compañero perfecto para los amantes del cine y las series.

---

## 🚀 Funcionalidades principales

- **Catálogo** — Explora miles de películas y series gracias a la integración con la API de TMDB
- **Reseñas** — Valora y comenta el contenido que has visto con un sistema de puntuación de 1 a 5 estrellas
- **Listas** — Organiza tu contenido en listas de Viendo, Pendiente, Completado y listas personalizadas
- **Sugerencias** — Recibe recomendaciones personalizadas basadas en tus preferencias y hábitos de consumo
- **Perfil** — Consulta tus estadísticas, favoritos y historial de reseñas
- **Autenticación completa** — Registro con verificación de email, inicio de sesión, recuperación de contraseña y ajustes de cuenta

---

## 🛠️ Stack tecnológico

| Capa | Tecnología |
|------|-----------|
| Frontend | Angular 20 (Standalone Components, Signals) |
| Backend | PHP 8.2 (API REST) |
| Base de datos | MySQL 8 |
| API externa | TMDB (The Movie Database) |
| Email | PHPMailer + SMTP |
| Estilos | CSS custom con variables (dark theme) |

---

## 📁 Estructura del proyecto

```text
RankIA-Log/
├── frontend/          
│   └── src/app/
│       ├── core/      
│       ├── features/  
│       ├── layout/    
│       └── shared/    
└── backend/           
├── app/
│   ├── controllers/
│   ├── models/
│   ├── services/
│   └── middleware/
└── routes/
```

---

## ⚙️ Instalación local

### Requisitos
- XAMPP (Apache + MySQL + PHP 8.2)
- Node.js 20+
- Angular CLI 20

### Backend
1. Clona el repositorio en `C:/xampp/htdocs/RankIA-Log`
2. Importa la base de datos desde `/database/rankia_log.sql`
3. Configura las credenciales en `/backend/config/`
4. Inicia Apache y MySQL desde el panel de XAMPP

### Frontend
```bash
cd frontend
npm install
ng serve
```

Abre `http://localhost:4200` en tu navegador.

---

## 👥 Equipo

| Rol | Nombre |
|-----|--------|
| Frontend | [@martinapm](https://github.com/martinapm) |
| Backend | [@AriKILLER](https://github.com/AriKILLER) | |

---

## 📄 Licencia

Proyecto académico desarrollado como Trabajo de Fin de Ciclo del Grado Superior de Desarrollo de Aplicaciones Web (DAW) en el **Instituto Foc**.

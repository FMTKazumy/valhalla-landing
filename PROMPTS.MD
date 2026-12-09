# Registro de uso de Inteligencia Artificial (PROMPTS.md)

Durante el desarrollo de la landing page de **Valhalla**, utilicé asistencia de IA como apoyo técnico y de revisión siguiendo buenas prácticas:

## 1. Prompts principales utilizados
- **Integración de recursos locales:** *"Cómo reemplazar una ilustración SVG por una imagen descargada localmente respetando proporciones y border-radius de 24px en CSS."*
- **Flujo de trabajo con Git:** *"Cómo estructurar ramas, commits convencionales y Pull Requests hacia main en GitHub."*
- **Revisión semántica y de accesibilidad:** *"Validación de etiquetas HTML5 semánticas, acordeones nativos con details/summary y formularios accesibles sin JavaScript."*
- **Integración de Tailwind CSS v3 (Plus A):** *"Cómo configurar Tailwind CSS v3.4.17 por CDN desactivando preflight para no afectar estilos vanilla existentes."*
- **Estilos Mobile-First:** *"Estructura de tokens CSS (:root), validación nativa de formularios (:invalid) y diseño responsivo para 375px y 1440px."*

## 2. Decisiones tomadas y ajustes manuales
- Verifiqué y corregí manualmente todos los textos oficiales, enlaces internos del menú (`#home`, `#about`, `#services`, `#faq`, `#testimonials`, `#pricing`) y rutas de imágenes locales en `img/`.
- Descargué y optimicé las imágenes de la sección Nosotros y los avatares de Testimonios desde Unsplash dentro del repositorio local.
- Ajusté las clases de Tailwind en la sección de precios (`box-border`, `no-underline`, `list-none p-0`) tras probar visualmente en el navegador que los botones no se desbordaran al desactivar `preflight`.

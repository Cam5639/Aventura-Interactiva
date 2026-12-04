# Aventura Interactiva para la Educación Ambiental

Aplicación web gamificada para estudiantes, especialmente niños en edad escolar, que enseña a separar correctamente los residuos mediante un juego.

Proyecto del curso **Gestión del Desarrollo Multimedia (213045)** · Grupo 213045_2 · Escuela de Ciencias Básicas, Tecnología e Ingeniería (ECBTI) · Universidad Nacional Abierta y a Distancia – UNAD · 2026.

## Equipo

| Integrante | Rol Scrum |
| --- | --- |
| María Camila Pulido Herrera | Scrum Master |
| Andrés Rocha Galeano | Developer |

## Funcionalidades

| Pantalla | Historia de usuario | Qué hace |
| --- | --- | --- |
| Inicio | GDM-4, GDM-5 | Nombre, logo, mascota y botón para comenzar |
| Menú | GDM-6, GDM-10, GDM-12 | Botones grandes con íconos; diseño responsive y textos legibles |
| Clasifica los residuos | GDM-17 | Arrastrar (o tocar para elegir) 8 residuos hacia 3 canecas, con retroalimentación inmediata y resultados al final (aciertos, errores y tiempo) |
| Aprende a reciclar | GDM-7, GDM-8 | Texto corto e íconos de cada tipo de residuo |
| Sobre el proyecto | GDM-9 | Descripción y créditos |
| Más juegos | GDM-11 | Aviso de "Próximamente" |

### Accesibilidad

- Se puede usar con mouse, con el dedo y con teclado (Tab para moverse, Enter para elegir).
- Zonas táctiles de más de 48 × 48 px.
- Textos de al menos 16 px y foco visible en todos los controles.
- Respeta la preferencia del sistema de reducir animaciones y tiene tema claro y oscuro.

## Estructura del repositorio

```
aventura-interactiva/
├── index.html          ← portafolio digital (Fase 5)
├── prototipo.html      ← la aplicación completa (HTML, CSS y JavaScript en un solo archivo)
├── reunion-teams.jpg   ← evidencia de la reunión de integración
└── README.md
```

Una vez publicado en GitHub Pages:

- Portafolio: `https://SU-USUARIO.github.io/aventura-interactiva/`
- Prototipo: `https://SU-USUARIO.github.io/aventura-interactiva/prototipo.html`

## Cómo abrirlo en el computador

Descargue los archivos y abra `index.html` (portafolio) o `prototipo.html` (juego) en el navegador.

## Cómo publicarlo en GitHub Pages

1. En GitHub, cree un repositorio público llamado `aventura-interactiva`.
2. Use **Add file → Upload files** y seleccione los 4 archivos (`index.html`, `prototipo.html`, `reunion-teams.jpg`, `README.md`). Luego haga clic en **Commit changes**.
3. Vaya a **Settings → Pages**.
4. En **Branch**, elija `main` y la carpeta `/ (root)`, y haga clic en **Save**.
5. Espere 1 o 2 minutos y abra los enlaces de arriba.

## Cómo modificar el juego

Los residuos están en la lista `ITEMS`, dentro del `<script>` al final de `prototipo.html`. Para agregar uno, añada una línea con su nombre, su tipo (`papel`, `plastico` u `organico`) y el ícono que usa. Los íconos se dibujan como símbolos SVG en `prototipo.html`.

## Declaración de uso de IA

Durante el sprint de la Fase 3 (12 al 25 de octubre de 2026) no se alcanzó a construir un producto funcional. En la Fase 5, como primer paso de la acción de mejora "Construir y probar el producto", el equipo desarrolló este prototipo a partir de sus historias de usuario, criterios de aceptación y diseño, y se apoyó en herramientas de inteligencia artificial para agilizar su construcción y cumplir con los tiempos de entrega. Incorpora la mejora de UX/UI planteada en la Fase 4.

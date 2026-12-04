# Check List · Apple Shop Core · Falabella Costanera

Check list diario de tienda y Gantt de cobertura para la temporada diciembre 2026 – febrero 2027:
Navidad (diciembre), Vacaciones (enero) y Back to School (febrero).

## Qué incluye
- **Resumen:** cumplimiento de la temporada, línea de tiempo por Seasonality, cumplimiento por semana, por tarea y por responsable, y equipo en piso por mes.
- **Hoy:** tareas del día para marcar desde el iPhone, con responsable y botón **!** para reportar incidencias.
- **Meses:** Gantt desplegable de diciembre, enero y febrero, con tareas, días peak, vacaciones y días libres de las 15 personas del equipo.
- **Equipo:** días libres, vacaciones, frecuencia de cada tarea y rotación de responsables.
- **Reporte:** cumplimiento semanal, con PDF y resumen para el correo de los lunes.

Tareas: reposición vitrina de accesorios, accesorios express, limpieza de productos, llaves Apple activadas, cartelera, Price Ticket (Fprice) y cobertura del día.

## Publicar en GitHub Pages
1. Crea un repositorio nuevo en GitHub (por ejemplo `Check-List-Apple-Shop-Core`).
2. Sube **todo el contenido de esta carpeta**: `index.html`, `README.md` y `.nojekyll`.
3. En el repositorio entra a **Settings → Pages → Build and deployment → Deploy from a branch**, elige la rama `main` y la carpeta `/ (root)`, y toca **Save**.
4. En 1 o 2 minutos queda publicada en `https://TU-USUARIO.github.io/Check-List-Apple-Shop-Core/`.
5. En el iPhone, ábrela en Safari y toca **Compartir → Agregar a inicio** para tenerla como app.

## Cómo funciona fuera de Claude
- Es un solo archivo `index.html`: no necesita servidor ni instalación.
- **Lo que se marca queda guardado en el navegador de ese dispositivo** (localStorage). En GitHub, cada iPhone o Mac tiene sus propias marcas.
- Para que todo el equipo marque en el mismo check list y lo vea en vivo, usa la versión publicada en Claude: ahí las marcas se guardan en una base compartida.
- Los botones **Descargar PDF** descargan el archivo directo desde el navegador.
- Las librerías del PDF (jsPDF) y la tipografía se cargan desde internet, así que necesita conexión.

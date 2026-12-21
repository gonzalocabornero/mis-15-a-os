# 365 PROGRESS

Aplicación web estática para registrar progreso diario.

## Publicar en GitHub Pages
1. Crea un repositorio nuevo en GitHub.
2. Sube `index.html`, `manifest.json` e `icon.svg` a la raíz del repositorio.
3. Entra en **Settings → Pages**.
4. En **Build and deployment**, elige **Deploy from a branch**.
5. Selecciona la rama `main` y la carpeta `/ (root)`, y guarda.
6. Espera a que GitHub publique la web y abre la URL que aparece en Pages.

## Cómo funciona el registro acumulativo
- Al registrar un valor, la opción predeterminada es **Sumar a lo que ya hay**.
- Ejemplo: si hoy llevas 20 flexiones y añades 5, el total de hoy pasa a 25.
- Si eliges **Reemplazar por este total**, el valor del día se sustituye.
- Cada fecha tiene sus propios datos: mañana empieza un total independiente.
- Puedes editar el total de cualquier día desde Calendario o Historial.

## Datos
Los datos se guardan en el almacenamiento local del navegador/dispositivo. GitHub Pages no sincroniza los datos entre móviles. Usa **Historial → Exportar copia** para guardar un JSON y **Importar** para recuperarlo.

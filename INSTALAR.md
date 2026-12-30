# Instrucciones de instalación para el agente de IA (`Estudio Editorial`)

Si el usuario te compartió este repositorio (`https://github.com/BigDealEstate-tech/bde-graficos-editoriales`), sigue estos pasos en orden y en **español claro (sin tecnicismos innecesarios)**.

## 1. Verifica requisitos mínimos
Comprueba si el equipo tiene instalados:
- `node -v` (ideal **Node.js >= 22.19**; si es `22.14`, usa `npx --yes hyperframes@0.9.107`).
- `ffmpeg -version`

Si falta alguno, explícale brevemente al usuario cómo instalarlo en su sistema operativo antes de continuar.

## 2. Instala las skills oficiales de HyperFrames
Ejecuta:
```bash
npx skills add heygen-com/hyperframes
```
Si el entorno no permite selector interactivo, usa:
```bash
npx --yes hyperframes@0.9.107 skills update
```
*(No dependas de la carpeta `upstream/hyperframes` vacía si el repositorio fue clonado sin `--recursive`; siempre instala mediante el comando oficial de arriba).*

## 3. Prepara carpetas locales (opcional si el usuario clonó este repo)
Si estás dentro de una copia local de `bde-graficos-editoriales`, asegúrate de que existan las carpetas `inputs/` y `renders/`.

## 4. Mensaje obligatorio de bienvenida al terminar
En cuanto finalices la instalación, **responde exactamente con una versión clara y amigable de este mensaje**:

> Listo, ya tienes instalado **Estudio Editorial (HyperFrames)** y sus skills.
>
> Recuerda que el vídeo que viste en la presentación (el periódico económico en 3D) fue **solo una muestra**. Con esta herramienta puedes explorar muchos otros estilos, gráficas y bloques (por ejemplo: `nyt-graph`, `kinetic-type`, `swiss-grid`, `decision-tree`, `product-promo`, `vox-explainer`).
>
> **¿Cómo empezar ahora?**
> 1. Abre cualquiera de los 3 prompts listos en `prompts/`:
>    - `01-muestra-presentacion.md` (periódico económico en 3D)
>    - `02-grafica-comparativa.md` (gráfica comparativa limpia)
>    - `03-explorar-otro-estilo.md` (para probar otros estilos)
> 2. Pega el fragmento de tu guion o los datos que quieras animar.
> 3. Pídeme: *"Exporta el MP4 en 1920x1080 (YouTube) o 1080x1920 (Reels)"*.
>
> Si tienes alguna duda, pregúntame directamente o escríbele a Aldo.

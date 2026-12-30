# Estudio Editorial — Gráficos y Periódicos en 3D

**Herramienta interna de BigDeal Estate** *(basada en [HyperFrames](https://github.com/heygen-com/hyperframes) · licencia Apache 2.0)*

---

## ¿Qué es y para qué sirve?

**Estudio Editorial** te permite crear **gráficos animados en estilo periódico físico en 3D**, recortes de noticias, pantallas reales y gráficas limpias para insertar en nuestros vídeos de **YouTube y Reels**.

No necesitas saber programar ni abrir After Effects: le pasas el texto o la noticia a tu asistente de IA (**Antigravity, Codex o Claude Code**) y te entrega el vídeo en `1920×1080` listo para arrastrar a Premiere o CapCut.

---

## Ejemplos de uso en BigDeal Estate

- **Noticias y proyecciones de mercado:** mostrar un titular económico, hacer zoom en 3D hacia la cifra clave, subrayarla en dorado y cerrar un círculo rojo dibujado a mano sobre el dato (por ejemplo, el Euríbor o la inflación).
- **Comparativas y datos oficiales:** destacar citas de instituciones (Banco Central Europeo, BBVA, CaixaBank, Banco de España) con estética limpia de revista económica.
- **Capturas y pantallas reales:** animar páginas web o artículos con movimientos suaves de cámara y foco cinematográfico.

---

## Cómo usarlo en 3 pasos

1. **Abre tu asistente de IA** (Antigravity, Codex o Claude Code) con esta carpeta conectada.
   *(Solo necesitas tener instalado **Node.js 22+** y **FFmpeg** en tu ordenador).*
2. **Copia el prompt de abajo**, pega tu guion o el fragmento del vídeo que quieres ilustrar y envíaselo.
3. **Recibe el vídeo MP4** listo para montar encima de tu edición (como B-roll principal o apoyo visual).

---

## Prompt listo para copiar y pegar

```text
Crea un vídeo de motion graphics con HyperFrames (1920x1080, 30 fps)
en estilo "Real-UI motion graphics" de periódico físico en 3D.

Objetivo:
- Simula una página completa de periódico económico impreso sobre un fondo oscuro
  de estudio con viñeteado suave, textura de papel y pliegues de imprenta.
- La cámara en 3D hace zoom continuo sobre cada columna y titular en sincronía
  con el texto (sin cortes secos tipo diapositiva).

Estilo BigDeal Estate:
- Tipografías editoriales clásicas (Noto Serif Display / Noto Serif) + Montserrat.
- Paleta: papel crema (#EFE8D6), tinta oscura (#171512), azul noche (#0B1A30),
  resaltado dorado (#D4AF5A) y tinta roja puntual (#B30423).
- Subrayados dorados animados sobre frases clave, una gráfica editorial limpia y
  un círculo rojo dibujado a mano alrededor de la cifra protagonista.
- Cierre con tarjeta editorial y logo de BigDeal Estate.

Guion o fragmento a ilustrar:
[PEGA AQUÍ TU GUION, TITULARES O NOTICIA]

Audio:
- [Opcional] Genera voz en castellano de España o déjalo sin voz si irá sobre
  el audio original del vídeo.

Entrega:
- Exporta el vídeo MP4 en 1920x1080 a 30 fps y revisa los fotogramas clave
  antes de finalizar.
```

---

## Referencia y catálogo oficial

- Motor incluido en este repositorio: [`upstream/hyperframes`](upstream/hyperframes) (clonar con `--recursive` si lo descargas a tu equipo).
- Más ejemplos oficiales en [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes).

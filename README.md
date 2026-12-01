# 🍒 RedGloss // Mobile Cycle Communications System (Ver 2.000)

> *"The Mobile to Connect with your Cycle."* — Tu diario menstrual privado y analizador de patrones hormonales con estética editorial Y2K (1999–2004), inspirado en los catálogos japoneses de celulares Sony/Nokia, el brillo labial *cherry gloss*, ventanas clásicas de Windows 98/AIM y reproductores de CD-ROM.

---

## ✨ Características principales

* **Monitor LCD Retro (`REDGLOSS CMD-28`):** Pantalla monocromática retroiluminada con cuenta regresiva al próximo periodo, día exacto del ciclo, fase activa, mascota pixelada dinámica y teclado metálico interactivo.
* **4 Carcasas Intercambiables (`COLOR VARIATION / FACEPLATE`):** Cambia en vivo entre **Cherry Gloss**, **Cyber Titanium**, **Berry Jelly** y **Nokia Pop**.
* **Ventana AIM / Win98 (`Away Message & CD Player`):** Estado emocional editable según tu etapa hormonal y mini reproductor de CD con pistas temáticas por fase.
* **Registro Diario Completo:** Intensidad de sangrado (0–5), medidores LCD de **Ánimo, Energía, Sueño y Dolor/Cólicos**, más de 30 síntomas organizados por categoría y notas estilo bloc de notas.
* **Guía Paso a Paso (`360° PHASE VIEW // TECHNICAL SPECIFICATIONS`):** Ficha técnica estilo revista dosmilera con el perfil hormonal (Estrógenos, Progesterona, LH/FSH), impacto físico/emocional y autocuidado recomendado para cada una de las 4 fases.
* **Filtro Avanzado de Patrones:** Cruza uno o varios síntomas a lo largo de los meses, visualiza en qué días del ciclo de 28 días se agrupan, descubre qué síntomas aparecen juntos y revisa el historial filtrado.
* **Calendario Mensual Interactivo:** Predicción de fases, próximos periodos e indicadores visuales por día.
* **100% Privado & Self-Hostable:** Sin servidores externos, sin cuentas obligatorias ni rastreadores. Todo vive en `localStorage` con exportación/importación en **JSON** y **CSV**.

---

## 🚀 Cómo desplegarlo

### Opción 1: GitHub Pages (Gratis con HTTPS)
1. Sube `index.html` a la raíz de tu repositorio en GitHub.
2. Ve a **Settings → Pages**.
3. En **Build and deployment**, selecciona la rama `main` y la carpeta `/ (root)`.
4. Abre el enlace generado desde tu celular y agrégalo a la pantalla de inicio (*Agregar a inicio*).

### Opción 2: Docker + Nginx (Self-Hosted)
```bash
docker run -d --name redgloss -p 8080:80 -v $(pwd):/usr/share/nginx/html:ro nginx:alpine

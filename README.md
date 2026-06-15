# Cuestionario Interactivo de Lengua y Literatura - 10mo EGBS

Este repositorio contiene un cuestionario interactivo (simulador) desarrollado en HTML, CSS y JavaScript para que los estudiantes de 10mo año de Educación General Básica Superior (EGBS) puedan practicar de cara al **examen supletorio** de la materia de **Lengua y Literatura**.

El simulador está diseñado bajo un enfoque móvil (mobile-first), permitiendo que los estudiantes repasen de manera cómoda directamente desde sus teléfonos celulares.

---

## 🚀 Características del Proyecto

- **30 Preguntas de Opción Múltiple**: 24 preguntas obligatorias adaptadas del examen supletorio original y 6 preguntas adicionales de refuerzo.
- **Diseño Amigable y sin Fatiga Visual**: Colores pastel y suaves orientados al aprendizaje, evitando tonos neón muy brillantes.
- **Retroalimentación Didáctica Inmediata**: 
  - Al responder correctamente, la opción se marca en verde salvia y se muestra un mensaje de felicitación junto con una explicación/reflexión teórica.
  - Al responder incorrectamente, la opción se marca en coral y se muestra la respuesta correcta junto con una reflexión constructiva que explica el error cometido.
- **Calificación sobre 10 Puntos**: Escala oficial de evaluación educativa en Ecuador, con cálculo preciso de decimales y mensajes personalizados según el puntaje.
- **Módulo de Estudio Posterior**: Al finalizar el cuestionario, se despliega un panel interactivo que recopila únicamente las preguntas que el estudiante contestó incorrectamente, junto a sus explicaciones correspondientes para facilitar el estudio focalizado.
- **Intentos Ilimitados**: Los estudiantes pueden practicar las veces que deseen; la plataforma lleva un conteo de sus intentos.

---

## 📚 Temas Evaluados

1. **La Oralidad**: Importancia histórica de la tradición oral y pasos para una comunicación oral efectiva.
2. **Las Lenguas y Jergas**: Variaciones lingüísticas socioculturales, registros (formal, coloquial, vulgar) y jerga juvenil frente a jergas profesionales.
3. **Ensayo Argumentativo**: Estructura básica (Introducción, Tesis, Desarrollo, Conclusión) y tipos de argumentos.
4. **Crónica Periodística**: Estructura periodística (Antetítulo, Título, Entradilla, Cuerpo, Cierre y Firma).
5. **Género Dramático**: Características, origen del teatro griego (fiestas de la vendimia) y el uso de acotaciones.
6. **Género Narrativo**: Voz del narrador (narrador protagonista vs. omnisciente/testigo), el conflicto y el tiempo narrativo.
7. **Ortografía y Homófonas**: Reglas de uso de "por qué" y "porque", definición de homófonas y diferencias de significado (vaya/baya/valla, calló/cayó/callo, tubo/tuvo).

---

## 📱 ¿Cómo utilizar el Cuestionario?

El cuestionario es completamente autocontenido en un solo archivo: `cuestionario.html`. 

### Localmente (Celular o Computadora)
1. Descarga el archivo `cuestionario.html` a tu dispositivo.
2. Haz doble clic sobre él. Se abrirá automáticamente en el navegador web (Safari, Chrome, Firefox, etc.) sin necesidad de tener una conexión a internet activa.

---

## 📊 Integración Opcional con Google Sheets

El cuestionario incluye una integración silenciosa para almacenar los resultados de los alumnos en una hoja de cálculo en tiempo real. 

### Pasos de Configuración:
1. Crea una hoja en Google Sheets con las cabeceras: `Fecha`, `Nombre`, `Curso`, `Aciertos`, `Preguntas Totales`, `Nota (sobre 10)` e `Intento`.
2. Dirígete a **Extensiones > Apps Script**.
3. Pega el siguiente código en el editor:
   ```javascript
   function doPost(e) {
     var sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
     var data = JSON.parse(e.postData.contents);
     sheet.appendRow([
       new Date(data.timestamp),
       data.name,
       data.course,
       data.correctAnswers,
       data.totalQuestions,
       data.score,
       data.attempt
     ]);
     return ContentService.createTextOutput("Éxito").setMimeType(ContentService.MimeType.TEXT);
   }
   ```
4. Guarda el script e impleméntalo haciendo clic en **Implementar > Nueva implementación**.
5. Configura el tipo como **Aplicación web**:
   - *Ejecutar como*: Tu cuenta.
   - *Quién tiene acceso*: **Cualquiera** (necesario para permitir que los navegadores móviles envíen los puntajes).
6. Copia la URL de aplicación web proporcionada por Google.
7. Abre `cuestionario.html` en un editor de texto, busca la línea:
   ```javascript
   const GOOGLE_SHEETS_URL = "";
   ```
   Y coloca tu URL de Google dentro de las comillas. Guarda el archivo y ¡listo!

# Evidencias del examen - Semana 11

## Nombre del estudiante

Sara Nikol Salgado Villada

---

## 1. Diagnostico inicial

Describe que encontraste al abrir el proyecto por primera vez.

- La pagina abre correctamente?: Si, la interfaz principal cargaba correctamente.
- La consola muestra errores?: Si, existian errores relacionados con validaciones incompletas y calculos incorrectos.
- Que botones funcionan?: Los botones de cargar CSV, cargar JSON y limpiar datos funcionaban parcialmente.
- Que botones fallan?: El boton de exportar y algunas validaciones no funcionaban correctamente.

---

## 2. Errores encontrados

| Numero | Archivo | Error encontrado | Tipo de error | Como lo corregiste |
|---|---|---|---|---|
| 1 | js/app.js | No validaba cantidades negativas | Validacion | Se agrego validacion numerica y negativa |
| 2 | js/app.js | El calculo del total concatenaba texto | Logica | Se convirtio cantidad a Number |
| 3 | js/app.js | CSV no ignoraba encabezados | Procesamiento de datos | Se mejoro la conversion CSV |
| 4 | js/app.js | No detectaba duplicados | Integridad | Se agrego comparacion por fecha y producto |
| 5 | js/app.js | No validaba unidad ni responsable | Validacion | Se agregaron campos obligatorios |

---

## 3. Pruebas de integridad de datos

| Caso | Datos usados | Resultado esperado | Resultado obtenido | Cumple? |
|---|---|---|---|---|
| Campo vacio | Producto vacio | Error | El sistema impidio guardar | Si |
| Cantidad negativa | -5 | Error | Mostro mensaje de cantidad negativa | Si |
| Cantidad no numerica | abc | Error | Mostro mensaje de cantidad numerica | Si |
| Duplicado | Misma fecha y producto | Advertencia/Error | Detecto duplicado | Si |
| Registro valido | Leche 18 litros | Registro guardado | Registro almacenado correctamente | Si |

---

## 4. Pruebas con CSV

Al cargar el archivo `produccion_base.csv` el sistema pudo interpretar correctamente las columnas de fecha, producto, cantidad, unidad y responsable. Tambien se detectaron registros con errores de integridad como cantidades negativas y datos incompletos.

---

## 5. Pruebas con JSON

El archivo `inventario_base.json` se cargo correctamente y el sistema mostro los productos del inventario. Tambien fue posible detectar stock negativo y datos inconsistentes.

---

## 6. Mejora aplicada

Se mejoraron las validaciones de integridad para impedir registros vacios, negativos, duplicados y cantidades no numericas. Tambien se corrigio el procesamiento del CSV y los calculos de KPIs.

---

## 7. Reflexion final

Durante este examen aprendi la importancia de validar correctamente los datos antes de almacenarlos o utilizarlos dentro de una aplicacion web. Tambien comprendi que los archivos CSV y JSON pueden contener errores que afectan directamente la integridad de la informacion. Las validaciones permiten detectar problemas como cantidades negativas, datos vacios o registros duplicados. Ademas, fue importante revisar la consola del navegador para identificar errores de JavaScript y corregirlos paso a paso. Otro aspecto importante fue la organizacion de carpetas y archivos, ya que facilita encontrar rapidamente el codigo y mantener el proyecto ordenado. Tambien aprendi que un sistema no solo debe verse bien visualmente, sino que debe garantizar que la informacion sea coherente y confiable. Finalmente, esta actividad ayudo a fortalecer habilidades de analisis, pruebas, correccion de errores y documentacion tecnica.

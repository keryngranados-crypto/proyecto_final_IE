[README.md](https://github.com/user-attachments/files/35565229/README.md)
MEMORIA DETALLADA DEL TRABAJO REALIZADO
DESARROLLO DE APLICACIÓN WEB INTERACTIVA Y GUION DE SUSTENTACIÓN — INGENIERÍA ECONÓMICA
UNIVERSIDAD AGRARIA DEL ECUADOR • CICLO II (2026–2027)

Autora / Responsable:	GRUPO#7
Asignatura y Docente:	Ingeniería Económica — Ing. María del Pilar Avilés Vera
Equipo Colaborador:	Virginia Banchon, Alexandra Agurto Pita, Angel Arana Niola, Jairon Manzaba España
Fecha de Elaboración:	28 de noviembre de 2026 (Preparación para entrega el 29 de nov y exposición Semana 8)
1. Resumen Ejecutivo de lo Construido
En este proceso se diseñó y construyó una solución integral para el Proyecto del Primer Parcial de Ingeniería Económica, articulando tres entregables complementarios: (a) una guía e informe de exposición oral estructurado por turnos y módulos, (b) un documento formal en Word con el guion de defensa y banco de preguntas frecuentes, y (c) una aplicación web interactiva autocontenida en un único archivo HTML (index.html) lista para abrir y ejecutar en Visual Studio Code.
2. Arquitectura y Funcionalidades de la Aplicación Web (index.html)
La aplicación web fue desarrollada en HTML5, CSS3 y JavaScript puro, integrando la librería KaTeX para renderizado tipográfico de fórmulas matemáticas y un elemento HTML5 Canvas para visualización gráfica dinámica. Sus componentes principales incluyen:
•	Navegación Lateral Responsiva y Cabecera Superior: Menú fijo en escritorio y colapsable en dispositivos móviles o pantallas reducidas, con 13 secciones numeradas (Portada 00 y Temas 01 al 12) e indicadores visuales de sección activa.
•	Portada Institucional Editable y Referencias Bibliográficas: Sección 00 con los datos académicos de la Universidad Agraria del Ecuador, tabla editable en vivo (contenteditable) para actualizar los nombres de los integrantes del equipo y bibliografía base (Baca Urbina, Blank & Tarquin, Vidaurri y Villalobos).
•	Estructura Pedagógica Uniforme en los 12 Temas: Cada tema presenta su definición conceptual, fórmulas matemáticas formales, glosario de variables, enunciado de ejercicio propuesto, controles de entrada numérica o selección, botones de cálculo y restauración de valores, y un panel de resolución paso a paso.
•	Diagrama de Tiempo Interactivo en Canvas (Tema 03): Dibuja en tiempo real una línea temporal con ingresos hacia arriba en verde, egresos hacia abajo en rojo, etiquetas de periodo y monto, y cálculo automático del flujo neto acumulado.
•	Simuladores de Tasas, Ecuaciones de Valor, Anualidades y Gradientes: Permite alternar entre descuento comercial y racional, variar fechas focales en interés simple y compuesto, convertir tasas nominales a efectivas y TEA, comparar anualidades vencidas, anticipadas y diferidas, proyectar series de flujos y calcular valores presentes de gradientes aritméticos y geométricos.
3. Detalle Técnico de los 12 Módulos Implementados en la Web
A continuación se resume la lógica matemática y la interacción implementada para cada uno de los doce temas cubiertos en index.html:
Tema	Modelado Matemático Implementado	Interacción Disponible para el Usuario
01. Interés Simple	I = P · i · n y F = P(1 + i · n)	Ajuste de capital P, tasa anual i% y plazo n en años con cálculo inmediato de interés y monto.
02. Descuento Simple	Comercial: Dc = M·d·n, Pc = M(1-d·n)
Racional: Pr = M/(1+i·n), Dr = M - Pr	Selector entre descuento comercial y racional; entrada de valor nominal M, tasa y meses.
03. Diagrama de Tiempo	FN_t = Ingresos_t - Egresos_t y suma acumulada	5 campos de flujo (t=0 a t=4) que redibujan flechas verdes/rojas en Canvas y calculan el neto.
04. Ec. Equivalentes	Capitalización F = P(1+i·n) o actualización P = F/(1+i·n)	Modificación de capital C1, mes origen t1, mes destino t2 y tasa anual i%.
05. Ecuaciones de Valor	∑ Deudas(FF) = ∑ Pagos(FF) a interés simple	Ajuste de deudas D1 y D2, pago parcial P1, mes de fecha focal FF/pago X y tasa i%.
06. Interés Compuesto	F = P(1 + i)^n con i = j/m y n = t·m	Entrada de capital P, tasa nominal j%, frecuencia m (anual a mensual) y años t.
07. Tasas Ef. y Nominal	ip = j/m, TEA = (1+j/m)^m - 1 y tasa mensual equivalente	Selección de tasa nominal j% y capitalización m (hasta 360 días) con cálculo de TEA y mensual.
08. Ec. Valor Compuesto	∑ D_k(1+i)^(FF-t_k) = ∑ P_r(1+i)^(FF-t_r)	Modificación de deudas D1 y D2, tasa efectiva mensual i% y fecha focal FF para hallar pagos X.
09. Anualidades	P = A[(1-(1+i)^-n)/i] y F = A[((1+i)^n-1)/i]	Ingreso de renta A, tasa periódica i% y número de periodos n con cálculo de P y F.
10. Tipos de Anualidades	Vencida, Anticipada (×(1+i)) y Diferida (×(1+i)^-k)	Selector de modalidad con parámetros A, i%, n y periodos de gracia k.
11. Gradientes	R_t = A1 + (t - 1)G y suma nominal de la serie	Simulación de serie lineal desde t=1 hasta n (máx. 20 periodos) mostrando cada flujo y el total.
12. Tipos de Gradientes	Valor presente de gradiente aritmético y geométrico	Selector entre gradiente lineal G o porcentual g%, con A1, tasa i% y periodos n.
4. Estructura de Exposición y Preparación para la Defensa
Se elaboró además un plan de sustentación de aproximadamente 10 minutos dividido en cuatro bloques equitativos (2 a 3 minutos por intervención), combinando exposición teórica, demostración en vivo en la calculadora web y respuestas técnicas ante preguntas frecuentes de la docente (como la invariancia de la fecha focal en interés compuesto frente a su variación en interés simple, la distinción entre tasa nominal y efectiva, y el contraste entre descuento comercial y racional).
5. Pasos para Abrir y Probar el Proyecto en Visual Studio Code
•	Guardar el archivo: Ubicar index.html dentro de la carpeta de trabajo del proyecto en el equipo local.
•	Abrir en Visual Studio Code: Ejecutar Visual Studio Code y abrir index.html desde el explorador de archivos o mediante Archivo > Abrir archivo...
•	Previsualizar en el navegador: Abrir index.html directamente en un navegador web o usar la extensión Live Server para visualizar cambios en tiempo real.
•	Personalizar antes de exponer: Editar los nombres de los integrantes directamente en la sección 00 (Portada y Bibliografía) o modificar los valores por defecto en el código JavaScript de cada función calcT1() a calcT12().

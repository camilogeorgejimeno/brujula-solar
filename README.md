# Brújula Solar para Fotógrafos

Brújula web que muestra por dónde pasa el sol desde tu ubicación:

- **Hoy**: recorrido del día y posición del sol a la hora que elijas.
- **Solsticio de junio**, **solsticio de diciembre** y **equinoccios**: sus recorridos, junto con el azimut y la hora en que el sol sale y se pone.

El mapa es una vista del cielo desde arriba: el borde es el horizonte y el centro es el cenit. Con **Activar brújula** el mapa gira con el teléfono; el triángulo de arriba marca hacia dónde apuntas.

Úsala desde el celular: https://camilogeorgejimeno.github.io/brujula-solar/

Notas: la brújula del teléfono marca el norte magnético, y el valor de declinación en *Ajustes* lo corrige al norte verdadero (−7.5° en Bogotá). Para la posición del sol uso una fórmula aproximada, con error de menos de 1°.

**Novedades:**
- Flecha anaranjada: dirección y largo de la sombra de un objeto en el centro; se alarga y acorta con la hora. Las rayitas del eje marcan 1×, 2×, 3× la altura del objeto.
- Ubicación por GPS al abrir (o con el botón): lugar, coordenadas, altura en metros y precisión. Si el teléfono no da permiso, la app explica cómo activarlo.
- Selector de fecha, y fechas y horas de equinoccios y solsticios calculadas para el año elegido (margen de unos 15 minutos).

- **Cámara:** "Ver el recorrido del sol con la cámara" dibuja sobre la imagen el recorrido del día elegido (con las horas), los solsticios, los equinoccios, el horizonte y los puntos cardinales. Sostén el teléfono en vertical. Si las líneas no calzan con el sol real, mueve "Ajuste" (campo de visión de la cámara).
- **Colores claros:** el botón ☀︎/☾ de arriba cambia entre colores oscuros y claros.

**Países y ciudades:** `ciudades.json` trae 246 países y unas 8.000 ciudades (las principales de cada país; en Colombia también pueblos como Salento, Villa de Leyva, Barichara o Jardín). Datos de [GeoNames](https://www.geonames.org/) (CC BY 4.0), vía el paquete `all-the-cities`.

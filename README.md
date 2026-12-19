# Visor de Peajes de Colombia

Visor geográfico de los peajes de la Red Vial Nacional. Toma los datos abiertos de INVIAS publicados en datos.gov.co y los muestra sobre un mapa, con filtros, búsqueda y la ficha de cada peaje.

Lo publico en: https://estebanrn5.github.io/visor-peajes-colombia/

![Visor de Peajes de Colombia](preview.png)

## Qué se puede hacer

- Ver los 179 peajes agrupados en el mapa, con racimos que cambian de color según el administrador o según la tarifa de categoría I.
- Filtrar por administrador (INVIAS, ANI u otros), por territorial y por rango de tarifa de la categoría I, con mínimo y máximo.
- Buscar un peaje por nombre; el buscador muestra sugerencias y también acierta por vía, sector o concesión.
- Abrir la ficha de cada peaje: categorías I a IX, categorías especiales, ejes adicionales, contacto, enlace al PDF y ruta en Google Maps.
- Cambiar entre cuatro mapas base (oscuro, claro, satélite, terreno) y regular su opacidad.
- Prender o apagar capas: peajes, etiquetas del mapa y mi ubicación.
- Usar el botón de ubicación para encontrar el peaje más cercano.
- Abrirlo desde el celular; el panel lateral pasa a ser un menú deslizante.

## Datos

Los registros salen de la API de datos.gov.co:

```
https://www.datos.gov.co/resource/68qj-5xux.json?$limit=5000
```

Ficha del conjunto: https://www.datos.gov.co/Transporte/Peajes/68qj-5xux

Un detalle que tocó resolver: 146 de los 179 registros tienen `latitud` y `longitud` mal (en 0,0 o repetidas). Por eso el mapa usa el campo geométrico `point`, que sí viene bien en todos los registros.

Nueve peajes no tienen tarifa de categoría I (entre ellos San Juan, Turbaco y UNISABANA). En la lista aparecen como "Ver tarifas" y en la ficha se muestran las demás categorías.

Esto es un proyecto personal, no es un sitio oficial de INVIAS ni de datos.gov.co.

## Cómo está hecho

Todo vive en un solo HTML: `visor-peajes-colombia.html` (CSS y JS incluidos). No tiene backend, ni build, ni dependencias que toque instalar. Usa Leaflet 1.9.4 y Leaflet.markercluster 1.5.3 desde CDN, y mosaicos de Esri para los mapas base.

`index.html` solo redirige al visor para que GitHub Pages lo sirva como página principal.

## Para correrlo

Abre el archivo en el navegador o levanta un servidor estático:

```bash
git clone https://github.com/estebanrn5/visor-peajes-colombia.git
cd visor-peajes-colombia
python3 -m http.server 8000
```

Y entra a http://localhost:8000. La API de datos.gov.co responde con CORS abierto, así que también funciona abriendo el HTML directamente.

## Contacto

Esteban Rodríguez

- LinkedIn: [erodriguezicg](https://www.linkedin.com/in/erodriguezicg/)
- Correo: erodriguez.icg@gmail.com

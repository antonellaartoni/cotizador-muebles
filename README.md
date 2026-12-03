# Veta · Cotizador de muebles a medida

Un cotizador online para carpinterías chicas: el cliente elige el mueble, mueve las medidas, elige material y extras, y ve **el precio estimado al instante** con un dibujo del mueble acotado. Cuando le cierra, manda el pedido por WhatsApp con todos los datos ya armados.

**Demo en vivo:** https://antonellaartoni.github.io/cotizador-muebles/

> Veta es una carpintería ficticia. Es una demo de [Anto Dev](https://www.instagram.com/antodevar_/) para mostrar cómo una web puede resolver un problema real de un rubro.

![Captura del cotizador](captura.png)

## Por qué este nicho

Las carpinterías y fábricas chicas de muebles a medida están en un mal momento:

- **La producción de muebles cayó un 37 % interanual, con casos de hasta 60 %** (informe de FAIMA, la federación de la industria de la madera).
- **Compiten con muebles importados** que entran con un arancel más bajo que el de los insumos que usa el carpintero local (FAIMA, agosto 2026).
- Con el consumo en baja, **cada consulta cuenta**, pero la mayoría de los talleres sigue cotizando a mano.

## El problema que resuelve

Hoy, en la mayoría de las carpinterías, pedir un presupuesto es así:

1. El cliente escribe por WhatsApp o Instagram: "¿cuánto sale un placard?".
2. El carpintero responde "depende de las medidas", y empieza un ida y vuelta de fotos, medidas y materiales.
3. El presupuesto llega a los días, cuando el cliente ya compró un mueble hecho o se olvidó.

Mientras tanto, el carpintero pierde horas de taller respondiendo mensajes, y los precios cambian tan seguido que una lista de precios en PDF queda vieja en semanas.

## Qué mejora

| Antes | Con el cotizador |
|---|---|
| "¿Cuánto sale?" → días de ida y vuelta | Precio estimado en menos de un minuto, sin esperar a nadie |
| El cliente no sabe qué pedir | Elige con opciones claras y ve el mueble dibujado con sus medidas |
| Pedidos incompletos por WhatsApp | El mensaje llega con tipo, medidas, material, puertas, estantes, cajones y precio |
| Lista de precios desactualizada | El taller cambia sus costos en un panel y la web se recalcula sola |
| Consultas que no compran | Llegan clientes que ya vieron un rango de precio y les cierra |

## Funcionalidades

- **4 tipos de mueble**: placard, biblioteca, rack de TV y bajo mesada, cada uno con medidas mínimas y máximas reales.
- **Vista previa en vivo**: dibujo frontal acotado que cambia con las medidas, el material, las puertas, los estantes y los cajones.
- **Cálculo por despiece**: estima los m² de placa (laterales, techo, piso, divisiones, estantes, puertas y cajones), el fondo, los metros de canto y los herrajes, y le suma fabricación y colocación. Muestra el rango de precio, las cuotas y el desglose.
- **Plazo de entrega estimado** según el tamaño y el material.
- **Pedido por WhatsApp** con el resumen completo, o copiarlo al portapapeles.
- **Panel del taller** (link abajo de todo): el carpintero actualiza sus precios por m², herrajes, porcentaje de mano de obra, colocación y cuotas. Queda guardada la fecha de la última actualización.

## Cómo está hecho

- Un solo `index.html` con HTML, CSS y JavaScript sin frameworks: carga rápido en cualquier celular y se puede alojar gratis.
- El dibujo del mueble es SVG generado en vivo.
- Los precios del panel se guardan en `localStorage` (en la demo). En una versión para un cliente real se guardan en una base de datos para que todos los visitantes vean los mismos precios.
- Diseño responsive y accesible: navegable con teclado, botones grandes para el dedo, contraste alto.

## Probarlo

```bash
npm start
```

Y abrí http://localhost:8782. También se puede abrir `index.html` directamente en el navegador.

## Próximos pasos posibles

- Guardar los precios en una base de datos y sumar login para el taller.
- Seña online con Mercado Pago.
- Agenda para la visita de medición.
- Más tipos de mueble (escritorio, vestidor, alacena).

---

Hecho por **Anto Dev** · desarrollo de webs, apps y sistemas a medida · [@antodevar_](https://www.instagram.com/antodevar_/)

# Arquitectura — Cotizador de albercas

App web fullstack alojada en Muse (slug `cotizador-de-albercas`), construida el 22 dic 2026 como prototipo propio de Erick para validar con alberqueros y arquitectos antes de cobrarla como suscripción.

## Nota sobre el código fuente

El código de la app vive en el runtime de Muse y no es exportable con las herramientas actuales (la exportación a un archivo solo aplica a páginas estáticas). Este repo respalda la estructura, el diseño funcional y el catálogo de acciones. Los datos (cotizaciones guardadas, precios configurados, datos del negocio) viven en la app y nunca se suben aquí.

## Funcionalidades

- Cliente + medidas con dibujo en planta en vivo.
- Cálculos: volumen, flujo para recirculación en 6 horas, filtro y bomba sugeridos, drenes y retornos, m² de acabado y andador, paneles solares.
- Cotización por partidas: obra gris, acabado, equipado, calefacción y extras; cantidades automáticas editables.
- Precios unitarios configurables en «Mis precios» (los precargados son de referencia, no precios reales).
- IVA 16% opcional y total en vivo.
- Cotizaciones guardadas con estado: borrador, enviada, aceptada, rechazada; historial, duplicar, eliminar.
- Documento para el cliente: datos de la empresa configurables, incluye / no incluye, PDF descargable, resumen para WhatsApp y copiar resumen.

## Idea siguiente (sin construir)

Subir un plano arquitectónico (foto, imagen o PDF), detectar medidas de la alberca y cotizar tras confirmación humana obligatoria de las medidas.

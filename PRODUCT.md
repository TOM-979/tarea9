# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack
Un solo `index.html` estático (HTML, CSS y JS sin framework), TensorFlow.js 1.3.1 y speech-commands 0.4.0 por CDN, como fija la Guía Práctica #9. Se sirve con Live Server.

## Users
Entrega académica SENATI: la evalúa el instructor. El caso planteado es domótica y accesibilidad: una persona controla luces y alertas con la voz, sin tocar interruptores.

## Product Purpose
Prototipo web que reconoce comandos cortos de voz en el navegador con un modelo de Teachable Machine (audio) y acciona un panel: encender, apagar y alerta visual.

## Operating Context
Chrome o Edge, micrófono, ambiente relativamente silencioso. Servido en local.

## Capabilities and Constraints
- Clases del modelo: `Alerta`, `Apagar`, `Encender`, `Ruido de fondo`.
- Una acción se ejecuta solo con 80 % de confianza o más.
- Sin APIs externas de pago; la inferencia ocurre en el navegador.
- La luz y la alarma son simuladas en pantalla; no hay hardware conectado.

## Evidence on Hand
Modelo exportado (`model.json`, `metadata.json`, `weights.bin`) y la guía en PDF. No hay métricas de precisión medidas.

## Product Principles
1. El estado de la luz se entiende de un vistazo.
2. El usuario siempre sabe si el micrófono está escuchando.
3. Se respeta la lógica y los textos de la guía.

## Accessibility & Inclusion
El caso de uso apunta a personas con movilidad reducida: el estado no debe depender solo del color.

---
layout: post
title: "Mi agente de noticias se cayó un mes sin que me diera cuenta: esto aprendí"
date: 2026-12-24
author: Juan Renato Noh
---

Hoy decidí hacer una revisión de un experimento que se me ocurrió hace un par de meses: generar un canal informativo totalmente automatizado usando un LLM. La idea era construirlo, dejarlo trabajar solo sin mi intervención y después evaluar qué pasaba.

La intención original era mantenerlo a costo cero, como todo MVP. Sin embargo, esto no nos deja fuera de los cambios que sufran las políticas de las solicitudes gratuitas. En este caso, el modelo de Gemini que estábamos usando salió del esquema gratuito sin que lo notáramos, lo que provocó la caída del servicio por un tiempo.

<!--more-->

## Los aprendizajes técnicos

Dentro de los resultados técnicos, vi que no estamos inventando el hilo negro en el consumo de APIs, pero hay que contemplar lo básico: **tolerancia a fallos y fallbacks**. La API de Gemini es muy parecida a la de Claude y nos da el patrón correcto para hacer las llamadas, donde es clave:

* **Manejar los errores:** En este caso el `429`, que nos indica que ya no tenemos llamadas disponibles, y comunicarlo para enterarnos al momento.
* **Reintentos con *exponential backoff*:** Para manejar errores temporales del servidor sin saturar la API.
* **Contar con un fallback:** Tener un modelo adicional para cuando el principal falle. Aunque sea un MVP a costo cero, siempre se puede configurar un segundo modelo gratuito como respaldo para no quedarnos tirados.

## La parte de negocio y la realidad de la IA

Lo siguiente fue evaluar la parte de negocio; es decir, qué tan capaz es el modelo resolviendo, informando y qué tantos errores cometió. Aquí noté dos cosas:

1. Mucho de lo que nos venden sobre la inteligencia artificial todavía es marketing, porque seguía existiendo una tasa de error en el *output*.
2. Esto lo asumo por dos razones: por un lado, al *prompt* le hacía falta pulirlo; y por otro, faltaba una etapa de verificación en cada respuesta para ir ajustándolo.

De esto último estoy seguro que es necesario, pero aquí me quedo corto porque no soy editor ni experto en noticias. Y a cualquier editor de noticias experto le digo: **todavía tienes empleo**, porque se me hace crítico el no desinformar a la población.

## Observaciones finales

Mis observaciones finales del experimento son las que la industria ya sabe: los LLM nos reducen mucho trabajo clasificando, organizando e incluso investigando, pero todavía es necesario tener un humano verificando la información.

Al final, sabiendo conceptos de una API como Claude se facilita el manejo de las demás, y para un MVP a costo cero Gemini sigue siendo una gran opción, aunque poco a poco vaya moviendo sus políticas.

Por cierto, aquí dejo los links para aprender a gestionar los errores de una API LLM; considero que aplican a cualquiera:

- https://platform.claude.com/docs/en/api/handle-errors
- https://aistudio.google.com/docs/api-errors

Y este es el humilde experimento:

- https://www.facebook.com/elresumencampeche

---

*Idea y reflexión propias. Redacción final asistida por ChatGPT. Publicado por copilot*

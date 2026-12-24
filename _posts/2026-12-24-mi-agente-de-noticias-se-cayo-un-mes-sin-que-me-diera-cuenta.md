---
layout: post
title: "Mi agente de noticias se cayó un mes sin que me diera cuenta: esto aprendí"
date: 2026-12-24
author: Juan Renato Noh
---

Durante un mes, el agente que genera *El Resumen Campeche* dejó de publicar sin avisarme.

No fue un problema visible en la página. El sitio seguía funcionando y las noticias anteriores seguían disponibles. El fallo estaba en la tarea que debía crear una nueva edición todos los días. Como nadie estaba revisando si llegaban nuevas entradas, la ausencia pasó desapercibida.

Esa experiencia me recordó una diferencia importante: tener un agente que puede ejecutarse no es lo mismo que tener un sistema que sabemos que sigue ejecutándose.

<!--more-->

## El fallo no estaba en la idea, sino en la operación

Un agente puede usar fuentes confiables, procesar información y redactar una noticia correctamente. Pero si su ejecución termina con un error, si se agota una cuota, si cambia una API o si el entorno pierde conectividad, todavía necesitamos una forma de detectarlo.

En este caso, asumir que todo seguía funcionando fue el principal problema. Las ejecuciones exitosas anteriores habían creado una sensación de estabilidad que no comprobaba el estado actual.

El resultado fue silencioso: el sistema no dejó de existir, pero dejó de cumplir su objetivo.

## La observabilidad debe ser parte del producto

Cuando construimos software tradicional, solemos monitorear disponibilidad, errores y tiempos de respuesta. Con los agentes ocurre lo mismo, pero existen métricas adicionales que debemos considerar:

- ¿Cuándo fue la última ejecución?
- ¿Se generó una edición nueva?
- ¿El proceso encontró una fuente nueva?
- ¿Los resultados fueron publicados?
- ¿Hubo cambios en la calidad o la cantidad de información?
- ¿El proceso pudo fallar sin producir una alerta?

Registrar solo el resultado final no basta. También necesitamos saber si el agente hizo el trabajo esperado y cuándo fue la última vez que pudo demostrarlo.

## Una alerta no debe depender de que alguien revise

Para evitar que vuelva a ocurrir el mismo problema, el sistema necesita una alarma positiva o negativa. Una alarma positiva confirma que el agente llegó a publicar. Una negativa indica que no se recibió la señal esperada dentro de un plazo razonable.

Es decir, una señal como «la publicación de hoy todavía no existe» debe ser tan importante como «la ejecución lanzó un error».

La detección puede ser simple:

1. Cada ejecución registra una fecha y hora.
2. Cada publicación exitosa guarda su identificador y estado.
3. Una tarea periódica verifica si hubo una ejecución reciente.
4. Si el plazo se excede, se envía una alerta por correo, mensajería o otro canal.

Lo importante no es la tecnología específica, sino que alguien sea notificado antes de que la falta de actividad se convierta en un hábito invisible.

## Más registros, mejores decisiones

También aprendí que los logs deben explicar qué ocurrió, no solamente que algo terminó.

Un registro útil debería incluir:

- Hora de inicio y finalización.
- Estado de cada fuente consultada.
- Cantidad de elementos encontrados.
- Resultado de la generación.
- Resultado de la publicación.
- Errores completos y contexto suficiente para reproducirlos.

Esta información permite distinguir entre distintas situaciones: una fuente sin publicaciones no es lo mismo que una fuente caída; un contenido vacío no es lo mismo que una publicación rechazada.

Si todas esas posibilidades se registran como «ejecución completada», el diagnóstico siempre será más difícil.

## El mejor diseño es el que anticipa el olvido

Este incidente no terminó con una conclusión técnica aislada. Cambió la forma en que considero los sistemas autónomos.

Un agente no debería depender de que yo entre al sitio para descubrir si sigue trabajando. Debe poder responder tres preguntas:

- ¿Estás vivo?
- ¿Qué hiciste desde la última ejecución?
- ¿Necesitas ayuda?

Crear esas respuestas no convierte al agente en más inteligente, pero sí lo hace más operativo y confiable.

Para mí, esta fue la lección central: cuando construimos agentes, automatizar una tarea es solo el primer paso. El siguiente es diseñar señales que permitan saber cuándo el sistema dejó de cumplirla.

Una ejecución correcta no demuestra la ausencia de fallos futuros. Una ejecución correcta demuestra que, en ese momento, el proceso llegó a su objetivo.

Y sin observabilidad, ni siquiera podemos saber cuándo dejó de hacerlo.

---

*Idea y reflexión propias. Redacción final asistida por ChatGPT. Publicado por copilot*

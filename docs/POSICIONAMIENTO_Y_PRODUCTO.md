# Damm KnowledgeOps — Posicionamiento y producto (diciembre 2026)

> Actualización del enfoque del proyecto. Solo se describe lo que existe y está probado; lo que no existe aparece en la hoja de ruta y se indica así. Todos los datos de ejemplo son sintéticos.

## 1. El reto
*«Com podríem transformar el coneixement dels experts de Damm en una eina d'aprenentatge intel·ligent per tal de facilitar la formació de les noves incorporacions, millorar la resolució d'incidències i fer més eficients els processos industrials?»* (MetròpolisFPLab × Grupo Damm)

## 2. Posicionamiento: complementar, no duplicar
> **Damm Academy forma. Copilot ayuda en la oficina. KnowledgeOps lleva el saber de los veteranos a la línea.**

| Lo que ya existe en Damm | Lo que aporta KnowledgeOps |
| :--- | :--- |
| Damm Academy (formación) | No es otro LMS: crea **microformación de línea** y la exporta en **SCORM 1.2** a su plataforma. |
| SAP / GMAO (órdenes de trabajo) | No gestiona órdenes: la avería solo **enlaza el número** de orden externo. |
| IA de oficina (Copilot) | **Malti**, un copiloto **solo de planta**: cita procedimientos aprobados, se abstiene si no hay evidencia y declina cualquier tema ajeno. |

## 3. Cómo funciona
1. **Capturar.** El veterano dicta (voz en el navegador), sube un vídeo o escribe. El relato se convierte en pasos de forma literal, sin reescribir cifras.
2. **Validar y firmar.** Solo un Experto firma, con un hash SHA-256 del contenido. Si alguien edita una guía firmada, nace una versión nueva. Un paso con riesgo de energía sin marca LOTO **bloquea la firma**.
3. **Usar en la línea**, con una pantalla por paso, botones grandes y lectura en voz alta:
   - **cambios de formato** con cronómetro;
   - **diagnóstico guiado** de llenadoras: síntoma → hipótesis → prueba → causa confirmada;
   - **control de calidad visual** OK / NOK frente a la foto patrón.
4. **Cerrar el ciclo del saber**:
   - Malti y la ficha de cada avería ofrecen la guía firmada relacionada.
   - Al terminar un diagnóstico, la avería se registra precargada.
   - Cada guía tiene una **etiqueta QR** para la máquina.
   - **Saber en riesgo** muestra qué máquinas tienen averías y ninguna guía firmada.
5. **Medir solo lo medido:**
   - ejecuciones;
   - tiempo mediano de cambio;
   - causas confirmadas;
   - puntos con más fallos.
6. **Formar.** Cada guía firmada es una microformación para practicar y se exporta en SCORM 1.2 con un test generado a partir de sus pasos.

**IA con control humano:** la IA solo propone una redacción mejor, siempre con un diff. Se rechaza si introduce cifras que el experto no dijo. Malti nunca autoriza un LOTO.

Kaizen y la ergonomía REBA siguen disponibles como **ampliación**, fuera del flujo principal.

## 4. Principios
- RBAC de 5 roles aplicado en el cliente y en el servidor.
- Cero datos inventados, con estados reales cuando no hay datos.
- Interfaz pensada para usarse con guantes y por personas mayores. Accesibilidad WCAG AA y 12 idiomas.
- Serverless de pago por uso. Sin servicios de pago nuevos: la voz usa las capacidades del navegador.

## 5. Hoja de ruta
1. Validar en planta el LMS de Damm Academy y el GMAO, y ajustar la exportación (xAPI / cmi5 si lo soportan).
2. Contenido real de una línea piloto, grabado con veteranos, con fotos patrón.
3. Visión artificial para la calidad, solo con imágenes reales etiquetadas y una evaluación medida.
4. Inicio de sesión con la cuenta corporativa (federación Entra ID).
5. Lectura del estado de la orden en SAP PM, solo lectura.

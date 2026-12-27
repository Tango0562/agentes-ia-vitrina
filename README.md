# Agentes para una barbería: "Recordar" y "Volver"

Dos programas en Python que preparan mensajes de WhatsApp para los clientes de una barbería. Este repositorio es una **vitrina**: explica el proyecto y muestra un ejemplo. El código es privado.

**Estado:** primera versión con clientes inventados. No está conectada a una base de datos y no envía mensajes.

## Qué hace cada uno

| Agente | A quién le prepara un mensaje |
|---|---|
| **Recordar** | A quien tiene una cita confirmada para mañana |
| **Volver** | A quien lleva 14 días o más sin venir |

## La idea principal: la IA redacta, el código decide

```
Citas o clientes → Reglas en código (¿se le avisa?) → IA redacta → Revisión → Mensaje
                                                                    ↓ si falla
                                                               Plantilla fija
```

- A quién se le avisa lo deciden reglas fijas, no la IA.
- A la IA **no se le envía el teléfono** del cliente.
- Si la IA cambia el nombre, la hora o el enlace, su mensaje se descarta y se usa una plantilla.
- Si la IA falla, el programa sigue con la plantilla.
- "Volver" respeta a quien pidió no recibir avisos y deja de insistir después de 3 veces (se puede cambiar).

## Ejemplo: Recordar

Salida del programa sin usar IA, con clientes inventados:

```
Hoy: 2026-11-04. Recordatorios para las citas de mañana (2026-11-05).

- Pedro: NO se avisa (la cita está cancelada).

- Miguel: SE AVISA (10:30 a. m., Corte + barba) [plantilla]
  Hola Miguel, te esperamos mañana a las 10:30 a. m. en Barbería Demo para tu corte + barba. Si no puedes venir, cancela aquí: https://ejemplo.com/cancelar/c3d4

- Luis: NO se avisa (ya se le recordó).
```

## Ejemplo: Volver

```
- Carlos: SE AVISA (15 días sin venir) [plantilla]
  Hola Carlos, hace 2 semanas que no te vemos por Barbería Demo. Cuando quieras, reserva tu próximo corte aquí: https://ejemplo.com/#reservar

- Luis: NO se avisa (solo han pasado 10 días).

- Andrés: NO se avisa (ya se le avisó 3 veces sin que volviera).

- Rafael: NO se avisa (pidió no recibir avisos).
```

## Con qué está hecho

- Python
- Cualquier modelo de IA con una interfaz compatible con la de OpenAI. La clave se lee de variables de entorno, nunca del archivo.

## Cómo se hizo

Desarrollado con ayuda de asistentes de IA para programar y revisar; las decisiones del producto fueron mías.

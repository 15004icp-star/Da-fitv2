# Batería reloj

Widget de batería para relojes que usan **Da Fit**: cuánto queda, cuándo toca cargar y cuánto hace de la última carga. Da Fit solo enseña el porcentaje.

App para Android 8 o posterior, gratuita y en español.

**[Descargar la última versión](https://github.com/15004icp-star/Da-fitv2/releases/latest/download/bateria-reloj.apk)**

![Tres ejemplos del widget: 93 % en verde, 50 % en ámbar y 15 % en naranja, con el aviso «Toca cargar»](capturas/widget.webp)

## Qué hace

- **Widget de batería.** Nivel, previsión en días y horas, si está cargando y tiempo desde la última carga.
- **Batería en detalle.** Cada cuánto cargas el reloj, consumo por día, previsión y últimas cargas.
- **Avisos.** Batería al 15 %, carga completa y un resumen diario a las 21:00. Puedes elegir cuáles recibir.
- **Esferas propias.** Cuatro esferas digitales que se envían al reloj desde la app. **Solo en el modelo comprobado**: lee antes el apartado siguiente.

Funciona junto a Da Fit, que debe seguir instalada y conectada. No la sustituye.

![Tres pantallas de la app: inicio con el reloj, batería en detalle y galería de esferas](capturas/pantallas.webp)

*Capturas con datos de ejemplo.*

## ¿Funciona con mi reloj?

Solo se ha probado en **un reloj**: un P125 con el programa (firmware) `MOY-B5M4-2.0.2`.

| | P125 con ese programa | Otros relojes con Da Fit |
|---|---|---|
| Nivel de batería | Probado | Puede funcionar, sin probar |
| Detectar la carga | Probado | Puede fallar, sin probar |
| Enviar esferas | Probado | Bloqueado por la app |

### Riesgo de enviar esferas

> [!WARNING]
> Una esfera que el reloj no acepte puede dejarlo reiniciándose sin parar, y es posible que no se recupere. Si decides enviar una, lo haces bajo tu responsabilidad.

Para reducir ese riesgo, la app:

- comprueba la familia, el programa y la pantalla del reloj, y no envía nada si no coinciden con los probados;
- pide al menos un 40 % de batería;
- la primera vez va en tres pasos, y el primero ensaya la vuelta a la esfera de fábrica;
- si algo falla, intenta volver sola a la esfera de fábrica.

Cada envío sustituye a la última esfera descargada en el reloj, aunque la pusiera Da Fit. Las de fábrica no se tocan.

## Instalación

1. Abre esta página en el móvil y descarga la app con el enlace de arriba.
2. Abre el archivo. Android te pedirá permiso para instalar apps de ese origen, y puede avisarte de que no viene de Google Play.
3. Con Da Fit conectada al reloj, abre la app, pulsa **Buscar mi reloj** y elige el tuyo.
4. Permite la lectura en segundo plano, para que el widget siga al día.
5. Añade el widget desde **Ajustes > Poner el widget en la pantalla de inicio**.

La previsión necesita unas horas de uso. La media entre cargas, al menos dos cargas.

## Actualizar

En la app, abre **Acerca de > Buscar actualización**. Se instala encima y conserva tus datos.

## Privacidad

La app no tiene cuentas, anuncios ni estadísticas de uso. Los datos de batería se quedan en tu móvil. Solo usa Internet para buscar actualizaciones y para descargar esferas de Da Fit desde el servidor de su fabricante.

## Problemas

Cuéntalo en [Issues](https://github.com/15004icp-star/Da-fitv2/issues) con el modelo del reloj, su programa y tu versión de Android. Es público: no pongas datos personales ni la dirección Bluetooth del reloj.

---

Este repositorio contiene la app, no su código. Proyecto independiente, sin relación con Da Fit ni con MoYoung.

Desarrollo: Hansc.FR, con la ayuda de Claude (Anthropic). © 2026-2027 Hansc.FR

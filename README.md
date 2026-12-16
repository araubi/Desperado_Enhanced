**Español** · [English](README.en.md) · [日本語](README.ja.md)

# Desperado Enhanced

Versión mejorada de **Desperado** (Topo Soft, 1987) para MSX, en cartucho ROM de 128 KB.

<img src="docs/portada.jpg" alt="Portada de Desperado Enhanced" width="400">

El juego original es el de la cinta española. Esta versión va más rápida, corrige fallos, tiene sprites, colores y juego de caracteres nuevos, controles simplificados y una paleta propia en MSX2.

| | |
|---|---|
| ![Título](docs/capturas/02_titulo.png) | ![Fase 1](docs/capturas/03_fase1.png) |
| ![Fase 4](docs/capturas/06_fase4.png) | ![Final](docs/capturas/08_final.png) |

## Descarga

[`releases/Desperado_Enhanced_v1.0.zip`](releases/Desperado_Enhanced_v1.0.zip) contiene la ROM y la licencia de ZX0.

| Fichero | Tamaño | SHA-1 |
|---|---|---|
| `Desperado Enhanced v1.0 (2026)(Amigos del Livro Fruto del MSX).rom` | 131072 | `807c43d08acd07636c63e9dde0199fca42a37f91` |

## Requisitos y carga

- MSX1 con 64 KB de RAM, o cualquier MSX2, MSX2+ o turbo R.
- Mapper Konami sin SCC (16 bancos de 8 KB). openMSX y blueMSX lo reconocen solos.
- Probado en openMSX con Sony HB-20P (MSX1), Sony HB-F900 (MSX2), Panasonic FS-A1GT (turbo R) y C-BIOS.
- En un turbo R el juego funciona en modo Z80 y va a la misma velocidad que en un MSX1.

## Controles

| Acción | Teclado | Joystick |
|---|---|---|
| Mover | cursores | puerto 1 |
| Disparar | ESPACIO, SHIFT, CTRL, GRAPH o CODE | botón 1 o 2 |
| Empezar | cualquier tecla de disparo | botón 1 o 2 |
| Pausa | RETURN, STOP o ESC | — |
| Salir de la pausa | cualquier tecla de disparo | botón 1 o 2 |

El teclado y el joystick funcionan a la vez. No hay menú ni redefinición de teclas.

## Cambios respecto al original

### Velocidad

Tiempo de las primeras 300 vueltas del bucle principal en un MSX1 (HB-20P), con la misma partida automática:

| Fase | Original | Enhanced | Vueltas por segundo |
|---|---|---|---|
| 1 | 49,1 s | 35,1 s | 6,1 → 8,6 (+40 %) |
| 2 | 43,4 s | 30,7 s | 6,9 → 9,8 (+41 %) |
| 3 | 40,7 s | 28,4 s | 7,4 → 10,6 (+43 %) |
| 4 | 53,5 s | 39,1 s | 5,6 → 7,7 (+37 %) |
| 5 | 37,5 s | 25,9 s | 8,0 → 11,6 (+45 %) |

- Volcado del scroll a la VRAM reescrito. Es el cambio que más se nota (un 30 % más rápido).
- Volcado de sprites: manda 20 sprites en lugar de 32 y lee los patrones sin pasar por un búfer intermedio.
- Volcado de caracteres (marcador) y otras rutinas de VRAM más cortas.
- Choques entre las balas del jugador y los enemigos reescritos.
- Rutinas más cortas: balsa, disparo, multiplicación, balas enemigas, control de enemigos, números al azar, sprites por software y choques.

El juego no espera a la interrupción de vídeo, igual que el original: la velocidad cambia con el número de figuras en pantalla.

### Fallos corregidos

- Los enemigos que salen de la pantalla ya no dejan medio sprite.
- La bala que mata a un enemigo desaparece.
- Los dos primeros pasos de la muerte del jugador usan un sprite de la animación de muerte.
- La pantalla se borra bien al perder todas las vidas en una fase que no es la primera.
- El agujero de bala tenía las máscaras AND y OR cambiadas.
- La música del título recupera el canal que faltaba.
- Tabla de notas recalculada para el reloj del PSG del MSX: la música suena más grave, como pidió su autor. Las notas de los efectos se ajustan a la tabla nueva.
- El final recupera su música, que el original no usaba.
- Fases 1, 2, 3 y 5: todos los enemigos parpadean al morir.
- Fase 1: el jefe sale en su posición horizontal correcta.
- Fases 2 y 3: dos estrellas que no se podían coger cambian de sitio.
- Fase 4: un enemigo mira hacia donde anda. Cada tipo de enemigo tiene su muerte, en lugar de usar todos la de uno.
- Fase 5: los bisontes usaban una dirección gráfica errónea. Ahora tienen cuatro fotogramas al correr y animación propia al recibir un disparo.

### Gráficos

- Sprites de color: el jugador y los enemigos tenían colores casi iguales. Ahora cada figura usa colores distintos.
- Sprites redibujados por Nenefranz.
- Juego de caracteres de Nenefranz.
- Bala más grande y más fácil de ver.
- Animación de muerte propia para cada tipo de enemigo, con patrones que el original no usaba.
- Rotación de sprites para que no desaparezcan cuando coinciden varios en la misma línea.
- Paleta propia en MSX2 y superiores.

### Controles y pantallas

- Rutina de entrada nueva: cursores y joystick a la vez, cinco teclas de disparo.
- Pausa nueva con RETURN, STOP o ESC.
- El menú (teclado, joystick, redefinir teclas) se sustituye por la pantalla «PULL TRIGGER TO START». Conserva el humo del puro, la placa del sheriff y las letras que giran. Un disparo empieza la partida sin esperar a que acaben las animaciones.
- Créditos escritos con sus colores finales; ya no hace falta repintarlos.
- Textos en inglés y aviso «© CAPCOM & TOPO SOFT 1987», como en la edición inglesa del juego (GunSmoke).
- Créditos nuevos en la pantalla de presentación y en los créditos del final.

### Cartucho

- ROM de 128 KB con mapper Konami. Todo va comprimido con ZX0.
- Arranca con el logotipo de Topo, como la cinta.
- Cada fase se descomprime desde la ROM. No hay que esperar a la cinta ni darle la vuelta.
- La ROM incluye bytes que solo cuentan para el mapper Konami. Así los emuladores y los cartuchos flash no lo confunden con ASCII16.

## Comparación

Izquierda: original (1987). Derecha: Desperado Enhanced.

![Créditos y título](docs/comparativa/01_creditos_titulo.png)
![Fase 1](docs/comparativa/02_fase1.png)
![Fase 2](docs/comparativa/03_fase2.png)
![Fase 3](docs/comparativa/04_fase3.png)
![Fase 4](docs/comparativa/05_fase4.png)
![Fase 5](docs/comparativa/06_fase5.png)
![Final](docs/comparativa/07_final.png)

## Capturas

| | |
|---|---|
| ![Créditos](docs/capturas/01_creditos.png) | ![Título](docs/capturas/02_titulo.png) |
| ![Fase 2](docs/capturas/04_fase2.png) | ![Fase 3](docs/capturas/05_fase3.png) |
| ![Fase 5](docs/capturas/07_fase5.png) | ![The End](docs/capturas/09_the_end.png) |
| ![Créditos del final](docs/capturas/10_creditos_finales.png) | ![MSX2](docs/capturas/11_msx2_paleta.png) |

## Créditos

**Desperado** (Topo Soft, 1987)

- Programa: Carlos Arias
- Gráficos: Miguel Blanco y Julio Martín
- Música: Gominolas

**Desperado Enhanced** (2026)

- Programa y pruebas: Amigos del Livro Fruto del MSX
- Gráficos: Nenefranz
- Descompresor ZX0: Einar Saukas (licencia BSD-3, en [`licenses/ZX0-LICENSE.txt`](licenses/ZX0-LICENSE.txt))

## Licencia y avisos

- La documentación y las capturas de este repositorio tienen licencia [CC BY-NC-SA 4.0](LICENSE).
- Desperado y sus gráficos, música y textos son de sus titulares (Topo Soft y sus autores). GunSmoke y Capcom son marcas de sus titulares.
- Este repositorio no contiene el juego original. La ROM de `releases/` es la versión mejorada, sin ánimo de lucro.
- El descompresor ZX0 de la ROM tiene licencia BSD-3 (Einar Saukas).
- Si algún titular de derechos lo pide, este contenido se retira.

# Linux From Scratch — laboratorio personal

## Objetivo y alcance
Construcción de un sistema Linux x86_64 desde código fuente siguiendo Linux From Scratch (LFS), con Debian 12 como sistema anfitrión. LFS se completó en 2026; posteriormente se inició la ampliación con Beyond Linux From Scratch (BLFS).

Este caso resume retrospectivamente el trabajo realizado. No contiene todavía una imagen del sistema, logs originales ni capturas de arranque: permite conocer el alcance declarado, pero no reproducir ni verificar por sí solo toda la construcción.

## Trabajo realizado
- Preparación de un entorno de construcción en /mnt/lfs.
- Construcción de la cadena de herramientas temporal y del espacio de usuario final.
- Configuración de archivos del sistema, usuarios, permisos, arranque y conectividad.
- Diagnóstico de problemas de compilación, dependencias y configuración durante la construcción y ampliación.

## Relación con puestos de entrada
El proyecto ofrece material para conversar sobre compilación, dependencias, sistemas de archivos, permisos y diagnóstico desde la terminal. Es un laboratorio educativo; no representa administración de infraestructura empresarial ni experiencia de operación en producción.

## Evidencia pendiente de incorporar
- Versión exacta del libro, kernel y paquetes realmente instalados.
- Captura o transcripción del arranque del sistema construido y de su identificación.
- Un incidente real documentado con síntoma, hipótesis, comandos ejecutados, causa y validación.
- Configuración sanitizada y explicación de las decisiones tomadas.

No se sustituyen los registros faltantes por salidas simuladas.

## Referencias
- [Linux From Scratch](https://www.linuxfromscratch.org/lfs/)
- [Beyond Linux From Scratch](https://www.linuxfromscratch.org/blfs/)

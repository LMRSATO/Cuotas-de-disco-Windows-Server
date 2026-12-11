<div align="center">

# Cuotas de disco en Windows Server

### Un límite de espacio para cada persona, como el plan de datos del móvil

![Windows Server](https://img.shields.io/badge/Windows_Server_Core_2022-0078D4?style=for-the-badge)
![NTFS](https://img.shields.io/badge/Cuotas_NTFS-1f3864?style=for-the-badge)
![FSRM](https://img.shields.io/badge/FSRM-4d97ff?style=for-the-badge)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white)

![Ciclo](https://img.shields.io/badge/2º_ASIR-Digitech_FP-1f3864?style=flat-square)
![Módulo](https://img.shields.io/badge/Módulo-ASO-4d97ff?style=flat-square)
![Estado](https://img.shields.io/badge/Estado-Completado-2ea44f?style=flat-square)

**[Ver informe completo (PDF)](Informe_Cuotas_de_disco.pdf)**

</div>

---

## En pocas palabras

En una empresa muchas personas guardan archivos en el mismo **servidor** (un ordenador central compartido). Si nadie pone límites, una sola persona podría llenarlo todo y dejar sin espacio a los demás.

Una **cuota de disco** es un **límite de espacio por persona**:

| Estado | Qué pasa |
|---|---|
| ![Aviso](https://img.shields.io/badge/Aviso-F7931E?style=flat-square) | Cuando te acercas al límite, el sistema te avisa |
| ![Límite](https://img.shields.io/badge/Límite-D73A49?style=flat-square) | Cuando llegas al límite, no puedes guardar nada más |

> Este proyecto continúa el de **[RAID 5](https://github.com/LMRSATO/RAID5-Windows-Server)**: usa ese mismo disco seguro (R:) del servidor.

---

## Qué hice

1. Creé **3 usuarios de prueba** y una **carpeta compartida** llamada "Datos".
2. A cada usuario le puse su propio límite:

| Usuario | Aviso | Límite |
|---|---|---|
| usuario1 | 80 MB | **100 MB** |
| usuario2 | 150 MB | **200 MB** |
| usuario3 | 40 MB | **50 MB** |
| Administrador | — | Sin límite |

3. Además limité la **carpeta compartida a 2 GB entre todos**, con un aviso automático al llenarse al **85 %**.

---

## Cómo comprobé que funciona

Entré con cada usuario e intenté guardar archivos hasta pasarme del límite:

| Usuario | Guardó | Qué pasó |
|---|---|---|
| usuario1 | 90 MB | ![Bloqueado](https://img.shields.io/badge/Siguiente_archivo-Bloqueado-D73A49?style=flat-square) |
| usuario2 | 180 MB | ![Bloqueado](https://img.shields.io/badge/Siguiente_archivo-Bloqueado-D73A49?style=flat-square) |
| usuario3 | 30 MB | ![Bloqueado](https://img.shields.io/badge/Siguiente_archivo-Bloqueado-D73A49?style=flat-square) |
| Administrador | 270 MB | ![Aceptado](https://img.shields.io/badge/Todo-Aceptado-2ea44f?style=flat-square) |

Con la carpeta compartida:

| Momento | Qué hizo el servidor |
|---|---|
| Al pasar el **85 %** | Apuntó un aviso en su registro, una especie de diario donde anota todo lo que pasa |
| Al llegar a **2 GB** | Bloqueó las copias nuevas |

> **Curiosidad:** cada usuario, al mirar la carpeta, ve como espacio disponible **solo su propio límite**, no el tamaño real del disco.

---

## Problemas que tuve y cómo los resolví

| Problema | Solución |
|---|---|
| Los usuarios no podían entrar directamente en el servidor (por seguridad) | Hice las pruebas desde un ordenador normal de empleado |
| Al ordenador le faltaban las herramientas para gestionar el servidor | Las instalé |
| El programa se cerraba con un error al configurar el aviso | Creé primero el límite y añadí el aviso después |
| El cortafuegos (el "portero" de la red) bloqueaba conexiones | Le di permiso solo a lo necesario |

---

## Para qué sirve en la vida real

| Ventaja | Por qué |
|---|---|
| **Reparto justo** | Cada empleado tiene su espacio |
| **Estabilidad** | El servidor no se llena ni deja de funcionar para todos |
| **Prevención** | Avisa a tiempo, antes de que haya un problema |

---

<div align="center">

**Lautaro Rojas** · Técnico en ASIR (en formación) · Málaga

[![Email](https://img.shields.io/badge/Escríbeme-lmr.lautaro@hotmail.com-0078D4?style=for-the-badge&logo=microsoftoutlook&logoColor=white)](mailto:lmr.lautaro@hotmail.com)

</div>

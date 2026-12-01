# Entrega Final RA — Proyecto XR en Unity 6 y Vuforia

Aplicación de Realidad Aumentada desarrollada en Unity 6 con Vuforia Engine y gestionada mediante control de versiones en Git y GitHub.

## Motor y dependencias
- **Motor:** Unity 6 (verificar y abrir con la misma versión exacta instalada en el equipo).
- **Dependencias / SDK:** Vuforia Engine (y paquetes de Unity / XR configurados en `Packages/manifest.json` y `ProjectSettings`).
- **Control de versiones:** Git y GitHub (rama principal `main` y ramas de trabajo / evidencia).

## Instrucciones para abrir y ejecutar
1. Clona el repositorio desde GitHub:
   git clone [https://github.com/KerenMtz/Entrega_Final_RA.git] (https://github.com/KerenMtz/Entrega_Final_RA.git)
2. Verifica que el proyecto se abra con la misma versión de Unity 6 utilizada por el equipo y espera a que importen los paquetes y assets.
3. Abre la escena deseada en Assets/Scenes/ (por ejemplo, Keren.unity o la escena correspondiente a cada integrante).
4. Prueba en editor: Presiona Play y apunta la cámara o simulador de Vuforia hacia el Image Target correspondiente.

## Controles e interacciones
Detección de marcador (Image Target): Apuntar la cámara del dispositivo, visor o simulador hacia el Image Target de Vuforia para activar y mostrar en Realidad Aumentada el modelo 3D asignado a la escena.

Observación y recorrido en escena: Mover el dispositivo/visor o ajustar la vista de cámara para inspeccionar el modelo 3D sobre el objetivo detectado y revisar los estados de la escena.

## Errores conocidos y precauciones
1. Evita subir archivos mayores a 100 MB a GitHub y revisa git status antes de hacer commit o push.
2. Detección de Image Target y cámara/visor: Si al probar no detecta el marcador o no inicia la cámara/visor, revisa los permisos de cámara/visor, la iluminación y nitidez del Image Target, la base de datos de Vuforia y que la escena esté incluida en Build Settings.
3. Versión de Unity y ramas: Mantener la misma versión de Unity 6 evita cambios inesperados en escenas o archivos de configuración; trabaja en tu rama y coordina fusiones hacia main.

## Tabla de integrantes y aportaciones
| Integrante | Aportación principal | Rama / Escena / Carpeta |
| :--- | :--- | :--- |
| Keren | Escena principal de RA (`Keren.unity`), *Image Target*, modelo 3D, alineación de versión de Unity 6 y flujo con ChatGPT/GitHub | `main` / `evidencia-ia` / `Assets/Scenes/Keren.unity` |
| Dante | Instalación de la misma versión de Unity 6, creación de escena propia, *Image Target* y modelo 3D |  `rama-dante`/ Escena de Dante |
| Uriel | Instalación de la misma versión de Unity 6, creación de escena propia, *Image Target* y modelo 3D | `rama-uriel` / Escena de Uriel |
| Bray | Instalación de la misma versión de Unity 6, creación de escena propia, *Image Target* y modelo 3D | `RamaBraaaay` / Escena de Bray |

## Enlace de GDD
https://app.notion.com/p/GDD-Inicial-Aplicaci-n-de-AR-Completo-3f83b28a9fb9802886e6f2bea0b494f9?source=copy_link

## Enlace a Video de Pruebas
https://drive.google.com/file/d/1ZnADZ-qTJBxVT7fKb-ThQZKISmNHYptW/view?usp=sharing

# Realidad aumentada con Vuforia

Práctica escolar que reconoce una carta de Clash Royale con la cámara. El `ImageTarget` **Target001** de la base **Vuforia777** ancla una esfera y la representación de la carta a la imagen detectada. Los archivos `.dat` y `.xml` están en `Assets/StreamingAssets/Vuforia`.

**Autor:** Rubén Antonio Flores Cedillo  
**Tecnologías:** Unity **6000.6.0f1**, URP 17.6.0 y **Vuforia Engine 11.4.4**.

## Abrir y ejecutar

1. Ejecuta `git clone https://github.com/RubenFC1/Unity-Realidad-Aumentada-Vuforia.git` o descarga el ZIP desde **Code → Download ZIP**.
2. Antes de abrir Unity, consigue **Vuforia Engine 11.4.4** en el [portal oficial de Vuforia](https://developer.vuforia.com/downloads/sdk). Si viene dentro de un `.unitypackage`, extrae el `asset` correspondiente al `.tgz` usando el `pathname` del paquete como referencia. Coloca el tarball oficial en **`Packages/com.ptc.vuforia.engine-11.4.4.tgz`**. El manifiesto ya apunta a esa ruta relativa. El SDK no se redistribuye en el repositorio. [Guía de instalación](https://developer.vuforia.com/library/vuforia-engine/unity-extension/vuforia-engine-package-unity/)
3. Añade esta carpeta en Unity Hub y ábrela con **6000.6.0f1**. En **Window → Vuforia Engine → Configuration** (o desde **ARCamera → Open Vuforia Engine Configuration**), acepta los términos si Unity los solicita y pega tu propia clave en **App License Key**. Consigue una en [Plan & Licenses](https://developer.vuforia.com/library/vuforia-engine/getting-started/engine-developer-portal/vuforia-license-manager/). Guarda la clave únicamente en tu copia local.
4. Abre **`Assets/Scenes/SampleScene.unity`**. En la configuración de Vuforia selecciona una webcam en **Play Mode** si corresponde, concede permiso para usarla y pulsa **Play**. Para evaluar en Android, instala el módulo Android Build Support junto con SDK/NDK y OpenJDK desde Unity Hub y usa un dispositivo compatible con cámara.

**Interacción:** coloca la carta frente a la cámara con buena luz. Mueve la carta o la cámara para ver cómo la esfera y la representación siguen al marcador. La práctica no requiere comandos de teclado.

## Marcador imprimible

Abre el [JPG original del marcador](Assets/Editor/Vuforia/ImageTargetTextures/Vuforia777/Target001_scaled.jpg) e imprímelo completo, manteniendo sus proporciones y sin recortar el borde. Es la misma imagen usada por la escena.

![Marcador de la práctica](Assets/Editor/Vuforia/ImageTargetTextures/Vuforia777/Target001_scaled.jpg)

Material no oficial, no avalado por Supercell. [Política de contenido de fans](https://supercell.com/en/fan-content-policy/).

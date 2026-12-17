# Script de Tampermonkey para la traducción completa de opciones de KoboldCpp

Script de localización multilingüe para la interfaz web de **KoboldCpp** (`http://localhost:5001/`). Sin necesidad de modificar los archivos originales del programa, solo tienes que elegir tu idioma, descargar el script y cargarlo en Tampermonkey para traducir por completo la interfaz web local de KoboldCpp a varios idiomas.

#### ✨ Características principales

* **Cobertura total de opciones**: Abarca todos los menús básicos, parámetros de generación, ajustes avanzados y ventanas emergentes de la interfaz web `http://localhost:5001/`, eliminando la barrera del idioma inglés.
* **Traducción no intrusiva**: Reemplaza el texto de forma dinámica en el navegador mediante un script de Tampermonkey, sin afectar en absoluto el funcionamiento original de KoboldCpp ni sus futuras actualizaciones.
* **Listo para usar**: No requiere configuraciones complejas; descarga el archivo `.user.js`, impórtalo directamente en tu gestor de scripts y se activará automáticamente.
* **Soporte multilingüe**: Actualmente soporta chino, japonés, ruso, español (Latinoamérica) y francés. Busca el script correspondiente en la carpeta o sección de tu idioma para descargarlo.
* **Compatibilidad entre versiones**: Este script funciona mediante el reemplazo por diccionario; mientras los textos de la interfaz en el puerto 5001 no cambien drásticamente, la mayor parte de la traducción seguirá funcionando. Salvo contadas frases con formatos HTML muy inusuales que dificultan su traducción, casi todo está traducido.

#### 🚀 Instalación y uso

#### Paso 1: Instalar un gestor de scripts

Asegúrate de tener instalada en tu navegador una extensión compatible con UserScripts (compatible con Chrome, Edge, Firefox y otros navegadores principales): 

* Se recomienda instalar **Tampermonkey** o **Violentmonkey**.

#### Paso 2: Descargar el script (Desliza hasta el final de la página para encontrar el enlace de descarga directa 👇⬇️
O bien, [haz clic aquí para ir directamente al repositorio original](https://github.com/A20wing/personal-guides-and-notes/tree/main/01-Software-Usage-and-Guides_%E8%BD%AF%E4%BB%B6%E4%BD%BF%E7%94%A8%E7%BB%8F%E9%AA%8C%E5%92%8C%E6%94%BB%E7%95%A5/KoboldCpp-Guides%26Scripts_%E4%BD%BF%E7%94%A8%E6%8C%87%E5%8D%97%E4%B8%8E%E8%84%9A%E6%9C%AC/scripts) y buscar el archivo del script 📦)

#### Paso 3: Cargar el script en Tampermonkey

1. Haz clic en el ícono de la extensión Tampermonkey en la esquina superior derecha de tu navegador y entra al **Panel de control** (Dashboard).
2. Ve a la pestaña **Utilidades** (Utilities), haz clic en **Importar desde un archivo**, selecciona el archivo `.user.js` que acabas de descargar y confirma la instalación (también puedes arrastrar y soltar el archivo directamente en la página del panel). 

  * *Método alternativo: En el panel de Tampermonkey, haz clic en «Añadir un nuevo script», copia y pega directamente el código desde el repositorio y presiona `Ctrl + S` para guardar.*

#### Paso 4: Abrir la página web y activar

1. Inicia tu programa KoboldCpp.
2. Abre en tu navegador la dirección web predeterminada: `http://localhost:5001/`
3. Asegúrate de que el script esté **activado** en el panel de Tampermonkey y recarga la página para ver la interfaz completamente traducida.

#### ⚙️ Configuración de puerto personalizado

* De forma predeterminada, este script funciona en `http://localhost:5001/*` (así como en `http://127.0.0*`).
* Si cambiaste el puerto predeterminado al iniciar KoboldCpp (por ejemplo, a `5002`) o accedes mediante una IP de red local (LAN), simplemente edita el script en el panel de Tampermonkey y agrega una línea con la dirección correspondiente en la sección `// @match` del encabezado, por ejemplo: 

```javascript
// @match        http://localhost:TU_PUERTO/*
```

#### 🤝 Comentarios y contribuciones

Debido a que KoboldCpp se actualiza con frecuencia, si notas opciones sin traducir, textos desalineados en versiones nuevas o deseas agregar traducciones a otros idiomas, ¡no dudes en abrir un **Issue** o enviar un **Pull Request** para mejorarlo entre todos! 

#### 📄 Licencia de código abierto

Este proyecto se distribuye bajo la licencia de código abierto MIT License.

### 🖼️ Capturas de pantalla de KoboldCpp totalmente traducido al español

<img src="https://github.com/user-attachments/assets/4b301158-308b-4dc5-bedf-114fc3eef067" width="400">
<img src="https://github.com/user-attachments/assets/ce9446c5-7236-4084-937e-8855ab7541d8" width="400">

<div align="center">

<img src="icon.png" width="92" alt="Saturno en píxeles, icono de Órbita Theme">

# Órbita Theme

**Pastel Night · Un tema oscuro para Visual Studio Code**

Azul nocturno para el fondo, lavanda para la estructura del código y menta para las cadenas de texto.

<a href="https://marketplace.visualstudio.com/items?itemName=StevenMedinaBatista.orbita-theme"><img src="images/marketplace.png" width="380" alt="Instalar Órbita Theme desde Visual Studio Marketplace"></a>

<a href="https://github.com/StevenMedinaBatista/orbita-theme/releases/latest/download/orbita-theme.vsix"><img src="images/download.png" width="340" alt="Descargar el último VSIX de Órbita Theme"></a>

<!-- Adjuntar orbita-theme.vsix a cada versión estable para mantener la descarga directa. -->
[Instalación](#instalación) · [Paleta](#paleta) · [Terminal integrada](#terminal-integrada) · [Versiones](https://github.com/StevenMedinaBatista/orbita-theme/releases)

</div>

![Órbita — Pastel Night en Visual Studio Code con TypeScript, explorador y barra de estado](images/editor.png)

## Instalación

Requiere **Visual Studio Code 1.90 o posterior**. La extensión es independiente y solo añade un tema de color. Conserva las fuentes, los iconos, los perfiles de terminal y los demás temas instalados.

1. Abre [Órbita Theme en Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=StevenMedinaBatista.orbita-theme) y pulsa **Install**.
2. Permite que el navegador abra VS Code y confirma la instalación.
3. Abre la paleta de comandos, busca **Preferences: Color Theme** y selecciona **Órbita — Pastel Night**.

También puedes instalar la extensión desde la terminal y después seleccionar el tema.

```sh
code --install-extension StevenMedinaBatista.orbita-theme
```

**Instalación manual.** [Descarga el último VSIX de GitHub](https://github.com/StevenMedinaBatista/orbita-theme/releases/latest/download/orbita-theme.vsix). En **Extensiones**, abre el menú **…**, elige **Instalar desde VSIX…** y selecciona el archivo descargado.

Para volver a tu tema anterior, abre el selector con **Ctrl+K** y después **Ctrl+T** en Windows o Linux. En macOS usa **⌘K** y después **⌘T**.

## Paleta

| Color | Hex | Uso principal |
| --- | --- | --- |
| Azul nocturno | `#19192C` | Editor y terminal |
| Lavanda | `#C7AEFF` | Palabras clave, cursor y barra de estado |
| Rosa | `#FFB5D2` | Variables y parámetros |
| Azul cielo | `#93BDFF` | Funciones y métodos |
| Menta | `#8BE9D3` | Cadenas de texto y archivos nuevos |
| Durazno | `#FFDAAB` | Números, tipos y advertencias |
| Lavanda grisáceo | `#AAA9CA` | Comentarios y texto secundario |

El tema combina reglas TextMate y resaltado semántico. Los colores exactos dependen del lenguaje y de las extensiones que identifiquen los símbolos. También se aplican a las sugerencias, las diferencias de Git, los diagnósticos y el depurador.

## Terminal integrada

![Órbita Theme con JSON y el perfil opcional Órbita CMD en la terminal integrada](images/terminal.png)

La extensión define los 16 colores ANSI de la terminal integrada. Para añadir el saludo animado de Saturno y los contadores de Git en Windows, instala por separado los [perfiles de Órbita para CMD y PowerShell](https://github.com/StevenMedinaBatista/orbita#visual-studio-code).

Las vistas previas son ilustraciones basadas en la paleta del tema. El diseño del editor y los iconos pueden variar según tu configuración.

## Personalización

Todos los colores se definen en [orbita-color-theme.json](themes/orbita-color-theme.json). Si prefieres cambiar solo un detalle, puedes añadir este bloque a tu `settings.json` dentro de `workbench.colorCustomizations`.

```json
{
  "[Órbita — Pastel Night]": {
    "editorCursor.foreground": "#8BE9D3"
  }
}
```

---

Creado por [Steven Medina Batista](https://github.com/StevenMedinaBatista) · [Informar de un problema](https://github.com/StevenMedinaBatista/orbita-theme/issues)

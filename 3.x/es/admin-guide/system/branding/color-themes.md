# Temas de color

Chamilo 2.0 introduce un sistema de temas de color que permite personalizar la apariencia visual de la plataforma.

## Cómo funcionan los temas

Los temas de color definen la paleta utilizada en toda la interfaz de Chamilo: colores primarios, colores de acento, fondos y colores de texto. Un tema se asocia a una URL de acceso: en un portal de una sola URL se convierte, en la práctica, en el tema global, y en una configuración multi-URL cada URL puede tener el suyo.

## Aplicar un tema

![La página Configurar colores de Chamilo, con la lista de temas, los campos de color y una vista previa de los botones y elementos de formulario](../../../.gitbook/assets/admin-color-themes.png)

1. Desde el panel de administración, en el bloque **Sistema**, haga clic en **Colores**. Se abre la página **Configurar colores de Chamilo**
2. Elija un tema en la lista **Título del tema**. Esto solo muestra una vista previa de sus colores en la página
3. Haga clic en **Seleccionar como tema actual**
4. El tema se aplica de inmediato a la plataforma

Para cambiar los colores del tema seleccionado, modifique los campos de color y haga clic en **Guardar**. Para conservar los cambios en un tema nuevo, haga clic en **Guardar como nuevo tema**, indique un **Título** y confirme. De forma predeterminada, la página solo muestra los colores principales: haga clic en **Mostrar modo avanzado** para editar también los tonos de fondo y de paso del ratón y los colores del texto de los botones. Un campo de color muestra una advertencia cuando su texto no contrasta lo suficiente con su fondo.

## Fondos de página

Algunas páginas muestran una imagen decorativa en su parte inferior, repetida horizontalmente: **Mis cursos** y **Mis sesiones** (un paisaje), las páginas de **Administración** (un paisaje urbano), las páginas de **Gestión de sesiones** (campos) y la **Red social** (un paisaje marino). Cada tema visual incluye estas imágenes.

En la página **Colores**, la sección **Fondos de página** muestra la imagen de cada uno de estos lugares en el tema visual activo. Para cada una, puede:

* **Sustituirla** — Haga clic en **Elegir archivo**, seleccione una imagen PNG, JPEG o WebP de 2 MB como máximo y, a continuación, haga clic en **Enviar**. La imagen se muestra con una altura de 180 píxeles y se repite a lo largo de la página, por lo que una banda ancha cuyos bordes encajen ofrece el mejor resultado.
* **Ocultarla** — Haga clic en **Ocultar** para quitar la imagen de esas páginas y en **Mostrar** para volver a mostrarla. Ocultar una imagen subida la conserva para más adelante.
* **Restablecer la imagen del tema** — Elimina la imagen subida, tras una confirmación, y vuelve a mostrar la imagen que incluye el tema.

Al igual que los logotipos, estas imágenes pertenecen al tema visual activo: en una configuración multi-URL, cada URL con su propio tema tiene sus propias imágenes. Evite modificarlas en el tema predeterminado `chamilo`, cuyas imágenes son los valores predeterminados de todos los demás temas.

Las imágenes subidas se almacenan en el directorio del tema (`var/themes/<theme>/images/bg-<place>-custom.<extension>`, o el almacenamiento remoto de los temas), junto a un archivo `page-backgrounds.json` que registra las opciones. Para sustituir una imagen directamente en el servidor, coloque un archivo llamado `images/bg-landscape.png` (o `bg-cityscape.png`, `bg-fieldscape.png`, `bg-seascape.png`) en el directorio del tema activo: se utiliza siempre que no se haya subido ninguna imagen desde la página. Los navegadores conservan estas imágenes durante un día, por lo que un archivo sustituido en el servidor puede tardar ese tiempo en mostrarse, mientras que una imagen subida se muestra de inmediato.

## Temas por URL

En una configuración multi-URL, cada URL de acceso puede tener su propio tema de color. Esto permite que distintos portales tengan identidades visuales diferenciadas mientras comparten la misma instalación de Chamilo.

## Importar, exportar y mantener temas de color

Los administradores del portal pueden gestionar paquetes ZIP reutilizables de temas de color desde la página **Colores**:

1. Seleccione un tema existente y elija **Exportar tema (ZIP)** para descargar un paquete.
2. Para importar un paquete, en el recuadro **Importar tema de color (ZIP)**, indique un **Nombre del nuevo tema**, seleccione el archivo ZIP y confirme. Solo se aceptan archivos ZIP de menos de 10 MB.
3. Para cambiar el nombre visible de un tema sin modificar su slug técnico, edite su **Título del tema** y haga clic en **Renombrar tema**.
4. Use **Eliminar tema** solo para un tema personalizado que no esté en uso. Los temas integrados y los temas referenciados por la plataforma están protegidos contra la eliminación.

Las importaciones duplicadas y los archivos no válidos se rechazan. Compruebe el uso de los temas en las URL de acceso antes de eliminar recursos personalizados; los escenarios multiportal merecen pruebas adicionales. Consulte [PR de paquetes de temas de color #9404](https://github.com/chamilo/chamilo-lms/pull/9404).

## Consejos

* **Ajuste a su marca** — Elija o personalice un tema que coincida con los colores de marca de su organización
* **Compruebe la legibilidad** — Tras aplicar un tema, verifique que el texto sea legible sobre los colores de fondo, especialmente en situaciones de alto contraste
* **Tenga en cuenta la accesibilidad** — Asegure un contraste de color suficiente para los usuarios con discapacidad visual
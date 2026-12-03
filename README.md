# GITHUB_OBSOLETOS_CONECTA
Creación de catálogo de imágenes para cada tienda y marca (LC y EFE)

## Datos
- **Google Sheet** `10_VQTvW…`: `Sheetgo_Detalle de Inventario` y `Sheetgo_Top10 Obsoletos` (se cargan desde
  MKT SISTEMA, módulo «Lento y Obsoletos», pestaña Obsoletos) y `listado_productos`.
- **Imagen de cada SKU** (`imagenes_feed.py`, igual en el repo de LENTO MOVIMIENTO): primero el feed de la web
  (`https://www.lacuracao.pe/media/feed/google_curacao.txt`, foto vigente, se actualiza a diario; si la web corta
  la descarga a GitHub se pide por la nube de MKT SISTEMA) y, si el SKU no está, `listado_productos`. Si la imagen
  de alguna de las dos ya está en la caché de la laptop (y no es la genérica «Estamos preparando la imagen»), se usa esa.
- **Orden del catálogo de cada tienda**: primero el Top 10 vigente y luego el resto, como siempre; los productos
  sin foto (sin link, sin imagen o con la genérica) o sin precio (vacío, 0 o un texto como «Solicitar precio a
  categoria», que se sigue mostrando tal cual) van al final, también los del Top 10, en el mismo orden entre ellos.
- **Descarga de las fotos**: lacuracao.pe bloquea las descargas desde GitHub, así que las fotos nuevas se bajan con
  `herramientas/actualizar_imagenes.bat` desde la laptop (ver `herramientas/LEEME.md`).

## Resumen para MKT SISTEMA
- El script anota la ejecución en `resumen.json` (`resumen.py`): tiendas OK/error, productos por tienda,
  link del PDF, imágenes faltantes y si la data está al día (Top 10 con vigencia hasta hoy o después).
- El paso «Publicar resumen para MKT SISTEMA» lo sube al release `resumenes` como
  `obsoletos_<run_id>_0.json`. MKT SISTEMA (módulo «Lento y Obsoletos») lo lee y lo guarda 30 días.
  Los archivos de más de 5 días se borran solos del release. Este paso nunca hace fallar el job.

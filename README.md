# Gonza PDF (publico)

Este repositorio es solo el "buzon" de la app **Gonza PDF**: ahi viven los instaladores firmados (en *Releases*),
`version.json`, los mensajes cortos y las fotos que la app muestra. El codigo de la app es privado.

- `version.json` / `version-beta.json`: ultima version disponible y su huella SHA-256.
- `mensajes/mensajes.json`: textos que aparecen al abrir un PDF (maximo 140 caracteres, texto plano).
- `fotos/`: fotos JPEG (hasta 1280 px y 1,5 MB).

Solo el dueno de la cuenta puede escribir aqui. Android solo instala actualizaciones firmadas con la clave original,
asi que un archivo ajeno no se puede instalar como actualizacion.

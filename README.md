# sunbridge-releases

Canal de actualizaciones de SunBridge. Este repositorio lo escribe **solo** el workflow
`release.yml` de `invoicesImportSunAPI`; no se edita a mano.

## Estructura

```
channels/<cliente>.json       manifiesto firmado vigente
channels/<cliente>.json.sig   firma Ed25519 (base64) de los bytes exactos del .json
notes/<cliente>/<version>.md  notas de la version para el cliente
```

Los ZIP **no** viven en el arbol: son assets del Release `<cliente>-v<version>`.

## Como consulta una instalacion

```
https://raw.githubusercontent.com/eFavela-llpGroup/sunbridge-releases/main/channels/<cliente>.json
https://raw.githubusercontent.com/eFavela-llpGroup/sunbridge-releases/main/channels/<cliente>.json.sig
```

El updater de cada servidor verifica la firma con las llaves publicas de
`C:\SunBridge\updater\keys.json` **antes** de interpretar el JSON. Si la firma no
cuadra, no hay actualizacion: no existe el modo "continuar sin firma".

## Reglas de publicacion

- El canal se publica al final, despues de que el asset del release responda y su
  `sha256` coincida con el manifiesto.
- Revertir el canal detiene actualizaciones nuevas, pero no degrada a quien ya
  actualizo: para eso se publica una version mayor que revierte el cambio.
- La llave privada de firma vive solo en el secret `SB_UPDATE_SIGNING_KEY` de
  GitHub Actions y en un respaldo offline. Nunca en este repositorio.

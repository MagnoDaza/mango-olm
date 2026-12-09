# Olm para Mango

Olm es el componente de red multiplataforma de Mango. Conecta el cliente con sitios privados mediante WireGuard. Para el uso cotidiano, consulta la [CLI de Mango](https://github.com/MagnoDaza/mango-cli).

## Compilación

En Linux o macOS, instala Go 1.26 y Make. Ejecuta `make` para generar `bin/olm` o `make go-build-release` para compilar los binarios de distribución.

Los binarios y el instalador de Windows están en las [versiones publicadas](https://github.com/MagnoDaza/mango-olm/releases). La imagen del contenedor es `ghcr.io/magnodaza/mango-olm`.

## Origen y licencia

Este repositorio es una bifurcación de [fosrl/olm](https://github.com/fosrl/olm), desarrollado por Fossorial, Inc. y distribuido bajo la licencia [GNU AGPL-3.0](LICENSE). Consulta [NOTICE](NOTICE) para conocer el origen del código y la fecha de modificación.

Mango es un proyecto independiente y no está afiliado con Fossorial, Inc.

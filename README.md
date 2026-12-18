# UniversoVectorial3D

Proyecto Android independiente para construir y explorar un entorno vectorial 3D.

## Identidad y separación

Este repositorio se reserva exclusivamente para **UniversoVectorial3D**.

No contiene ni debe incorporar código o documentación de:
- LaboratorioExperimental
- La Cosa
- SuperFotómetro

Los proyectos mantienen repositorios, código y documentación independientes.

## Estado inicial verificado

- Proyecto local en Termux: `~/UniversoVectorial3D`
- Módulo Android: `android/`
- Identificador Android: `org.universovectorial3d`
- Versión: `0.1.0` (versionCode 1)
- SDK de compilación: 36
- SDK mínimo: 23
- Compilación debug: verificada como correcta en Termux.
- Pruebas unitarias: 25 superadas en la última ejecución comunicada.
- APK debug generado: `android/app/build/outputs/apk/debug/app-debug.apk`

## Puente UV3D

El puente local `uv3d-bridge` existe en Termux, en:

`~/.universovectorial3d-bridge`

Último estado comunicado:
- Preparado.
- Modo seguro, sin ejecución remota.
- Repositorio pendiente de configurar.

La conexión del puente con este repositorio queda **PENDIENTE** hasta verificar la configuración real del script y establecer el intercambio de archivos. No se habilitará ejecución remota arbitraria.

## Criterios de trabajo

- No afirmar como implementado lo que no se haya comprobado.
- Mantener separados los estados VERIFICADO, IMPLEMENTADO, PENDIENTE y PROPUESTA.
- No sobrescribir documentación histórica sin conservarla.
- Priorizar cambios pequeños, verificables y reversibles.

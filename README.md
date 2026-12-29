# zellij_wizard

Dos utilidades para [Zellij](https://zellij.dev): una página para crear la configuración sin escribir KDL a mano, y `zrun`, que lanza comandos largos en un panel aparte.

**[Instalación](#instalación)** · **[Uso](#uso)** · [Documentación](https://volteret4.github.io/docs/proyectos/zellij_wizard/)

## Instalación

```bash
git clone https://github.com/volteret4/zellij_wizard.git && cd zellij_wizard
```

La página no necesita nada. Para `zrun` (necesita `jq` y `zellij`), ponlo en tu PATH:

```bash
install -Dm755 zrun ~/.local/bin/zrun
```

## Uso

**Configurador:** abre `zellij_config.html` en el navegador, elige las opciones y copia el resultado en tu configuración de Zellij.

**zrun:** ejecuta un comando en otro panel sin quitar el foco, guarda el log y espera a que termine, con su código de salida real:

```bash
zrun -n compilar -- make all
```

El log queda en `~/.local/state/zrun/<proyecto>/`. Fuera de Zellij ejecuta el comando igual, sin panel.

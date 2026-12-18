# Novedades de radio-pi

Cada versión tiene su sección `## X.Y.Z`. El texto de esa sección es lo que se ve en
Panel → Sistema → «Versión de radio-pi» antes de actualizar.

## 2.0.0

- Instalación en un solo comando (`curl … get.sh | sudo bash`), con verificación SHA-256 y resumen final con la dirección, el usuario y la contraseña del panel.
- Panel renovado: interfaz en Svelte + TypeScript, más rápida y más segura (sin scripts en línea).
- Ventanas de confirmación propias; Listas y Horario ya no pierden lo que escribes al refrescarse.
- El panel detecta solo la red local de la casa (ya no hace falta que sea 192.168.0.x).
- Actualizaciones desde el panel: Sistema → «Versión de radio-pi» avisa de las versiones nuevas y las instala con un botón.
- La copia de seguridad guarda solo la programación (listas, horario, etiquetas, ajustes), no el código.

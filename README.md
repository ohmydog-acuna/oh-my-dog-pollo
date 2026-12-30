# Oh My Dog — Control Diario de Pechuga de Pollo

Aplicación web mobile-first para llevar el control diario de materia prima, preparación, apertura vs. cierre y cálculo automático de rendimiento y merma con semáforo para **Oh My Dog**.

## Abrir la app
https://ohmydog-acuna.github.io/oh-my-dog-pollo/

## Características
- Tema oscuro (`#0D0D0D`) con acentos amarillos (`#FFC107`) y botones grandes para operar con una mano en cocina.
- Encabezado con fecha automática (editable), encargado de abrir (**Mariano** por defecto) y encargado de cerrar.
- **Sección 01**: entradas, reserva sobrante y producción diaria (filetes `130 g`, boneless `1 kg`, recortes `130 g`).
- **Sección 02**: control apertura vs. cierre por producto con consumo real automático.
- Semáforo de merma en tiempo real: 🟢 `10%–15%` Excelente · 🟡 `<10%` Cortes muy grandes · 🔴 `>15%` Desperdicio alto.
- Autoguardado en `localStorage` del celular.
- Envío directo del reporte diario por WhatsApp.

# Guía de Administrador

## Acceso al panel

Abrí `http://localhost:8000` e ingresá con tu API Key (configurada en `.env` como `ADMIN_API_KEY`).

## Flujo de una campaña

### 1. Crear campaña
- Ir a **Campañas → Nueva campaña**
- Ingresar título (ej: "Q2 2026") y fecha
- La campaña queda en estado `draft`

### 2. Activar
- En la tabla de campañas, clic en **Activar**
- Solo las campañas `active` aceptan respuestas

### 3. Generar tokens
- Ir a **Tokens**, seleccionar la campaña y el departamento
- Indicar cantidad de empleados y clic en **Generar tokens**
- Copiar o descargar los links y distribuirlos a los empleados

### 4. Monitorear
- El **Dashboard** muestra respuestas en tiempo real por departamento
- Las **Alertas** se generan automáticamente cuando una dimensión supera el umbral

### 5. Cerrar campaña
- Una vez recibidas las respuestas, cerrar la campaña desde **Campañas → Cerrar**
- Los datos quedan disponibles para comparar en campañas futuras

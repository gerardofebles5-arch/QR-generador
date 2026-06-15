# Generador de Códigos QR - Gratis y Sin Límites

Generador de códigos QR totalmente funcional, sin limitaciones, sin pagos y sin tiempos límites. Funciona 100% offline en tu navegador.

## Características

- ✅ **Sin límites**: Genera tantos códigos QR como necesites
- ✅ **Sin pagos**: Totalmente gratis para siempre
- ✅ **Sin tiempos límites**: Úsalo cuando quieras, sin restricciones
- ✅ **100% Offline**: Tus datos nunca salen de tu navegador
- ✅ **Personalización completa**:
  - Texto o URL personalizado
  - Tamaño ajustable (128px - 512px)
  - Colores personalizados (principal y fondo)
  - Nivel de corrección de errores (Bajo, Medio, Cuartil, Alto)
  - Opción de incluir margen
- ✅ **Descarga en múltiples formatos**: PNG y SVG
- ✅ **Interfaz moderna**: Diseño responsive con TailwindCSS
- ✅ **Modo oscuro**: Soporte para tema claro y oscuro

## Tecnologías

- React 19
- Vite
- TailwindCSS
- qrcode.react

## Instalación

1. Clona o descarga este repositorio
2. Instala las dependencias:
```bash
npm install
```

## Uso

### Modo Desarrollo

```bash
npm run dev
```

Abre [http://localhost:5173](http://localhost:5173) en tu navegador.

### Modo Producción

```bash
npm run build
```

Los archivos optimizados se generarán en la carpeta `dist`.

### Previsualizar Producción

```bash
npm run preview
```

## Cómo Usar

1. **Ingresa el texto o URL**: Escribe cualquier texto o enlace en el campo de texto
2. **Personaliza el QR**:
   - Ajusta el tamaño con el control deslizante
   - Selecciona los colores principal y de fondo
   - Elige el nivel de corrección de errores según tus necesidades
   - Activa o desactiva el margen
3. **Descarga**: Haz clic en "Descargar PNG" o "Descargar SVG" para guardar tu código QR

## Niveles de Corrección de Errores

- **L (Bajo - 7%)**: Para ambientes limpios, mínimo de corrección
- **M (Medio - 15%)**: Para uso general, balance entre tamaño y corrección
- **Q (Cuartil - 25%)**: Para ambientes con posibles daños
- **H (Alto - 30%)**: Máxima protección contra daños

## Privacidad

Este generador funciona completamente en tu navegador. Ningún dato se envía a servidores externos. Tienes control total sobre tus códigos QR generados.

## Licencia

Este proyecto es de código abierto y gratuito. Úsalo como desees.

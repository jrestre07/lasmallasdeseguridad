# 🛡️ Las Mallas de Seguridad - Sitio Web Profesional

Una página web profesional, moderna y totalmente responsiva para tu empresa de mallas de seguridad para niños y mascotas.

## 📁 Estructura del Proyecto

```
las-mallas-seguridad/
├── index.html          # Página principal
├── css/
│   └── styles.css      # Estilos (moderno y minimalista)
├── js/
│   └── script.js       # Interactividad y funcionalidad
├── img/                # Directorio para imágenes
└── README.md          # Este archivo
```

## 🚀 Características

✅ **Diseño Responsivo** - Se adapta perfectamente a todos los dispositivos
✅ **Moderno y Minimalista** - Interfaz limpia y profesional
✅ **Navegación Smooth** - Desplazamiento suave entre secciones
✅ **Formulario de Contacto** - Funcional con validaciones
✅ **Galería de Trabajos** - Muestra tus proyectos realizados
✅ **Menú Hamburguesa** - Responsive navigation para móviles
✅ **Efecto Parallax** - Efectos visuales modernos
✅ **Botón Volver Arriba** - Navegación mejorada
✅ **SEO Amigable** - Meta tags y estructura semantic

## 📋 Secciones Incluidas

1. **Encabezado/Navegación** - Sticky header con menú responsivo
2. **Hero** - Sección principal con llamada a la acción
3. **Beneficios** - 6 cards con ventajas de tu servicio
4. **Productos** - 3 productos principales con información
5. **Galería** - Galería de 6 proyectos realizados
6. **CTA** - Llamada a la acción secundaria
7. **Contacto** - Formulario y información de contacto
8. **Footer** - Pie de página

## 🎨 Colores Utilizados

- **Azul Primario**: #2c3e50 (encabezados, fondos)
- **Azul Secundario**: #3498db (botones, enlaces)
- **Gris Claro**: #ecf0f1 (fondos alternativos)
- **Gris Oscuro**: #34495e (texto)
- **Rojo Acento**: #e74c3c (errores, énfasis)

## 🛠️ Cómo Personalizar

### 1. Cambiar el Nombre de la Empresa
En `index.html`, línea 36:
```html
<h1>🛡️ Las Mallas de Seguridad</h1>
```

### 2. Actualizar Información de Contacto
En la sección de contacto (`index.html`, aprox. línea 180):
```html
<p><a href="tel:+34123456789">+34 123 456 789</a></p>
<p><a href="mailto:info@lasmallasdeseguridad.com">info@lasmallasdeseguridad.com</a></p>
```

### 3. Agregar Imágenes
1. Copia tus imágenes al directorio `img/`
2. Actualiza las rutas en `index.html` para que coincidan

Ejemplo:
```html
<img src="img/malla-ventana.jpg" alt="Malla para Ventana">
```

### 4. Cambiar Colores
En `css/styles.css`, variables CSS (líneas 1-9):
```css
:root {
    --primary-color: #2c3e50;
    --secondary-color: #3498db;
    --accent-color: #e74c3c;
    /* ... */
}
```

### 5. Modificar Productos
En la sección "Nuestros Productos" (`index.html`, aprox. línea 118):
```html
<div class="producto-card">
    <div class="producto-image">
        <img src="img/malla-ventana.jpg" alt="Descripción">
    </div>
    <h3>Nombre del Producto</h3>
    <p>Descripción del producto</p>
    <div class="producto-price">Precio</div>
</div>
```

## 📱 Responsividad

- **Desktop**: Versión completa con todas las características
- **Tablet** (≤ 768px): Menú adaptado, layouts reorganizados
- **Teléfono** (≤ 576px): Versión mobile completa

## ⚙️ Funcionalidades JavaScript

### Formulario de Contacto
- Validación de campos obligatorios
- Validación de email
- Mensajes de error/éxito personalizados
- Prevención de envíos duplicados

### Navegación
- Menú hamburguesa automático en móviles
- Cierre del menú al hacer clic en enlaces
- Scroll suave a las secciones
- Indicador de sección activa

### Efectos Visuales
- Animaciones de entrada al scroll
- Hover effects en tarjetas
- Parallax ligero en hero
- Botón "Volver Arriba" automático

## 📧 Integración de Email (Próximos Pasos)

Actualmente el formulario simula un envío. Para hacerlo funcional:

### Opción 1: Usar Formspree (Recomendado - Fácil)
1. Ve a [formspree.io](https://formspree.io)
2. Crea una cuenta y nuevo proyecto
3. Obtén tu ID de formulario
4. En `index.html`, línea 211, cambia:
```html
<form class="contacto-form" id="formulario-contacto" action="https://formspree.io/f/TU_ID" method="POST">
```

### Opción 2: Usar un Servidor Backend
- Node.js + Express
- Python + Flask
- PHP
- [Sendgrid API](https://sendgrid.com)

## 🎯 mejoras Futuras Sugeridas

1. **Blog** - Agregar sección de artículos/tips
2. **Testimonios** - Comentarios de clientes
3. **Chatbot** - Asistente virtual
4. **Integración con Maps** - Ubicación en el mapa
5. **Carrito de Compras** - Si decides vender online
6. **Sistema de Reservas** - Para citas de instalación
7. **Newsletter** - Suscripción a noticias
8. **Análitica** - Google Analytics

## 🚢 Despliegue

### Opción 1: Hosting Gratuito (Vercel, Netlify)
1. Sube tu proyecto a [GitHub](https://github.com)
2. Conecta tu repositorio a [Vercel](https://vercel.com) o [Netlify](https://netlify.com)
3. ¡Tu sitio estará en vivo en minutos!

### Opción 2: Hosting Pagado
- Contrata desde $3-5 USD/mes en Bluehost, SiteGround, etc.
- Sube archivos por FTP

## 📝 Notas Importantes

- No olvides suscribir propias imágenes en la carpeta `img/`
- Actualiza la información de contacto con tus datos reales
- Prueba en diferentes navegadores y dispositivos
- Considera agregar un certificado SSL (https://)

## 📞 Soporte

Para dudas sobre personalización:
1. Revisa el código HTML, CSS y JavaScript
2. Los comentarios en el código te ayudarán a entender cada sección
3. Consulta la documentación: [MDN Web Docs](https://developer.mozilla.org)

---

**¡Tu sitio web está listo para destacar tu negocio!** 🚀

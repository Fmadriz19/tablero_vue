# Tablero de Control para Retail (Venezuela) en Vue 3

Este es una landing page donde se pueden observar productos y estadísticas recolectadas del consumo de una API. Permite filtrar los productos mediante categorías y rango de precios. A medida que se aplican los filtros, las estadísticas se actualizan dinámicamente según los productos visibles en la tabla. Al presionar una línea de la tabla, se muestra el producto seleccionado en una carta flotante.

## 🚀 Cómo clonar e instalar el proyecto

```bash
# Clona el repositorio
git clone https://github.com/tu-usuario/tablero_vue.git

# Entra a la carpeta del proyecto
cd tablero_vue

# Instala las dependencias
npm install

# Inicia el servidor de desarrollo
npm run dev
```

> Asegúrate de tener [Node.js](https://nodejs.org/) instalado.

## Decisiones Técnicas

La decisión más relevante sin duda fue cómo evitar las peticiones de cada API de manera repetitiva. La manera más óptima es consumir cada API en el componente padre y pasar los resultados a los componentes hijos:

- https://fakestoreapi.com/products (Productos)
- https://fakestoreapi.com/products/categories (Categorías a usar en filtros)
- https://pydolarve.org/api/v2/tipo-cambio?currency=usd (Tasa de cambio USD a VES)

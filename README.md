<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>FusionFit | Aliado Comercial Estratégico</title>
    <!-- Carga de Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Configuración de colores y fuente -->
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        'fusion-blue': '#1D4ED8', // Azul de Confianza (Base)
                        'fusion-green': '#059669', // Verde de Energía (Acento)
                        'dark-bg': '#0F172A', // Fondo oscuro premium
                        'light-card': '#FFFFFF', // Blanco puro para tarjetas
                        'accent-orange': '#F97316', // Naranja para CTA y Destacados
                    }
                }
            }
        }
    </script>
    <style>
        /* Estilos base */
        body {
            font-family: 'Inter', sans-serif;
            background-color: #F3F4F6;
        }
        /* Efecto de sombra profesional */
        .simple-shadow {
            box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05);
        }
        /* Estilo para los títulos de sección más llamativos */
        .section-title {
            position: relative;
            display: inline-block;
            padding-bottom: 5px;
        }
        .section-title::after {
            content: '';
            position: absolute;
            width: 50%;
            height: 4px;
            bottom: 0;
            left: 25%;
            background-color: #F97316; /* Color de acento */
            border-radius: 2px;
        }
    </style>
</head>
<body class="min-h-screen flex flex-col">


    <!-- Encabezado / Barra de Navegación -->
    <header class="bg-white shadow-lg sticky top-0 z-10">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-4 flex justify-between items-center">
            <a href="#" class="text-3xl font-extrabold text-fusion-blue tracking-wider">
                Fusion<span class="text-fusion-green">Fit</span>
            </a>
            <!-- Navegación simplificada -->
            <nav class="hidden md:flex space-x-6">
                <a href="#inicio" class="text-gray-600 font-medium hover:text-fusion-green transition duration-300">Propuesta</a>
                <a href="#socios" class="text-gray-600 font-medium hover:text-fusion-green transition duration-300">Clientes Clave</a>
                <a href="#producto" class="text-gray-600 font-medium hover:text-fusion-green transition duration-300">Producto Estrella</a>
                <a href="#contacto" class="text-gray-600 font-medium hover:text-fusion-green transition duration-300">Contacto</a>
            </nav>
        </div>
    </header>


    <main class="flex-grow">
       
        <!-- 1. Sección Principal (Inicio) - IMPACTO VISUAL DE CABECERA -->
        <section id="inicio" class="bg-dark-bg text-white py-24 sm:py-40 relative overflow-hidden border-b-8 border-fusion-green">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center relative z-10">
                <p class="text-accent-orange text-xl font-bold mb-3 tracking-widest uppercase animate-pulse">Presentación a Socios</p>
                <h1 class="text-5xl sm:text-7xl font-extrabold mb-6 leading-tight">
                    FusionFit: Calidad Asegurada y <br> <span class="text-fusion-green">Máxima Ganancia.</span>
                </h1>
                <p class="text-2xl text-gray-300 mb-10 max-w-4xl mx-auto border-t-2 border-b-2 border-indigo-500/50 py-3">
                    FusionFit te ofrece productos top para deportistas con una ganancia segura para tu negocio, sea cual sea tu tipo de cliente.
                </p>
                <a href="#oferta-sencilla" class="inline-block bg-fusion-green hover:bg-emerald-700 text-white font-bold py-4 px-12 rounded-full shadow-xl transition duration-300 transform hover:scale-105 uppercase tracking-wider">
                    Ver Plan Estratégico
                </a>
            </div>
        </section>


        <!-- 2. Oferta Simple para Tipos de Cliente (CUADRÍCULAS LLAMATIVAS) -->
        <section id="oferta-sencilla" class="py-16 sm:py-24 bg-white">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <h2 class="text-4xl font-extrabold text-center text-fusion-blue mb-4 section-title mx-auto">NUESTRA ESTRATEGIA ADAPTADA A TU NEGOCIO</h2>
                <p class="text-center text-xl text-gray-600 mb-16 max-w-3xl mx-auto">
                    Tres soluciones directas para asegurar la venta y el margen de beneficio.
                </p>


                <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                   
                    <!-- Tarjeta: Gimnasios -->
                    <div class="bg-gray-100 p-8 rounded-2xl simple-shadow border-4 border-fusion-blue/50 hover:bg-fusion-blue/10 transition duration-300">
                        <div class="text-4xl text-fusion-blue font-extrabold mb-3">01</div>
                        <h3 class="text-2xl font-bold text-gray-900 mb-3 uppercase border-b-2 border-fusion-blue/30 pb-2">Para Gimnasios</h3>
                        <p class="text-lg text-gray-700">
                            Suministra en tu barra de batidos. Mayor margen y fidelizar a tus socios.
                        </p>
                    </div>


                    <!-- Tarjeta: Tiendas de Nutrición -->
                    <div class="bg-gray-100 p-8 rounded-2xl simple-shadow border-4 border-fusion-green/50 hover:bg-fusion-green/10 transition duration-300">
                        <div class="text-4xl text-fusion-green font-extrabold mb-3">02</div>
                        <h3 class="text-2xl font-bold text-gray-900 mb-3 uppercase border-b-2 border-fusion-green/30 pb-2">Para Tiendas</h3>
                        <p class="text-lg text-gray-700">
                            Acceso a toda la línea. Catálogo único para un cliente especializado.
                        </p>
                    </div>


                    <!-- Tarjeta: Clubes Deportivos -->
                    <div class="bg-gray-100 p-8 rounded-2xl simple-shadow border-4 border-fusion-blue/50 hover:bg-fusion-blue/10 transition duration-300">
                        <div class="text-4xl text-fusion-blue font-extrabold mb-3">03</div>
                        <h3 class="text-2xl font-bold text-gray-900 mb-3 uppercase border-b-2 border-fusion-blue/30 pb-2">Para Clubes</h3>
                        <p class="text-lg text-gray-700">
                            Nutrición para el equipo. Volumen a precio de equipo y cero riesgo de dopaje.
                        </p>
                    </div>


                </div>
            </div>
        </section>




        <!-- 3. Búsqueda de Información (Socios Ideales) - Diseño de lista llamativo -->
        <section id="socios" class="py-16 sm:py-24 bg-gray-100">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <h2 class="text-4xl font-extrabold text-center text-fusion-blue mb-4 section-title mx-auto">
                    NUESTROS 3 SOCIOS IDEALES
                </h2>
                <p class="text-center text-xl text-gray-600 mb-16 max-w-4xl mx-auto">
                    Clientes que garantizan volumen constante y crecimiento de marca.
                </p>


                <div class="space-y-8 max-w-5xl mx-auto">
                   
                    <!-- Cliente 1: Minorista Grande -->
                    <div class="bg-light-card p-6 rounded-xl simple-shadow border-l-8 border-accent-orange flex items-start space-x-4 hover:shadow-xl transition duration-300">
                        <div class="text-4xl font-extrabold text-accent-orange mr-4">①</div>
                        <div>
                            <h3 class="text-2xl font-bold text-gray-900">Tienda Deportiva Minorista (Decathlon)</h3>
                            <h4 class="font-semibold text-lg text-fusion-green mt-1 mb-2">Razón de Interés: Impacto Masivo</h4>
                            <p class="text-gray-700">
                                Decathlon siempre busca nuevos productos que ayuden a las personas a hacer deporte y a sentirse bien, como suplementos, vitaminas y alimentos saludables.
                            </p>
                        </div>
                    </div>


                    <!-- Cliente 2: Mayorista Online -->
                    <div class="bg-light-card p-6 rounded-xl simple-shadow border-l-8 border-fusion-blue flex items-start space-x-4 hover:shadow-xl transition duration-300">
                        <div class="text-4xl font-extrabold text-fusion-blue mr-4">②</div>
                        <div>
                            <h3 class="text-2xl font-bold text-gray-900">Distribuidor Mayorista Online (BigBuy)</h3>
                            <h4 class="font-semibold text-lg text-fusion-green mt-1 mb-2">Razón de Interés: Logística y Volumen</h4>
                            <p class="text-gray-700">
                                BigBuy siempre busca nuevos tipos de productos que se vendan rápido y que la gente compre todo el tiempo, como los de nutrición deportiva, ejercicio y bienestar.
                            </p>
                        </div>
                    </div>


                    <!-- Cliente 3: Cadena de Gimnasios -->
                    <div class="bg-light-card p-6 rounded-xl simple-shadow border-l-8 border-accent-orange flex items-start space-x-4 hover:shadow-xl transition duration-300">
                        <div class="text-4xl font-extrabold text-accent-orange mr-4">③</div>
                        <div>
                            <h3 class="text-2xl font-bold text-gray-900">Cadena de Gimnasios Nacional (Fitness Park España)</h3>
                            <h4 class="font-semibold text-lg text-fusion-green mt-1 mb-2">Razón de Interés: Pedido Frecuente</h4>
                            <p class="text-gray-700">
                                Fitness Park siempre busca nuevos productos que ayuden a sus socios a entrenar mejor y a cuidar su salud, como suplementos deportivos y vitaminas
                            </p>
                        </div>
                    </div>


                </div>


            </div>
        </section>


        <!-- 4. Argumentario de Venta (FusionFit Energy) - Diseño de columnas coloridas y Botón de IA -->
        <section id="producto" class="py-16 sm:py-24 bg-dark-bg text-white">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <h2 class="text-4xl font-extrabold text-center text-fusion-green mb-4 section-title mx-auto">
                    4. FUSIONFIT ENERGY: NUESTRA CLAVE
                </h2>
                <p class="text-center text-xl text-gray-300 mb-16 max-w-4xl mx-auto">
                    El producto Nature Boost, que se vende por su efecto inmediato y su fórmula segura.
                </p>


                <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6 mb-12">
                   
                    <!-- Bloque 1: Atributos -->
                    <div class="bg-gray-800 p-6 rounded-xl simple-shadow border-t-8 border-fusion-blue">
                        <h3 class="text-2xl font-bold text-fusion-blue mb-3">Atributos</h3>
                        <p class="text-lg text-gray-300">
                            Rápido y sin azúcares. Totalmente certificado y seguro.
                        </p>
                    </div>
                   
                    <!-- Bloque 2: Composición -->
                    <div class="bg-gray-800 p-6 rounded-xl simple-shadow border-t-8 border-fusion-green">
                        <h3 class="text-2xl font-bold text-fusion-green mb-3">Composición</h3>
                        <p class="text-lg text-gray-300">
                            Aminoácidos para el músculo y mente. Vitaminas B contra el cansancio.
                        </p>
                    </div>


                    <!-- Bloque 3: Beneficios -->
                    <div class="bg-gray-800 p-6 rounded-xl simple-shadow border-t-8 border-fusion-blue">
                        <h3 class="text-2xl font-bold text-fusion-blue mb-3">Beneficios</h3>
                        <p class="text-lg text-gray-300">
                            Energía limpia sin bajones. Más aguante y concentración total.
                        </p>
                    </div>


                    <!-- Bloque 4: Aplicaciones Prácticas -->
                    <div class="bg-gray-800 p-6 rounded-xl simple-shadow border-t-8 border-fusion-green">
                        <h3 class="text-2xl font-bold text-fusion-green mb-3">Aplicación</h3>
                        <p class="text-lg text-gray-300">
                            Se toma 30 minutos antes de entrenar. Venta por impulso en el mostrador.
                        </p>
                    </div>
                </div>
               
                <!-- Integración Gemini: Generador de Marketing (Diseño Mejorado) -->
                <div class="bg-gray-900 p-8 rounded-xl simple-shadow border-4 border-accent-orange text-center max-w-3xl mx-auto">
                    <h3 class="text-3xl font-extrabold text-accent-orange mb-4">
                        ✨ HERRAMIENTA DE VENTA RÁPIDA (IA)
                    </h3>
                    <p class="text-gray-300 mb-6">
                        Genera un texto de venta profesional para que tu socio (tienda online) use de inmediato:
                    </p>
                    <button onclick="generateMarketingCopy()" class="bg-accent-orange hover:bg-orange-600 text-white font-bold py-3 px-10 rounded-lg transition duration-300 transform hover:scale-105 uppercase">
                        Generar Copy de Venta
                    </button>
                   
                    <div id="marketing-output" class="mt-8 p-5 bg-gray-800 rounded-lg text-left text-gray-200 min-h-[80px] flex items-center justify-center border border-gray-600">
                        <p class="text-gray-400 italic">Presiona el botón para generar una descripción de producto atractiva con IA.</p>
                    </div>
                </div>
            </div>
        </section>
       
        <!-- 5. Oferta Comercial Personalizada - Diseño de dos columnas de datos -->
        <section id="oferta-personalizada" class="py-16 sm:py-24 bg-white">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <h2 class="text-4xl font-extrabold text-center text-fusion-blue mb-4 section-title mx-auto">
                    5. OFERTA ESPECÍFICA: TIENDA ONLINE 'FITMAX'
                </h2>
                <p class="text-center text-xl text-gray-600 mb-16 max-w-4xl mx-auto">
                    Propuesta enfocada en la tienda online para asegurar ventas rápidas y diversidad.
                </p>


                <div class="grid grid-cols-1 md:grid-cols-2 gap-8 max-w-5xl mx-auto">
                   
                    <!-- Columna Izquierda: Productos y Precios -->
                    <div class="space-y-6">
                        <div class="bg-gray-100 p-6 rounded-xl simple-shadow border-l-8 border-fusion-green">
                            <h3 class="text-2xl font-bold text-gray-900 mb-2 uppercase">Productos</h3>
                            <p class="text-lg text-gray-700">
                                Pack de Éxito: Proteínas, Creatina y nuestras vitaminas de alto margen.
                            </p>
                        </div>
                        <div class="bg-gray-100 p-6 rounded-xl simple-shadow border-l-8 border-fusion-blue">
                            <h3 class="text-2xl font-bold text-gray-900 mb-2 uppercase">Precios</h3>
                            <p class="text-lg text-gray-700">
                                Descuento base del 35%. Sube al 45% si el pedido supera los 5.000 euros.
                            </p>
                        </div>
                    </div>


                    <!-- Columna Derecha: Condiciones y Logística -->
                    <div class="space-y-6">
                        <div class="bg-gray-100 p-6 rounded-xl simple-shadow border-l-8 border-fusion-green">
                            <h3 class="text-2xl font-bold text-gray-900 mb-2 uppercase">Condiciones</h3>
                            <p class="text-lg text-gray-700">
                                Envío gratis si pides más de 500 euros. 90 días para cambios o incidencias de envios.
                            </p>
                        </div>
                        <div class="bg-gray-100 p-6 rounded-xl simple-shadow border-l-8 border-fusion-blue">
                            <h3 class="text-2xl font-bold text-gray-900 mb-2 uppercase">Soporte</h3>
                            <p class="text-lg text-gray-700">
                                Acceso al equipo de marketing de FusionFit para campañas conjuntas.
                            </p>
                        </div>
                    </div>


                </div>
            </div>
        </section>


        <!-- 6. Ingrediente Innovador - Cuadrícula con Botón de IA de Búsqueda -->
        <section id="ingrediente-innovador" class="py-16 sm:py-24 bg-dark-bg text-white">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <h2 class="text-4xl font-extrabold text-center text-fusion-blue mb-4 section-title mx-auto">
                    6. INGREDIENTE CLAVE: COLÁGENO HIDROLIZADO
                </h2>
                <p class="text-center text-xl text-gray-300 mb-16 max-w-4xl mx-auto">
                    No es una moda. Es la solución para que el deportista siga entrenando sin lesiones.
                </p>


                <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                   
                    <!-- Ventaja 1: Salud Articular y Prevención -->
                    <div class="bg-gray-800 p-6 rounded-xl simple-shadow border-4 border-fusion-green/50">
                        <h3 class="text-2xl font-bold text-fusion-green mb-3">Salud Articular</h3>
                        <p class="text-lg text-gray-300">
                            Quita dolor y rigidez. Es el seguro contra el desgaste en rodillas y tendones.
                        </p>
                    </div>
                   
                    <!-- Ventaja 2: Alta Absorción -->
                    <div class="bg-gray-800 p-6 rounded-xl simple-shadow border-4 border-fusion-blue/50">
                        <h3 class="text-2xl font-bold text-fusion-blue mb-3">Eficacia Total</h3>
                        <p class="text-lg text-gray-300">
                            El cuerpo lo usa todo. Clientes notan el efecto y vuelven a comprar.
                        </p>
                    </div>


                    <!-- Ventaja 3: Recuperación -->
                    <div class="bg-gray-800 p-6 rounded-xl simple-shadow border-4 border-fusion-green/50">
                        <h3 class="text-2xl font-bold text-fusion-green mb-3">Recuperación</h3>
                        <p class="text-lg text-gray-300">
                            Sana más rápido las lesiones. Reduce el tiempo que el deportista está inactivo.
                        </p>
                    </div>
                </div>


                <!-- Integración Gemini: Análisis de Tendencias (Diseño Mejorado) -->
                <div class="bg-gray-900 p-8 rounded-xl simple-shadow border-4 border-accent-orange text-center max-w-4xl mx-auto mt-12">
                    <h3 class="text-3xl font-extrabold text-accent-orange mb-4">
                        ✨ ANÁLISIS DE TENDENCIAS EN TIEMPO REAL (IA)
                    </h3>
                    <p class="text-gray-300 mb-6">
                        Consulta a la IA las últimas tendencias de mercado sobre este ingrediente clave:
                    </p>
                    <button onclick="analyzeMarketTrends()" class="bg-accent-orange hover:bg-orange-600 text-white font-bold py-3 px-10 rounded-lg transition duration-300 transform hover:scale-105 uppercase">
                        Ver Estado del Mercado
                    </button>
                   
                    <div id="tendencias-output" class="mt-8 p-5 bg-gray-800 rounded-lg text-left text-gray-200 min-h-[80px] flex items-center justify-center border border-gray-600">
                        <p class="text-gray-400 italic">Presiona el botón para obtener información actualizada del mercado con IA.</p>
                    </div>
                </div>


            </div>
        </section>




        <!-- 7. Mejora de Envase y Etiquetado - Diseño de dos columnas de texto -->
        <section id="packaging" class="py-16 sm:py-24 bg-gray-100">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <h2 class="text-4xl font-extrabold text-center text-gray-800 mb-4 section-title mx-auto">
                    7. IMAGEN Y CONFIANZA: EL ENVASE DE FUSIONFIT
                </h2>
                <p class="text-center text-xl text-gray-600 mb-16 max-w-4xl mx-auto">
                    Nos enfocamos en la sostenibilidad y la transparencia para ganar la confianza del cliente final.
                </p>


                <div class="grid grid-cols-1 md:grid-cols-2 gap-12 max-w-5xl mx-auto">
                   
                    <!-- Bloque Izquierdo: Diseño -->
                    <div class="bg-light-card p-8 rounded-xl simple-shadow border-l-8 border-fusion-green">
                        <h3 class="text-2xl font-bold text-fusion-green mb-4">
                            Mejoras de Diseño
                        </h3>


                        <ul class="space-y-6 text-gray-700 list-disc ml-5 text-lg">
                            <li>
                                <span class="font-bold text-gray-900">Plástico 100% Reciclado:</span> El consumidor elige la marca que cuida el medio ambiente.
                            </li>
                            <li>
                                <span class="font-bold text-gray-900">Etiqueta con Código QR:</span> El cliente ve los análisis de laboratorio y confirma la pureza.
                            </li>
                        </ul>
                    </div>


                    <!-- Bloque Derecho: Impacto en Ventas -->
                    <div class="bg-light-card p-8 rounded-xl simple-shadow border-l-8 border-fusion-blue">
                        <h3 class="text-2xl font-bold text-fusion-blue mb-4">
                            Impacto en la Ganancia
                        </h3>


                        <ul class="space-y-6 text-gray-700 list-disc ml-5 text-lg">
                            <li>
                                <span class="font-bold text-gray-900">Ventas Súper Fáciles:</span> El QR elimina dudas. La compra en línea es más rápida.
                            </li>
                            <li>
                                <span class="font-bold text-gray-900">Tu Ganancia Sube:</span> Mejor imagen permite un precio más alto. Mejor margen para el socio.
                            </li>
                        </ul>
                    </div>
                </div>
            </div>
        </section>




        <!-- 8. Sección de Contacto (Llamada a la Acción) -->
        <section id="contacto" class="bg-fusion-blue py-16 sm:py-20 border-t-8 border-accent-orange">
            <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
                <h2 class="text-4xl font-extrabold text-white mb-4 section-title mx-auto">8. HABLEMOS DE NÚMEROS</h2>
                <p class="text-xl text-indigo-200 mb-10 font-medium">
                    Contacta con nuestro equipo. Propuesta clara y sin compromiso en 24 horas. ¡Es el momento de crecer!
                </p>
                <!-- Formulario Simple (sin funcionalidad de envío real) -->
                <form class="bg-white p-8 rounded-xl simple-shadow space-y-4">
                    <input type="text" placeholder="Nombre de tu Empresa" class="w-full p-4 border-2 border-gray-200 rounded-lg focus:ring-fusion-green focus:border-fusion-green text-lg" required>
                    <input type="email" placeholder="Correo Electrónico de Contacto" class="w-full p-4 border-2 border-gray-200 rounded-lg focus:ring-fusion-green focus:border-fusion-green text-lg" required>
                    <select class="w-full p-4 border-2 border-gray-200 rounded-lg focus:ring-fusion-green focus:border-fusion-green text-lg">
                        <option>Soy un Gimnasio o Centro Fitness</option>
                        <option>Soy una Tienda o Vendo Online</option>
                        <option>Soy un Club o Equipo Deportivo</option>
                        <option>Otro (Distribuidor o Mayorista)</option>
                    </select>
                    <textarea placeholder="Cuéntanos un poco sobre tu negocio y tu interés..." rows="4" class="w-full p-4 border-2 border-gray-200 rounded-lg focus:ring-fusion-green focus:border-fusion-green text-lg"></textarea>
                    <button type="submit" class="w-full bg-accent-orange hover:bg-orange-600 text-white font-extrabold py-4 rounded-lg transition duration-300 transform hover:scale-[1.01] uppercase tracking-wide shadow-lg">
                        Quiero mi Propuesta Comercial
                    </button>
                    <p class="text-sm text-gray-500 mt-3">Tus datos están seguros y protegidos por FusionFit.</p>
                </form>
            </div>
        </section>


    </main>


    <!-- Pie de Página -->
    <footer class="bg-dark-bg text-gray-400 py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
            <p>© 2025 FusionFit. Derechos Reservados. Creado por el equipo comercial B2B.</p>
        </div>
    </footer>


</body>


<!-- SCRIPT DE GENERACIÓN DE CONTENIDO Y IMÁGENES CON GEMINI API (SOLO TEXTO FUNCIONAL) -->
<script>
    // Se han ELIMINADO todas las llamadas a la API de Imagen para evitar errores 401 y 500.
    // Solo se mantiene la funcionalidad de generación de texto con Gemini para Marketing y Análisis.


    const apiKey = "";
    const textModel = 'gemini-2.5-flash-preview-09-2025';
    const textApiUrl = `https://generativelanguage.googleapis.com/v1beta/models/${textModel}:generateContent?key=${apiKey}`;


    /**
     * Utilidad para reintentar la llamada a fetch con backoff exponencial
     */
    async function retryFetch(url, options, maxRetries = 3) {
        for (let i = 0; i < maxRetries; i++) {
            const delay = Math.pow(2, i) * 1000;
            if (i > 0) await new Promise(resolve => setTimeout(resolve, delay));
           
            try {
                const response = await fetch(url, options);


                if (response.status >= 500 || response.status === 429) {
                    if (i === maxRetries - 1) {
                        throw new Error(`Servidor inaccesible tras ${maxRetries} intentos (Status ${response.status})`);
                    }
                    continue; // Reintentar
                }


                return response;


            } catch (error) {
                if (i === maxRetries - 1) throw error;
            }
        }
        throw new Error("Failed to fetch after multiple retries.");
    }


    /**
     * Llama al API de Gemini para generar texto (con o sin Google Search).
     */
    async function callGeminiText(userQuery, targetElementId, useSearch = false, systemPrompt = null) {
        const targetElement = document.getElementById(targetElementId);
        if (!targetElement) return;


        // Mostrar cargador
        targetElement.innerHTML = `
            <div class="flex items-center space-x-2 text-fusion-green">
                <div class="loader w-5 h-5 border-2 border-fusion-green border-t-transparent animate-spin"></div>
                <span>Analizando y generando contenido...</span>
            </div>
        `;
        targetElement.classList.remove('text-gray-400');


        const payload = {
            contents: [{ parts: [{ text: userQuery }] }],
            systemInstruction: systemPrompt ? { parts: [{ text: systemPrompt }] } : undefined,
            tools: useSearch ? [{ "google_search": {} }] : undefined,
        };


        try {
            const response = await retryFetch(textApiUrl, {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify(payload)
            });


            if (!response.ok) {
                const errorText = await response.text();
                throw new Error(`Error HTTP: ${response.status}. Detalle: ${errorText.substring(0, 50)}...`);
            }


            const result = await response.json();
            const candidate = result.candidates?.[0];


            if (candidate && candidate.content?.parts?.[0]?.text) {
                let text = candidate.content.parts[0].text;
               
                // Procesar citaciones si se usó Google Search
                let sourcesHtml = '';
                if (useSearch) {
                    const groundingMetadata = candidate.groundingMetadata;
                    if (groundingMetadata && groundingMetadata.groundingAttributions) {
                        const sources = groundingMetadata.groundingAttributions
                            .map(attr => ({
                                uri: attr.web?.uri,
                                title: attr.web?.title,
                            }))
                            .filter(source => source.uri && source.title);


                        if (sources.length > 0) {
                            sourcesHtml = `<div class="mt-4 text-xs text-gray-400 border-t border-gray-700 pt-2">
                                <p class="font-semibold">Fuentes Consultadas:</p>
                                ${sources.map((s, i) => `<a href="${s.uri}" target="_blank" class="block truncate hover:text-fusion-green">${i + 1}. ${s.title}</a>`).join('')}
                            </div>`;
                        }
                    }
                }
               
                const formattedText = text.replace(/\n/g, '<br>');
                targetElement.innerHTML = `<p class="font-medium">${formattedText}</p>${sourcesHtml}`;
            } else {
                targetElement.innerHTML = `<p class="text-red-400">Error: No se pudo generar el contenido. Respuesta de la IA vacía.</p>`;
            }


        } catch (error) {
            console.error("Error al llamar al API de texto:", error);
            targetElement.innerHTML = `<p class="text-red-400">Error de conexión o datos. Intenta de nuevo. (${error.message.substring(0, 80)}...)</p>`;
        }
    }




    // --- FUNCIONES ESPECÍFICAS DE LA APP (LLAMADAS DE USUARIO) ---


    function generateMarketingCopy() {
        const prompt = "Actúa como un copywriter de fitness. Crea una descripción de producto muy atractiva, concisa y fácil de vender (máximo 4 líneas) para FusionFit Energy, basándote en que es rápido, sin azúcar, da energía limpia y aumenta la concentración. No uses listas ni emojis.";
        callGeminiText(prompt, 'marketing-output', false);
    }


    function analyzeMarketTrends() {
        const prompt = "Como analista de mercado, encuentra e informa en un párrafo conciso el estado actual de la demanda o las tendencias de suplementos de colágeno hidrolizado en el mercado deportivo de habla hispana, incluyendo cualquier novedad relevante. Cita tus fuentes.";
        callGeminiText(prompt, 'tendencias-output', true);
    }
</script>

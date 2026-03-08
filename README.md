<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Darlyn Games_ISEND</title>
    <!-- Importar Tailwind CSS para los estilos -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Importar FontAwesome para los iconos -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <script>
        // Configuración personalizada de colores en Tailwind
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        gamer: {
                            dark: '#0f172a',
                            card: '#1e293b',
                            accent: '#8b5cf6', // Morado
                            highlight: '#3b82f6' // Azul
                        }
                    }
                }
            }
        }
    </script>
    <style>
        /* Animación suave para toda la página */
        html {
            scroll-behavior: smooth;
        }
        /* Efecto de resplandor para textos destacados */
        .text-glow {
            text-shadow: 0 0 10px rgba(139, 92, 246, 0.5);
        }
    </style>
</head>
<body class="bg-gamer-dark text-white font-sans antialiased selection:bg-gamer-accent selection:text-white">

    <!-- Barra de Navegación -->
    <nav class="sticky top-0 z-50 bg-gamer-dark/90 backdrop-blur-sm border-b border-gray-800">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-16">
                <div class="flex items-center gap-2">
                    <i class="fa-solid fa-gamepad text-gamer-accent text-2xl"></i>
                    <span class="font-bold text-xl tracking-wider">Darlyn Games_<span class="text-gamer-accent">ISEND</span></span>
                </div>
                <div class="hidden md:block">
                    <div class="ml-10 flex items-baseline space-x-8">
                        <a href="#inicio" class="hover:text-gamer-accent transition-colors px-3 py-2 rounded-md text-sm font-medium">Inicio</a>
                        <a href="#historia" class="hover:text-gamer-accent transition-colors px-3 py-2 rounded-md text-sm font-medium">¿Qué son?</a>
                        <a href="#generos" class="hover:text-gamer-accent transition-colors px-3 py-2 rounded-md text-sm font-medium">Géneros</a>
                        <a href="#plataformas" class="hover:text-gamer-accent transition-colors px-3 py-2 rounded-md text-sm font-medium">Plataformas</a>
                    </div>
                </div>
            </div>
        </div>
    </nav>

    <!-- Sección Hero (Inicio) -->
    <section id="inicio" class="relative pt-32 pb-20 lg:pt-48 lg:pb-32 overflow-hidden flex flex-col justify-center items-center text-center px-4">
        <!-- Fondos decorativos abstractos -->
        <div class="absolute top-0 left-1/4 w-96 h-96 bg-gamer-accent/20 rounded-full blur-3xl -z-10"></div>
        <div class="absolute bottom-0 right-1/4 w-96 h-96 bg-gamer-highlight/20 rounded-full blur-3xl -z-10"></div>
        
        <h1 class="text-5xl md:text-7xl font-extrabold tracking-tight mb-6">
            Explora el <span class="text-transparent bg-clip-text bg-gradient-to-r from-gamer-accent to-gamer-highlight text-glow">Multiverso</span>
        </h1>
        <p class="mt-4 max-w-2xl text-xl text-gray-400 mb-10">
            Más que un pasatiempo, los videojuegos son arte interactivo, narrativas épicas y comunidades globales. Sumérgete en el mundo de Darlyn Games_ISEND.
        </p>
        <a href="#generos" class="bg-gamer-accent hover:bg-purple-500 text-white font-bold py-3 px-8 rounded-full transition-all transform hover:scale-105 shadow-[0_0_15px_rgba(139,92,246,0.5)]">
            Descubrir Más
        </a>
    </section>

    <!-- Sección: ¿Qué son los videojuegos? -->
    <section id="historia" class="py-20 bg-gamer-card/30">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="lg:flex lg:items-center lg:justify-between gap-12">
                <div class="lg:w-1/2 mb-10 lg:mb-0">
                    <div class="rounded-2xl overflow-hidden shadow-2xl relative group">
                        <img src="https://images.unsplash.com/photo-1511512578047-dfb367046420?ixlib=rb-4.0.3&auto=format&fit=crop&w=1000&q=80" alt="Control de consola y luces de neón" class="w-full h-auto object-cover transform transition duration-500 group-hover:scale-110">
                        <div class="absolute inset-0 bg-gradient-to-t from-black/80 to-transparent"></div>
                    </div>
                </div>
                <div class="lg:w-1/2">
                    <h2 class="text-3xl font-bold mb-6 border-l-4 border-gamer-accent pl-4">¿Qué es un Videojuego?</h2>
                    <p class="text-gray-300 text-lg mb-4 leading-relaxed">
                        Un videojuego es una aplicación interactiva orientada al entretenimiento que, a través de ciertos mandos o controles, permite simular experiencias en la pantalla de un televisor, computadora u otro dispositivo electrónico.
                    </p>
                    <p class="text-gray-300 text-lg leading-relaxed">
                        Hoy en día, representan una de las industrias de entretenimiento más grandes del mundo, superando a la música y al cine juntos. Combina programación, diseño gráfico, música, literatura y psicología para crear mundos virtuales donde el jugador es el protagonista.
                    </p>
                </div>
            </div>
        </div>
    </section>

    <!-- Sección: Géneros Populares -->
    <section id="generos" class="py-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-16">
                <h2 class="text-3xl md:text-4xl font-bold mb-4">Géneros Populares</h2>
                <p class="text-gray-400 max-w-2xl mx-auto">Existen miles de juegos, pero la mayoría se agrupan en estas categorías principales que definen su estilo de juego.</p>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-8">
                <!-- Tarjeta RPG -->
                <div class="bg-gamer-card p-6 rounded-2xl border border-gray-800 hover:border-gamer-accent transition-all duration-300 hover:-translate-y-2 group cursor-pointer">
                    <div class="w-14 h-14 bg-purple-500/20 rounded-lg flex items-center justify-center mb-6 group-hover:bg-purple-500/40 transition-colors">
                        <i class="fa-solid fa-dragon text-2xl text-gamer-accent"></i>
                    </div>
                    <h3 class="text-xl font-bold mb-3">Rol (RPG)</h3>
                    <p class="text-gray-400 text-sm">Asume el papel de un personaje, mejora sus habilidades y vive historias profundas en mundos expansivos.</p>
                </div>

                <!-- Tarjeta Acción/Shooter -->
                <div class="bg-gamer-card p-6 rounded-2xl border border-gray-800 hover:border-blue-500 transition-all duration-300 hover:-translate-y-2 group cursor-pointer">
                    <div class="w-14 h-14 bg-blue-500/20 rounded-lg flex items-center justify-center mb-6 group-hover:bg-blue-500/40 transition-colors">
                        <i class="fa-solid fa-crosshairs text-2xl text-blue-500"></i>
                    </div>
                    <h3 class="text-xl font-bold mb-3">Acción / Shooters</h3>
                    <p class="text-gray-400 text-sm">Prueba tus reflejos, puntería y velocidad en emocionantes combates llenos de adrenalina y explosiones.</p>
                </div>

                <!-- Tarjeta Estrategia -->
                <div class="bg-gamer-card p-6 rounded-2xl border border-gray-800 hover:border-green-500 transition-all duration-300 hover:-translate-y-2 group cursor-pointer">
                    <div class="w-14 h-14 bg-green-500/20 rounded-lg flex items-center justify-center mb-6 group-hover:bg-green-500/40 transition-colors">
                        <i class="fa-solid fa-chess-knight text-2xl text-green-500"></i>
                    </div>
                    <h3 class="text-xl font-bold mb-3">Estrategia</h3>
                    <p class="text-gray-400 text-sm">Usa la lógica y la planificación para gestionar recursos, construir ejércitos y derrotar a tus oponentes.</p>
                </div>

                <!-- Tarjeta Deportes -->
                <div class="bg-gamer-card p-6 rounded-2xl border border-gray-800 hover:border-orange-500 transition-all duration-300 hover:-translate-y-2 group cursor-pointer">
                    <div class="w-14 h-14 bg-orange-500/20 rounded-lg flex items-center justify-center mb-6 group-hover:bg-orange-500/40 transition-colors">
                        <i class="fa-solid fa-futbol text-2xl text-orange-500"></i>
                    </div>
                    <h3 class="text-xl font-bold mb-3">Deportes & Carreras</h3>
                    <p class="text-gray-400 text-sm">Simulaciones realistas o versiones arcade de deportes tradicionales y competiciones automovilísticas.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Sección: Plataformas -->
    <section id="plataformas" class="py-20 bg-gradient-to-b from-gamer-dark to-black">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <h2 class="text-3xl md:text-4xl font-bold mb-12 text-center">¿Dónde jugar?</h2>
            
            <div class="grid grid-cols-1 md:grid-cols-3 gap-6 text-center">
                <!-- PC -->
                <div class="p-8 rounded-2xl bg-gray-900 border border-gray-800 relative overflow-hidden">
                    <div class="absolute top-0 left-0 w-full h-1 bg-gradient-to-r from-gray-400 to-white"></div>
                    <i class="fa-solid fa-computer text-5xl mb-4 text-gray-300"></i>
                    <h3 class="text-2xl font-bold mb-2">PC Master Race</h3>
                    <p class="text-gray-400">La plataforma más versátil. Ofrece los mejores gráficos, mods comunitarios y precisión con teclado y ratón.</p>
                </div>

                <!-- Consolas -->
                <div class="p-8 rounded-2xl bg-gray-900 border border-gray-800 relative overflow-hidden">
                    <div class="absolute top-0 left-0 w-full h-1 bg-gradient-to-r from-green-500 via-blue-500 to-red-500"></div>
                    <i class="fa-solid fa-gamepad text-5xl mb-4 text-gray-300"></i>
                    <h3 class="text-2xl font-bold mb-2">Consolas</h3>
                    <p class="text-gray-400">PlayStation, Xbox y Nintendo. Experiencias optimizadas para jugar desde el sofá de tu sala con exclusivas increíbles.</p>
                </div>

                <!-- Móviles -->
                <div class="p-8 rounded-2xl bg-gray-900 border border-gray-800 relative overflow-hidden">
                    <div class="absolute top-0 left-0 w-full h-1 bg-gradient-to-r from-yellow-400 to-orange-500"></div>
                    <i class="fa-solid fa-mobile-screen-button text-5xl mb-4 text-gray-300"></i>
                    <h3 class="text-2xl font-bold mb-2">Móviles</h3>
                    <p class="text-gray-400">El gaming en tu bolsillo. Juegos casuales y competitivos a los que puedes acceder en cualquier momento y lugar.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Pie de página (Footer) -->
    <footer class="bg-black py-8 border-t border-gray-800">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col md:flex-row justify-between items-center gap-4">
            <div class="flex items-center gap-2">
                <i class="fa-solid fa-gamepad text-gamer-accent"></i>
                <span class="font-bold">Darlyn Games_<span class="text-gamer-accent">ISEND</span></span>
            </div>
            <p class="text-gray-500 text-sm">
                &copy; 2026 Creado para amantes de los videojuegos por Darlyn Games_ISEND.
            </p>
            <div class="flex space-x-4">
                <a href="#" class="text-gray-500 hover:text-white transition-colors"><i class="fa-brands fa-discord"></i></a>
                <a href="#" class="text-gray-500 hover:text-white transition-colors"><i class="fa-brands fa-twitter"></i></a>
                <a href="#" class="text-gray-500 hover:text-white transition-colors"><i class="fa-brands fa-twitch"></i></a>
            </div>
        </div>
    </footer>

</body>
</html>

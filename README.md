# DeepSun
Deeps Sun Works...
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Deep Sea Exploration</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://unpkg.com/aos@2.3.1/dist/aos.css" rel="stylesheet">
    <script src="https://unpkg.com/aos@2.3.1/dist/aos.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/feather-icons/dist/feather.min.js"></script>
    <script src="https://unpkg.com/feather-icons"></script>
    <script src="https://cdn.jsdelivr.net/npm/vanta@latest/dist/vanta.net.min.js"></script>
    <style>
        body {
            overflow-x: hidden;
        }
        .depth-meter {
            position: fixed;
            right: 20px;
            top: 50%;
            transform: translateY(-50%);
            z-index: 100;
        }
        .section {
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            position: relative;
            padding: 0 10%;
        }
        .marine-life-card {
            transition: all 0.3s ease;
        }
        .marine-life-card:hover {
            transform: scale(1.05);
        }
    </style>
</head>
<body class="bg-blue-900 text-white">
    <div id="vanta-bg"></div>
    
    <div class="depth-meter bg-blue-800 bg-opacity-70 p-4 rounded-lg shadow-lg">
        <div class="text-center mb-2">
            <i data-feather="compass" class="inline-block"></i>
            <span class="font-bold ml-2">Depth</span>
        </div>
        <div class="h-64 w-8 bg-gradient-to-b from-blue-100 to-blue-900 rounded-full relative">
            <div id="depth-indicator" class="absolute w-full h-2 bg-yellow-300 rounded-full -left-3 transition-all duration-1000"></div>
        </div>
        <div id="depth-value" class="text-center mt-2 font-mono">0 m</div>
    </div>

    <header class="fixed w-full z-50 bg-blue-900 bg-opacity-90 backdrop-blur-sm py-4 px-6 shadow-md">
        <div class="container mx-auto flex justify-between items-center">
            <h1 class="text-2xl font-bold flex items-center">
                <i data-feather="compass" class="mr-2"></i>
                DeepSea Explorer
            </h1>
            <nav>
                <ul class="flex space-x-6">
                    <li><a href="#surface" class="hover:text-yellow-300 transition">Surface</a></li>
                    <li><a href="#twilight" class="hover:text-yellow-300 transition">Twilight Zone</a></li>
                    <li><a href="#midnight" class="hover:text-yellow-300 transition">Midnight Zone</a></li>
                    <li><a href="#abyss" class="hover:text-yellow-300 transition">The Abyss</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <main>
        <section id="surface" class="section bg-gradient-to-b from-blue-500 to-blue-700">
            <div data-aos="fade-up" class="max-w-4xl">
                <h2 class="text-5xl font-bold mb-6">Surface Zone</h2>
                <p class="text-xl mb-8">0 - 200 meters below sea level. Sunlight penetrates this layer, supporting most marine life.</p>
                <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                    <div class="marine-life-card bg-blue-600 bg-opacity-70 p-6 rounded-lg shadow-lg">
                        <i data-feather="sun" class="text-yellow-300 text-4xl mb-4"></i>
                        <h3 class="text-xl font-semibold mb-2">Sunlight</h3>
                        <p>Photosynthesis occurs here, supporting phytoplankton and coral reefs.</p>
                    </div>
                    <div class="marine-life-card bg-blue-600 bg-opacity-70 p-6 rounded-lg shadow-lg">
                        <i data-feather="wind" class="text-blue-200 text-4xl mb-4"></i>
                        <h3 class="text-xl font-semibold mb-2">Waves</h3>
                        <p>Surface waves mix nutrients and oxygen into the upper layers.</p>
                    </div>
                    <div class="marine-life-card bg-blue-600 bg-opacity-70 p-6 rounded-lg shadow-lg">
                        <i data-feather="fish" class="text-green-300 text-4xl mb-4"></i>
                        <h3 class="text-xl font-semibold mb-2">Marine Life</h3>
                        <p>Home to dolphins, sea turtles, and most fish species we're familiar with.</p>
                    </div>
                </div>
            </div>
        </section>

        <section id="twilight" class="section bg-gradient-to-b from-blue-700 to-blue-900">
            <div data-aos="fade-up" class="max-w-4xl">
                <h2 class="text-5xl font-bold mb-6">Twilight Zone</h2>
                <p class="text-xl mb-8">200 - 1,000 meters below sea level. Sunlight fades to darkness in this mysterious transition zone.</p>
                <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                    <div class="marine-life-card bg-blue-800 bg-opacity-70 p-6 rounded-lg shadow-lg">
                        <i data-feather="moon" class="text-purple-300 text-4xl mb-4"></i>
                        <h3 class="text-xl font-semibold mb-2">Bioluminescence</h3>
                        <p>Many creatures here produce their own light through chemical reactions.</p>
                    </div>
                    <div class="marine-life-card bg-blue-800 bg-opacity-70 p-6 rounded-lg shadow-lg">
                        <i data-feather="eye-off" class="text-gray-300 text-4xl mb-4"></i>
                        <h3 class="text-xl font-semibold mb-2">Adaptations</h3>
                        <p>Large eyes and light-producing organs help creatures survive in dim light.</p>
                    </div>
                    <div class="marine-life-card bg-blue-800 bg-opacity-70 p-6 rounded-lg shadow-lg">
                        <i data-feather="move" class="text-red-300 text-4xl mb-4"></i>
                        <h3 class="text-xl font-semibold mb-2">Vertical Migration</h3>
                        <p>Many species migrate upwards at night to feed near the surface.</p>
                    </div>
                </div>
            </div>
        </section>

        <section id="midnight" class="section bg-gradient-to-b from-blue-900 to-black">
            <div data-aos="fade-up" class="max-w-4xl">
                <h2 class="text-5xl font-bold mb-6">Midnight Zone</h2>
                <p class="text-xl mb-8">1,000 - 4,000 meters below sea level. Complete darkness and extreme pressure define this alien world.</p>
                <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                    <div class="marine-life-card bg-black bg-opacity-50 p-6 rounded-lg shadow-lg border border-blue-900">
                        <i data-feather="droplet" class="text-blue-300 text-4xl mb-4"></i>
                        <h3 class="text-xl font-semibold mb-2">Pressure</h3>
                        <p>Reaching over 400 times surface pressure, crushing most human-made objects.</p>
                    </div>
                    <div class="marine-life-card bg-black bg-opacity-50 p-6 rounded-lg shadow-lg border border-blue-900">
                        <i data-feather="zap" class="text-yellow-400 text-4xl mb-4"></i>
                        <h3 class="text-xl font-semibold mb-2">Extreme Adaptations</h3>
                        <p>Creatures here have slow metabolisms and gelatinous bodies to survive.</p>
                    </div>
                    <div class="marine-life-card bg-black bg-opacity-50 p-6 rounded-lg shadow-lg border border-blue-900">
                        <i data-feather="alert-octagon" class="text-red-400 text-4xl mb-4"></i>
                        <h3 class="text-xl font-semibold mb-2">Predators</h3>
                        <p>Giant squid and other apex predators lurk in these depths.</p>
                    </div>
                </div>
            </div>
        </section>

        <section id="abyss" class="section bg-black">
            <div data-aos="fade-up" class="max-w-4xl">
                <h2 class="text-5xl font-bold mb-6">The Abyss</h2>
                <p class="text-xl mb-8">4,000 - 6,000 meters below sea level. One of the most extreme environments on Earth.</p>
                <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                    <div class="marine-life-card bg-gray-900 bg-opacity-70 p-6 rounded-lg shadow-lg border border-blue-950">
                        <i data-feather="thermometer" class="text-blue-100 text-4xl mb-4"></i>
                        <h3 class="text-xl font-semibold mb-2">Temperature</h3>
                        <p>Near freezing temperatures around 2-4°C (35-39°F).</p>
                    </div>
                    <div class="marine-life-card bg-gray-900 bg-opacity-70 p-6 rounded-lg shadow-lg border border-blue-950">
                        <i data-feather="activity" class="text-green-400 text-4xl mb-4"></i>
                        <h3 class="text-xl font-semibold mb-2">Life Forms</h3>
                        <p>Bacteria, sea cucumbers, and other extremophiles thrive near hydrothermal vents.</p>
                    </div>
                    <div class="marine-life-card bg-gray-900 bg-opacity-70 p-6 rounded-lg shadow-lg border border-blue-950">
                        <i data-feather="map" class="text-yellow-100 text-4xl mb-4"></i>
                        <h3 class="text-xl font-semibold mb-2">Exploration</h3>
                        <p>Less than 5% of this zone has been explored by humans.</p>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <footer class="bg-black py-12">
        <div class="container mx-auto px-6">
            <div class="flex flex-col md:flex-row justify-between items-center">
                <div class="mb-6 md:mb-0">
                    <h2 class="text-2xl font-bold flex items-center">
                        <i data-feather="compass" class="mr-2"></i>
                        DeepSea Explorer
                    </h2>
                    <p class="mt-2 text-blue-300">Exploring the mysteries of the deep</p>
                </div>
                <div class="flex space-x-6">
                    <a href="#" class="text-blue-300 hover:text-white transition">
                        <i data-feather="github"></i>
                    </a>
                    <a href="#" class="text-blue-300 hover:text-white transition">
                        <i data-feather="twitter"></i>
                    </a>
                    <a href="#" class="text-blue-300 hover:text-white transition">
                        <i data-feather="instagram"></i>
                    </a>
                </div>
            </div>
            <div class="border-t border-blue-900 mt-8 pt-8 text-center text-blue-400">
                <p>© 2023 DeepSea Explorer. All rights reserved.</p>
            </div>
        </div>
    </footer>

    <script>
        // Initialize animations
        AOS.init({
            duration: 1000,
            once: true
        });
        feather.replace();
        
        // Vanta.js background
        VANTA.NET({
            el: "#vanta-bg",
            mouseControls: true,
            touchControls: true,
            gyroControls: false,
            minHeight: 200.00,
            minWidth: 200.00,
            scale: 1.00,
            scaleMobile: 1.00,
            color: 0x3b82f6,
            backgroundColor: 0x111827,
            points: 12.00,
            maxDistance: 22.00,
            spacing: 18.00
        });

        // Depth meter animation
        window.addEventListener('scroll', function() {
            const scrollPosition = window.scrollY;
            const windowHeight = window.innerHeight;
            const documentHeight = document.body.scrollHeight;
            
            // Calculate scroll percentage (0-1)
            const scrollPercentage = scrollPosition / (documentHeight - windowHeight);
            
            // Map to depth (0-6000m)
            const depth = Math.floor(scrollPercentage * 6000);
            
            // Update depth display
            document.getElementById('depth-value').textContent = depth + ' m';
            
            // Move depth indicator
            const indicator = document.getElementById('depth-indicator');
            const meterHeight = 256; // Height of the depth meter in pixels
            const indicatorPosition = meterHeight * scrollPercentage;
            indicator.style.bottom = indicatorPosition + 'px';
            
            // Change indicator color based on depth
            if (depth < 200) {
                indicator.style.backgroundColor = '#fbbf24'; // Yellow for surface
            } else if (depth < 1000) {
                indicator.style.backgroundColor = '#a78bfa'; // Purple for twilight
            } else if (depth < 4000) {
                indicator.style.backgroundColor = '#f87171'; // Red for midnight
            } else {
                indicator.style.backgroundColor = '#60a5fa'; // Blue for abyss
            }
        });
    </script>
</body>
</html>
</body>
</html>

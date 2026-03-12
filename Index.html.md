  
    Index.html  
<html lang="fr">  
<head>  
<meta charset="UTF-8">  
<title>Trinity - Supercars</title>  
  
<link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700&family=Rajdhani:wght@300;400;600&display=swap" rel="stylesheet">  
  
<script src="https://cdn.tailwindcss.com"></script>  
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/gsap.min.js"></script>  
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/ScrollTrigger.min.js"></script>  
  
<style>   
body {  
        font-family: 'Rajdhani', sans-serif;  
        background-color: var(--dark-bg);  
        color: white;  
        overflow-x: hidden;  
    }  
      
    .font-orbitron {  
        font-family: 'Orbitron', sans-serif;  
    }  
      
    .gradient-text {  
        background: linear-gradient(135deg, #fff 0%, #888 100%);  
        -webkit-background-clip: text;  
        -webkit-text-fill-color: transparent;  
        background-clip: text;  
    }  
      
    .car-card {  
        background: linear-gradient(145deg, rgba(255,255,255,0.05) 0%, rgba(255,255,255,0.01) 100%);  
        backdrop-filter: blur(10px);  
        border: 1px solid rgba(255,255,255,0.1);  
        transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);  
    }  
      
    .car-card:hover {  
        transform: translateY(-10px);  
        border-color: rgba(255,255,255,0.3);  
        box-shadow: 0 20px 40px rgba(0,0,0,0.5);  
    }  
      
    .stat-bar {  
        height: 4px;  
        background: rgba(255,255,255,0.1);  
        border-radius: 2px;  
        overflow: hidden;  
        position: relative;  
    }  
      
    .stat-fill {  
        height: 100%;  
        border-radius: 2px;  
        transition: width 1.5s cubic-bezier(0.4, 0, 0.2, 1);  
        position: relative;  
        overflow: hidden;  
    }  
      
    .stat-fill::after {  
        content: '';  
        position: absolute;  
        top: 0;  
        left: 0;  
        right: 0;  
        bottom: 0;  
        background: linear-gradient(90deg, transparent, rgba(255,255,255,0.4), transparent);  
        animation: shimmer 2s infinite;  
    }  
      
    @keyframes shimmer {  
        0% { transform: translateX(-100%); }  
        100% { transform: translateX(100%); }  
    }  
      
    .spec-grid {  
        display: grid;  
        grid-template-columns: repeat(2, 1fr);  
        gap: 1rem;  
    }  
      
    .spec-item {  
        background: rgba(0,0,0,0.3);  
        padding: 1rem;  
        border-radius: 8px;  
        border-left: 3px solid transparent;  
        transition: all 0.3s ease;  
    }  
      
    .porsche-theme .spec-item:hover { border-left-color: var(--porsche-red); }  
    .bmw-theme .spec-item:hover { border-left-color: var(--bmw-blue); }  
    .lambo-theme .spec-item:hover { border-left-color: var(--lambo-yellow); }  
      
    .hero-gradient {  
        background: radial-gradient(ellipse at center, rgba(20,20,20,1) 0%, rgba(0,0,0,1) 100%);  
    }  
      
    .noise {  
        position: fixed;  
        top: 0;  
        left: 0;  
        width: 100%;  
        height: 100%;  
        pointer-events: none;  
        opacity: 0.03;  
        z-index: 50;  
        background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='[http://www.w3.org/2000/svg'%3E%3Cfilter id='noiseFilter'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.65' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noiseFilter)](http://www.w3.org/2000/svg'%253E%253Cfilter%20id='noiseFilter'%253E%253CfeTurbulence%20type='fractalNoise'%20baseFrequency='0.65'%20numOctaves='3'%20stitchTiles='stitch'/%253E%253C/filter%253E%253Crect%20width='100%2525'%20height='100%2525'%20filter='url(%2523noiseFilter))'/%3E%3C/svg%3E");  
    }  
      
    .parallax-bg {  
        position: absolute;  
        width: 100%;  
        height: 120%;  
        top: -10%;  
        background: radial-gradient(circle at 50% 50%, rgba(227,30,36,0.1) 0%, transparent 50%),  
                    radial-gradient(circle at 20% 80%, rgba(0,102,177,0.1) 0%, transparent 40%),  
                    radial-gradient(circle at 80% 20%, rgba(242,201,76,0.1) 0%, transparent 40%);  
        z-index: 0;  
    }  
      
    .comparison-table {  
        background: rgba(255,255,255,0.02);  
        border: 1px solid rgba(255,255,255,0.1);  
    }  
      
    .table-row {  
        transition: all 0.3s ease;  
        border-bottom: 1px solid rgba(255,255,255,0.05);  
    }  
      
    .table-row:hover {  
        background: rgba(255,255,255,0.05);  
    }  
      
    .highlight-porsche { color: var(--porsche-red); }  
    .highlight-bmw { color: var(--bmw-blue); }  
    .highlight-lambo { color: var(--lambo-yellow); }  
      
    .btn-glow {  
        position: relative;  
        overflow: hidden;  
        transition: all 0.3s ease;  
    }  
      
    .btn-glow::before {  
        content: '';  
        position: absolute;  
        top: 0;  
        left: -100%;  
        width: 100%;  
        height: 100%;  
        background: linear-gradient(90deg, transparent, rgba(255,255,255,0.2), transparent);  
        transition: left 0.5s ease;  
    }  
      
    .btn-glow:hover::before {  
        left: 100%;  
    }  
      
    .engine-sound-wave {  
        display: flex;  
        align-items: center;  
        gap: 3px;  
        height: 30px;  
    }  
      
    .wave-bar {  
        width: 4px;  
        background: currentColor;  
        border-radius: 2px;  
        animation: wave 1.2s ease-in-out infinite;  
    }  
      
    .wave-bar:nth-child(1) { height: 20%; animation-delay: 0s; }  
    .wave-bar:nth-child(2) { height: 60%; animation-delay: 0.1s; }  
    .wave-bar:nth-child(3) { height: 40%; animation-delay: 0.2s; }  
    .wave-bar:nth-child(4) { height: 80%; animation-delay: 0.3s; }  
    .wave-bar:nth-child(5) { height: 30%; animation-delay: 0.4s; }  
      
    @keyframes wave {  
        0%, 100% { transform: scaleY(0.5); opacity: 0.5; }  
        50% { transform: scaleY(1); opacity: 1; }  
    }  
      
    .scroll-indicator {  
        animation: bounce 2s infinite;  
    }  
      
    @keyframes bounce {  
        0%, 20%, 50%, 80%, 100% { transform: translateY(0); }  
        40% { transform: translateY(-10px); }  
        60% { transform: translateY(-5px); }  
    }  
</style>  
  
<div class="noise"></div>  
  
<!-- Navigation -->  
<nav class="fixed top-0 w-full z-40 bg-black/80 backdrop-blur-md border-b border-white/10">  
    <div class="max-w-7xl mx-auto px-6 py-4 flex justify-between items-center">  
        <div class="font-orbitron text-2xl font-bold tracking-wider gradient-text">TRINITY</div>  
        <div class="hidden md:flex gap-8 text-sm font-medium tracking-wide">  
            <a href="#porsche" class="hover:text-red-500 transition-colors">PORSCHE</a>  
            <a href="#bmw" class="hover:text-blue-500 transition-colors">BMW</a>  
            <a href="#lambo" class="hover:text-yellow-500 transition-colors">LAMBORGHINI</a>  
            <a href="#compare" class="hover:text-white transition-colors">COMPARATIF</a>  
        </div>  
    </div>  
</nav>  
  
<!-- Hero Section -->  
<section class="relative min-h-screen flex items-center justify-center hero-gradient overflow-hidden">  
    <div class="parallax-bg"></div>  
      
    <div class="relative z-10 text-center px-6 max-w-6xl mx-auto">  
        <h1 class="font-orbitron text-5xl md:text-8xl font-black mb-6 tracking-tighter opacity-0 translate-y-10" id="hero-title">  
            TROIS LÉGENDES  
        </h1>  
        <p class="text-xl md:text-2xl text-gray-400 mb-12 font-light tracking-wide opacity-0 translate-y-10" id="hero-subtitle">  
            L'apogée de l'ingénierie automobile  
        </p>  
          
        <div class="grid grid-cols-1 md:grid-cols-3 gap-6 mt-16 opacity-0 translate-y-10" id="hero-cards">  
            <div class="text-center group cursor-pointer" onclick="document.getElementById('porsche').scrollIntoView({behavior: 'smooth'})">  
                <div class="w-20 h-20 mx-auto mb-4 rounded-full bg-gradient-to-br from-red-600 to-red-900 flex items-center justify-center transform group-hover:scale-110 transition-transform duration-300 shadow-lg shadow-red-900/50">  
                    <span class="font-orbitron font-bold text-2xl">P</span>  
                </div>  
                <h3 class="font-orbitron text-lg tracking-wider">911 GT3</h3>  
                <p class="text-xs text-gray-500 mt-1">991.2</p>  
            </div>  
              
            <div class="text-center group cursor-pointer" onclick="document.getElementById('bmw').scrollIntoView({behavior: 'smooth'})">  
                <div class="w-20 h-20 mx-auto mb-4 rounded-full bg-gradient-to-br from-blue-600 to-blue-900 flex items-center justify-center transform group-hover:scale-110 transition-transform duration-300 shadow-lg shadow-blue-900/50">  
                    <span class="font-orbitron font-bold text-2xl">M</span>  
                </div>  
                <h3 class="font-orbitron text-lg tracking-wider">M3</h3>  
                <p class="text-xs text-gray-500 mt-1">E92 V8</p>  
            </div>  
              
            <div class="text-center group cursor-pointer" onclick="document.getElementById('lambo').scrollIntoView({behavior: 'smooth'})">  
                <div class="w-20 h-20 mx-auto mb-4 rounded-full bg-gradient-to-br from-yellow-500 to-yellow-700 flex items-center justify-center transform group-hover:scale-110 transition-transform duration-300 shadow-lg shadow-yellow-700/50">  
                    <span class="font-orbitron font-bold text-2xl text-black">L</span>  
                </div>  
                <h3 class="font-orbitron text-lg tracking-wider">AVENTADOR</h3>  
                <p class="text-xs text-gray-500 mt-1">J JOTA</p>  
            </div>  
        </div>  
          
        <div class="mt-20 scroll-indicator opacity-0" id="scroll-ind">  
            <svg class="w-6 h-6 mx-auto text-gray-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">  
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 14l-7 7m0 0l-7-7m7 7V3"></path>  
            </svg>  
        </div>  
    </div>  
</section>  
  
<!-- Porsche 911 GT3 991.2 -->  
<section id="porsche" class="relative py-24 px-6 bg-gradient-to-b from-black to-gray-900 overflow-hidden">  
    <div class="absolute inset-0 opacity-20">  
        <div class="absolute top-0 right-0 w-96 h-96 bg-red-600 rounded-full filter blur-3xl"></div>  
    </div>  
      
    <div class="max-w-7xl mx-auto relative z-10">  
        <div class="grid md:grid-cols-2 gap-12 items-center">  
            <div class="porsche-theme">  
                <div class="flex items-center gap-4 mb-6">  
                    <div class="h-1 w-20 bg-red-600"></div>  
                    <span class="text-red-500 font-orbitron tracking-widest text-sm">STUTTGART</span>  
                </div>  
                <h2 class="font-orbitron text-5xl md:text-6xl font-bold mb-4">911 GT3</h2>  
                <p class="text-2xl text-gray-400 mb-8 font-light">991.2 • La précision incarnée</p>  
                  
                <div class="engine-sound-wave text-red-500 mb-8">  
                    <div class="wave-bar"></div>  
                    <div class="wave-bar"></div>  
                    <div class="wave-bar"></div>  
                    <div class="wave-bar"></div>  
                    <div class="wave-bar"></div>  
                    <span class="ml-3 text-xs tracking-widest text-gray-500">FLAT-6 4.0L</span>  
                </div>  
                  
                <div class="spec-grid mb-8">  
                    <div class="spec-item">  
                        <div class="text-gray-400 text-xs uppercase tracking-wider mb-1">Puissance</div>  
                        <div class="text-2xl font-bold text-white">500 <span class="text-sm font-normal text-gray-500">ch</span></div>  
                        <div class="text-xs text-gray-500 mt-1">@ 8,250 rpm</div>  
                    </div>  
                    <div class="spec-item">  
                        <div class="text-gray-400 text-xs uppercase tracking-wider mb-1">0-100 km/h</div>  
                        <div class="text-2xl font-bold text-white">3.4 <span class="text-sm font-normal text-gray-500">s</span></div>  
                        <div class="text-xs text-gray-500 mt-1">PDK / 3.9s Manuel</div>  
                    </div>  
                    <div class="spec-item">  
                        <div class="text-gray-400 text-xs uppercase tracking-wider mb-1">Vitesse max</div>  
                        <div class="text-2xl font-bold text-white">318 <span class="text-sm font-normal text-gray-500">km/h</span></div>  
                        <div class="text-xs text-gray-500 mt-1">320 km/h Manuel</div>  
                    </div>  
                    <div class="spec-item">  
                        <div class="text-gray-400 text-xs uppercase tracking-wider mb-1">Moteur</div>  
                        <div class="text-2xl font-bold text-white">4.0 <span class="text-sm font-normal text-gray-500">L</span></div>  
                        <div class="text-xs text-gray-500 mt-1">6 cyl. à plat atmosphérique</div>  
                    </div>  
                </div>  
                  
                <div class="space-y-4 mb-8">  
                    <div>  
                        <div class="flex justify-between text-xs mb-2">  
                            <span class="text-gray-400">Puissance spécifique</span>  
                            <span class="text-white">125 ch/L</span>  
                        </div>  
                        <div class="stat-bar">  
                            <div class="stat-fill bg-gradient-to-r from-red-600 to-red-400" style="width: 0%" data-width="83%"></div>  
                        </div>  
                    </div>  
                    <div>  
                        <div class="flex justify-between text-xs mb-2">  
                            <span class="text-gray-400">Régime max</span>  
                            <span class="text-white">9,000 rpm</span>  
                        </div>  
                        <div class="stat-bar">  
                            <div class="stat-fill bg-gradient-to-r from-red-600 to-red-400" style="width: 0%" data-width="95%"></div>  
                        </div>  
                    </div>  
                </div>  
                  
                <p class="text-gray-400 leading-relaxed mb-6">  
                    Le 911 GT3 991.2 marque le retour triomphal de la boîte manuelle à 6 rapports.   
                    Développé sur la même piste de test et manufacturé sur la même ligne de production   
                    que les voitures de course, il incarne la technologie motorsport de Porsche dans   
                    une voiture homologuée pour la route.  
                </p>  
                  
                <button class="btn-glow px-8 py-3 border border-red-600 text-red-500 hover:bg-red-600 hover:text-white transition-all duration-300 font-orbitron tracking-wider text-sm">  
                    VOIR LES PERFORMANCES  
                </button>  
            </div>  
              
            <div class="relative">  
                <div class="absolute inset-0 bg-gradient-to-t from-red-600/20 to-transparent rounded-2xl"></div>  
                <div class="car-card rounded-2xl p-8 h-full flex flex-col justify-center items-center text-center relative overflow-hidden group">  
                    <div class="absolute inset-0 bg-gradient-to-br from-red-600/10 to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-500"></div>  
                    <div class="text-8xl font-orbitron font-black text-red-600/20 mb-4">911</div>  
                    <div class="text-6xl font-orbitron font-bold mb-2">GT3</div>  
                    <div class="text-red-500 font-orbitron tracking-widest">CARRERA</div>  
                    <div class="mt-8 grid grid-cols-2 gap-4 text-sm">  
                        <div class="bg-black/30 p-3 rounded">  
                            <div class="text-gray-400 text-xs">Poids</div>  
                            <div class="font-bold">1,430 kg</div>  
                        </div>  
                        <div class="bg-black/30 p-3 rounded">  
                            <div class="text-gray-400 text-xs">Couple</div>  
                            <div class="font-bold">460 Nm</div>  
                        </div>  
                    </div>  
                </div>  
            </div>  
        </div>  
    </div>  
</section>  
  
<!-- BMW M3 E92 -->  
<section id="bmw" class="relative py-24 px-6 bg-gradient-to-b from-gray-900 to-black overflow-hidden">  
    <div class="absolute inset-0 opacity-20">  
        <div class="absolute bottom-0 left-0 w-96 h-96 bg-blue-600 rounded-full filter blur-3xl"></div>  
    </div>  
      
    <div class="max-w-7xl mx-auto relative z-10">  
        <div class="grid md:grid-cols-2 gap-12 items-center">  
            <div class="order-2 md:order-1 relative">  
                <div class="absolute inset-0 bg-gradient-to-t from-blue-600/20 to-transparent rounded-2xl"></div>  
                <div class="car-card rounded-2xl p-8 h-full flex flex-col justify-center items-center text-center relative overflow-hidden group">  
                    <div class="absolute inset-0 bg-gradient-to-br from-blue-600/10 to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-500"></div>  
                    <div class="text-8xl font-orbitron font-black text-blue-600/20 mb-4">M3</div>  
                    <div class="text-6xl font-orbitron font-bold mb-2">E92</div>  
                    <div class="text-blue-500 font-orbitron tracking-widest">V8 S65</div>  
                    <div class="mt-8 grid grid-cols-2 gap-4 text-sm">  
                        <div class="bg-black/30 p-3 rounded">  
                            <div class="text-gray-400 text-xs">Cylindrée</div>  
                            <div class="font-bold">3,999 cc</div>  
                        </div>  
                        <div class="bg-black/30 p-3 rounded">  
                            <div class="text-gray-400 text-xs">Architecture</div>  
                            <div class="font-bold">V8 32V</div>  
                        </div>  
                    </div>  
                </div>  
            </div>  
              
            <div class="order-1 md:order-2 bmw-theme">  
                <div class="flex items-center gap-4 mb-6">  
                    <div class="h-1 w-20 bg-blue-600"></div>  
                    <span class="text-blue-500 font-orbitron tracking-widest text-sm">MUNICH</span>  
                </div>  
                <h2 class="font-orbitron text-5xl md:text-6xl font-bold mb-4">M3 E92</h2>  
                <p class="text-2xl text-gray-400 mb-8 font-light">Le chant du V8 atmosphérique</p>  
                  
                <div class="engine-sound-wave text-blue-500 mb-8">  
                    <div class="wave-bar"></div>  
                    <div class="wave-bar"></div>  
                    <div class="wave-bar"></div>  
                    <div class="wave-bar"></div>  
                    <div class="wave-bar"></div>  
                    <span class="ml-3 text-xs tracking-widest text-gray-500">V8 4.0L S65</span>  
                </div>  
                  
                <div class="spec-grid mb-8">  
                    <div class="spec-item">  
                        <div class="text-gray-400 text-xs uppercase tracking-wider mb-1">Puissance</div>  
                        <div class="text-2xl font-bold text-white">420 <span class="text-sm font-normal text-gray-500">ch</span></div>  
                        <div class="text-xs text-gray-500 mt-1">@ 8,300 rpm</div>  
                    </div>  
                    <div class="spec-item">  
                        <div class="text-gray-400 text-xs uppercase tracking-wider mb-1">0-100 km/h</div>  
                        <div class="text-2xl font-bold text-white">4.8 <span class="text-sm font-normal text-gray-500">s</span></div>  
                        <div class="text-xs text-gray-500 mt-1">4.6s DCT</div>  
                    </div>  
                    <div class="spec-item">  
                        <div class="text-gray-400 text-xs uppercase tracking-wider mb-1">Vitesse max</div>  
                        <div class="text-2xl font-bold text-white">250 <span class="text-sm font-normal text-gray-500">km/h</span></div>  
                        <div class="text-xs text-gray-500 mt-1">Limitée électroniquement</div>  
                    </div>  
                    <div class="spec-item">  
                        <div class="text-gray-400 text-xs uppercase tracking-wider mb-1">Régime max</div>  
                        <div class="text-2xl font-bold text-white">8,400 <span class="text-sm font-normal text-gray-500">rpm</span></div>  
                        <div class="text-xs text-gray-500 mt-1">Ligne rouge</div>  
                    </div>  
                </div>  
                  
                <div class="space-y-4 mb-8">  
                    <div>  
                        <div class="flex justify-between text-xs mb-2">  
                            <span class="text-gray-400">Puissance spécifique</span>  
                            <span class="text-white">105 ch/L</span>  
                        </div>  
                        <div class="stat-bar">  
                            <div class="stat-fill bg-gradient-to-r from-blue-600 to-blue-400" style="width: 0%" data-width="70%"></div>  
                        </div>  
                    </div>  
                    <div>  
                        <div class="flex justify-between text-xs mb-2">  
                            <span class="text-gray-400">Réponse papillon</span>  
                            <span class="text-white">Instantanée</span>  
                        </div>  
                        <div class="stat-bar">  
                            <div class="stat-fill bg-gradient-to-r from-blue-600 to-blue-400" style="width: 0%" data-width="90%"></div>  
                        </div>  
                    </div>  
                </div>  
                  
                <p class="text-gray-400 leading-relaxed mb-6">  
                    Dernier M3 à moteur atmosphérique avant l'ère turbo. Le S65 est dérivé du V10 S85 de la M5 E60,   
                    avec deux cylindres en moins. Papillons d'admission individuels, Double-VANOS,   
                    et un son qui hurle jusqu'à 8,400 tr/min. Une pièce de collection absolue.  
                </p>  
                  
                <button class="btn-glow px-8 py-3 border border-blue-600 text-blue-500 hover:bg-blue-600 hover:text-white transition-all duration-300 font-orbitron tracking-wider text-sm">  
                    DÉCOUVRIR LE V8  
                </button>  
            </div>  
        </div>  
    </div>  
</section>  
  
<!-- Lamborghini Aventador J -->  
<section id="lambo" class="relative py-24 px-6 bg-gradient-to-b from-black to-gray-900 overflow-hidden">  
    <div class="absolute inset-0 opacity-20">  
        <div class="absolute top-1/2 left-1/2 transform -translate-x-1/2 -translate-y-1/2 w-[500px] h-[500px] bg-yellow-500 rounded-full filter blur-3xl"></div>  
    </div>  
      
    <div class="max-w-7xl mx-auto relative z-10">  
        <div class="grid md:grid-cols-2 gap-12 items-center">  
            <div class="lambo-theme">  
                <div class="flex items-center gap-4 mb-6">  
                    <div class="h-1 w-20 bg-yellow-500"></div>  
                    <span class="text-yellow-500 font-orbitron tracking-widest text-sm">SANT'AGATA</span>  
                </div>  
                <h2 class="font-orbitron text-5xl md:text-6xl font-bold mb-4 text-white">AVENTADOR J</h2>  
                <p class="text-2xl text-gray-400 mb-8 font-light">Jota • L'extrême absolu</p>  
                  
                <div class="engine-sound-wave text-yellow-500 mb-8">  
                    <div class="wave-bar"></div>  
                    <div class="wave-bar"></div>  
                    <div class="wave-bar"></div>  
                    <div class="wave-bar"></div>  
                    <div class="wave-bar"></div>  
                    <span class="ml-3 text-xs tracking-widest text-gray-500">V12 6.5L</span>  
                </div>  
                  
                <div class="spec-grid mb-8">  
                    <div class="spec-item">  
                        <div class="text-gray-400 text-xs uppercase tracking-wider mb-1">Puissance</div>  
                        <div class="text-2xl font-bold text-white">700 <span class="text-sm font-normal text-gray-500">ch</span></div>  
                        <div class="text-xs text-gray-500 mt-1">@ 8,250 rpm</div>  
                    </div>  
                    <div class="spec-item">  
                        <div class="text-gray-400 text-xs uppercase tracking-wider mb-1">Exemplaires</div>  
                        <div class="text-2xl font-bold text-yellow-500">1 <span class="text-sm font-normal text-gray-500">unité</span></div>  
                        <div class="text-xs text-gray-500 mt-1">One-off unique</div>  
                    </div>  
                    <div class="spec-item">  
                        <div class="text-gray-400 text-xs uppercase tracking-wider mb-1">Vitesse max</div>  
                        <div class="text-2xl font-bold text-white">300+ <span class="text-sm font-normal text-gray-500">km/h</span></div>  
                        <div class="text-xs text-gray-500 mt-1">Sans pare-brise</div>  
                    </div>  
                    <div class="spec-item">  
                        <div class="text-gray-400 text-xs uppercase tracking-wider mb-1">Prix</div>  
                        <div class="text-2xl font-bold text-white">2.8 <span class="text-sm font-normal text-gray-500">M$</span></div>  
                        <div class="text-xs text-gray-500 mt-1">Vendue immédiatement</div>  
                    </div>  
                </div>  
                  
                <div class="space-y-4 mb-8">  
                    <div>  
                        <div class="flex justify-between text-xs mb-2">  
                            <span class="text-gray-400">Exclusivité</span>  
                            <span class="text-white">Unique au monde</span>  
                        </div>  
                        <div class="stat-bar">  
                            <div class="stat-fill bg-gradient-to-r from-yellow-500 to-yellow-300" style="width: 0%" data-width="100%"></div>  
                        </div>  
                    </div>  
                    <div>  
                        <div class="flex justify-between text-xs mb-2">  
                            <span class="text-gray-400">Radicalité</span>  
                            <span class="text-white">Barchetta sans toit</span>  
                        </div>  
                        <div class="stat-bar">  
                            <div class="stat-fill bg-gradient-to-r from-yellow-500 to-yellow-300" style="width: 0%" data-width="98%"></div>  
                        </div>  
                    </div>  
                </div>  
                  
                <p class="text-gray-400 leading-relaxed mb-6">  
                    Présentée au Salon de Genève 2012, l'Aventador J est une barchetta sans pare-brise   
                    ni toit, hommage à la Miura Jota de 1970. Pas de climatisation, pas de radio,   
                    juste le V12 de 700 ch et l'air libre. Un seul exemplaire produit, vendu 2.8 millions   
                    de dollars avant même la fin du salon.  
                </p>  
                  
                <button class="btn-glow px-8 py-3 border border-yellow-500 text-yellow-500 hover:bg-yellow-500 hover:text-black transition-all duration-300 font-orbitron tracking-wider text-sm">  
                    L'EXCLUSIVITÉ ABSOLUE  
                </button>  
            </div>  
              
            <div class="relative">  
                <div class="absolute inset-0 bg-gradient-to-t from-yellow-500/20 to-transparent rounded-2xl"></div>  
                <div class="car-card rounded-2xl p-8 h-full flex flex-col justify-center items-center text-center relative overflow-hidden group">  
                    <div class="absolute inset-0 bg-gradient-to-br from-yellow-500/10 to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-500"></div>  
                    <div class="text-7xl font-orbitron font-black text-yellow-500/20 mb-4">JOTA</div>  
                    <div class="text-5xl font-orbitron font-bold mb-2">J</div>  
                    <div class="text-yellow-500 font-orbitron tracking-widest">AVENTADOR</div>  
                    <div class="mt-8 grid grid-cols-2 gap-4 text-sm">  
                        <div class="bg-black/30 p-3 rounded">  
                            <div class="text-gray-400 text-xs">Poids</div>  
                            <div class="font-bold">1,575 kg</div>  
                        </div>  
                        <div class="bg-black/30 p-3 rounded">  
                            <div class="text-gray-400 text-xs">Transmission</div>  
                            <div class="font-bold">ISR 7 rapports</div>  
                        </div>  
                    </div>  
                </div>  
            </div>  
        </div>  
    </div>  
</section>  
  
<!-- Comparison Table -->  
<section id="compare" class="py-24 px-6 bg-black relative overflow-hidden">  
    <div class="max-w-6xl mx-auto">  
        <div class="text-center mb-16">  
            <h2 class="font-orbitron text-4xl md:text-5xl font-bold mb-4">COMPARATIF TECHNIQUE</h2>  
            <p class="text-gray-400">Face à face des trois légendes</p>  
        </div>  
          
        <div class="comparison-table rounded-2xl overflow-hidden">  
            <div class="grid grid-cols-4 border-b border-white/10 bg-white/5 p-4 text-sm font-orbitron tracking-wider">  
                <div class="text-gray-400">CARACTÉRISTIQUE</div>  
                <div class="text-center text-red-500">PORSCHE 911 GT3</div>  
                <div class="text-center text-blue-500">BMW M3 E92</div>  
                <div class="text-center text-yellow-500">LAMBORGHINI J</div>  
            </div>  
              
            <div class="table-row grid grid-cols-4 p-4 items-center text-sm">  
                <div class="text-gray-400 font-medium">Moteur</div>  
                <div class="text-center">Flat-6 4.0L</div>  
                <div class="text-center">V8 4.0L S65</div>  
                <div class="text-center">V12 6.5L</div>  
            </div>  
              
            <div class="table-row grid grid-cols-4 p-4 items-center text-sm bg-white/5">  
                <div class="text-gray-400 font-medium">Puissance</div>  
                <div class="text-center font-bold highlight-porsche">500 ch</div>  
                <div class="text-center font-bold highlight-bmw">420 ch</div>  
                <div class="text-center font-bold highlight-lambo">700 ch</div>  
            </div>  
              
            <div class="table-row grid grid-cols-4 p-4 items-center text-sm">  
                <div class="text-gray-400 font-medium">Régime max</div>  
                <div class="text-center font-bold">9,000 rpm</div>  
                <div class="text-center font-bold">8,400 rpm</div>  
                <div class="text-center font-bold">8,250 rpm</div>  
            </div>  
              
            <div class="table-row grid grid-cols-4 p-4 items-center text-sm bg-white/5">  
                <div class="text-gray-400 font-medium">0-100 km/h</div>  
                <div class="text-center font-bold highlight-porsche">3.4s</div>  
                <div class="text-center font-bold highlight-bmw">4.8s</div>  
                <div class="text-center font-bold highlight-lambo">~3.0s</div>  
            </div>  
              
            <div class="table-row grid grid-cols-4 p-4 items-center text-sm">  
                <div class="text-gray-400 font-medium">Vitesse max</div>  
                <div class="text-center">318 km/h</div>  
                <div class="text-center">250 km/h</div>  
                <div class="text-center">300+ km/h</div>  
            </div>  
              
            <div class="table-row grid grid-cols-4 p-4 items-center text-sm bg-white/5">  
                <div class="text-gray-400 font-medium">Poids</div>  
                <div class="text-center font-bold">1,430 kg</div>  
                <div class="text-center font-bold">1,580 kg</div>  
                <div class="text-center font-bold">1,575 kg</div>  
            </div>  
              
            <div class="table-row grid grid-cols-4 p-4 items-center text-sm">  
                <div class="text-gray-400 font-medium">Architecture</div>  
                <div class="text-center">Propulsion</div>  
                <div class="text-center">Propulsion</div>  
                <div class="text-center">4RM</div>  
            </div>  
              
            <div class="table-row grid grid-cols-4 p-4 items-center text-sm bg-white/5">  
                <div class="text-gray-400 font-medium">Production</div>  
                <div class="text-center">Série limitée</div>  
                <div class="text-center">~40,000 unités</div>  
                <div class="text-center font-bold text-yellow-500">1 unité</div>  
            </div>  
              
            <div class="table-row grid grid-cols-4 p-4 items-center text-sm">  
                <div class="text-gray-400 font-medium">Philosophie</div>  
                <div class="text-center text-xs">Précision circuit</div>  
                <div class="text-center text-xs">GT quotidien</div>  
                <div class="text-center text-xs">Extrême absolu</div>  
            </div>  
        </div>  
          
        <div class="mt-12 grid md:grid-cols-3 gap-6 text-center">  
            <div class="p-6 rounded-xl bg-gradient-to-b from-red-900/20 to-transparent border border-red-500/20">  
                <div class="text-3xl font-orbitron font-bold text-red-500 mb-2">Meilleure tenue</div>  
                <p class="text-sm text-gray-400">Aérodynamique active et direction des roues arrière</p>  
            </div>  
            <div class="p-6 rounded-xl bg-gradient-to-b from-blue-900/20 to-transparent border border-blue-500/20">  
                <div class="text-3xl font-orbitron font-bold text-blue-500 mb-2">Son V8 légendaire</div>  
                <p class="text-sm text-gray-400">Le dernier grand huit atmosphérique de BMW M</p>  
            </div>  
            <div class="p-6 rounded-xl bg-gradient-to-b from-yellow-900/20 to-transparent border border-yellow-500/20">  
                <div class="text-3xl font-orbitron font-bold text-yellow-500 mb-2">Exclusivité</div>  
                <p class="text-sm text-gray-400">Un seul exemplaire au monde, pièce de collection ultime</p>  
            </div>  
        </div>  
    </div>  
</section>  
  
<!-- Footer -->  
<footer class="py-12 px-6 border-t border-white/10 bg-black text-center">  
    <div class="max-w-4xl mx-auto">  
        <div class="font-orbitron text-3xl font-bold mb-4 gradient-text">TRINITY</div>  
        <p class="text-gray-500 text-sm mb-8">Célébration de l'ingénierie automobile de pointe</p>  
          
        <div class="flex justify-center gap-8 text-xs text-gray-600 uppercase tracking-widest">  
            <span>Porsche 911 GT3 991.2</span>  
            <span>•</span>  
            <span>BMW M3 E92</span>  
            <span>•</span>  
            <span>Lamborghini Aventador J</span>  
        </div>  
          
        <div class="mt-8 text-xs text-gray-700">  
            Données techniques basées sur les spécifications constructeur officielles  
        </div>  
    </div>  
</footer>  
  
<script>  
    // GSAP Animations  
    gsap.registerPlugin(ScrollTrigger);  
      
    // Hero animations  
    gsap.to("#hero-title", {  
        opacity: 1,  
        y: 0,  
        duration: 1.2,  
        ease: "power3.out",  
        delay: 0.2  
    });  
      
    gsap.to("#hero-subtitle", {  
        opacity: 1,  
        y: 0,  
        duration: 1.2,  
        ease: "power3.out",  
        delay: 0.4  
    });  
      
    gsap.to("#hero-cards", {  
        opacity: 1,  
        y: 0,  
        duration: 1.2,  
        ease: "power3.out",  
        delay: 0.6  
    });  
      
    gsap.to("#scroll-ind", {  
        opacity: 1,  
        duration: 1,  
        delay: 1.5  
    });  
      
    // Stat bars animation  
    const statBars = document.querySelectorAll('.stat-fill');  
      
    statBars.forEach(bar => {  
        const width = bar.getAttribute('data-width');  
          
        ScrollTrigger.create({  
            trigger: bar,  
            start: "top 80%",  
            onEnter: () => {  
                gsap.to(bar, {  
                    width: width,  
                    duration: 1.5,  
                    ease: "power2.out"  
                });  
            }  
        });  
    });  
      
    // Parallax effect for backgrounds  
    gsap.to(".parallax-bg", {  
        yPercent: 50,  
        ease: "none",  
        scrollTrigger: {  
            trigger: "body",  
            start: "top top",  
            end: "bottom bottom",  
            scrub: true  
        }  
    });  
      
    // Section reveals  
    gsap.utils.toArray('section').forEach(section => {  
        gsap.from(section.querySelectorAll('.spec-item'), {  
            opacity: 0,  
            y: 30,  
            duration: 0.8,  
            stagger: 0.1,  
            ease: "power2.out",  
            scrollTrigger: {  
                trigger: section,  
                start: "top 70%"  
            }  
        });  
    });  
      
    // Smooth scroll for navigation  
    document.querySelectorAll('a[href^="#"]').forEach(anchor => {  
        anchor.addEventListener('click', function (e) {  
            e.preventDefault();  
            const target = document.querySelector(this.getAttribute('href'));  
            if (target) {  
                target.scrollIntoView({  
                    behavior: 'smooth',  
                    block: 'start'  
                });  
            }  
        });  
    });  
      
    // Interactive sound waves speed up on hover  
    document.querySelectorAll('.engine-sound-wave').forEach(wave => {  
        const bars = wave.querySelectorAll('.wave-bar');  
          
        wave.parentElement.addEventListener('mouseenter', () => {  
            bars.forEach(bar => {  
                bar.style.animationDuration = '0.6s';  
            });  
        });  
          
        wave.parentElement.addEventListener('mouseleave', () => {  
            bars.forEach(bar => {  
                bar.style.animationDuration = '1.2s';  
            });  
        });  
    });  
</script>  
  
Voici un site web immersif et technique présentant ces trois icônes automobiles. Le design utilise :  
Caractéristiques principales :  
•  Esthétique "Dark Mode" premium avec effets de glassmorphisme et gradients subtils  
•  Animations GSAP fluides pour les révélations au scroll et les barres de statistiques  
•  Code couleur distinctif : Rouge Porsche, Bleu BMW, Jaune Lamborghini  
•  Visualisation des données avec des barres de progression animées et des ondes sonores simulées  
•  Tableau comparatif interactif mettant en évidence les forces de chaque véhicule  
Données techniques intégrées :  
•  Porsche 911 GT3 991.2 : 500 ch, 0-100 en 3.4s, Flat-6 4.0L à 9,000 rpm, retour de la boîte manuelle  
•  BMW M3 E92 : V8 S65 4.0L de 420 ch, ligne rouge à 8,400 rpm, le dernier M3 atmosphérique  
•  Lamborghini Aventador J : V12 700 ch, unique au monde (1 exemplaire), barchetta sans pare-brise à 2.8M$  
Le site est entièrement responsive et propose des micro-interactions au survol pour une expérience utilisateur engageante.  
  
</body>  
</html>  

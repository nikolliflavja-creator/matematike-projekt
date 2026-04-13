< html>
<html lang="sq">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ecuria e Restorantit - Flavja Nikolli</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;600;700;800&display=swap');
        body { font-family: 'Plus Jakarta Sans', sans-serif; background-color: #fdfdfd; color: #0f172a; }
        .slide { display: none; min-height: 100vh; padding: 40px; }
        .slide.active { display: flex; flex-direction: column; justify-content: center; align-items: center; animation: slideUp 0.6s cubic-bezier(0.16, 1, 0.3, 1); }
        @keyframes slideUp { from { opacity: 0; transform: translateY(20px); } to { opacity: 1; transform: translateY(0); } }
        .card { background: white; border-radius: 32px; box-shadow: 0 25px 50px -12px rgba(0,0,0,0.08); width: 100%; max-width: 1100px; padding: 60px; border: 1px solid #f1f5f9; }
        .accent-box { background: linear-gradient(135deg, #eff6ff 0%, #dbeafe 100%); border-radius: 20px; border: 1px solid #bfdbfe; }
        .step-num { width: 32px; height: 32px; background: #2563eb; color: white; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-weight: bold; flex-shrink: 0; }
    </style>
</head>
<body>

    <!-- Sllajdi 1: Titulli Kryesor -->
    <div class="slide active" id="slide-0">
        <div class="card text-center border-b-8 border-blue-600">
            <span class="text-blue-600 font-bold tracking-[0.2em] uppercase text-sm mb-4 block">Projekt Matematike</span>
            <h1 class="text-6xl font-extrabold text-slate-900 mb-6 tracking-tight">Ecuria e Restorantit</h1>
            <div class="h-1 w-24 bg-blue-600 mx-auto mb-8"></div>
            <p class="text-2xl text-slate-500 mb-12 font-light">Analiza e kapacitetit dhe optimizimi i shërbimit <br> përmes modelimit matematik</p>
            <div class="inline-flex flex-col items-center">
                <p class="text-slate-400 text-xs uppercase font-bold mb-2">Prezantuar nga:</p>
                <h3 class="text-3xl font-bold text-slate-800">Flavja Nikolli</h3>
                <span class="bg-blue-100 text-blue-700 px-4 py-1 rounded-full text-sm font-bold mt-2">Klasa 12-A</span>
            </div>
        </div>
    </div>

    <!-- Sllajdi 2: Konteksti i Projektit -->
    <div class="slide" id="slide-1">
        <div class="card">
            <h2 class="text-3xl font-bold mb-8 flex items-center gap-3">
                <span class="text-blue-600">●</span> Konteksti i Projektit
            </h2>
            <div class="grid md:grid-cols-2 gap-12">
                <div class="accent-box p-8 italic text-slate-700 text-xl leading-relaxed">
                    "Albi, Niki, Xhuljeta dhe Rovena kanë filluar tashmë punën me restorantin. Ata dëshirojnë të përmirësojnë kushtet dhe shërbimin në restorant dhe, si rrjedhoje, të sigurojnë vazhdimësinë e punës."
                </div>
                <div class="flex flex-col justify-center space-y-4">
                    <h4 class="font-bold text-xl text-slate-900 underline decoration-blue-500 underline-offset-4">Qëllimi i Studimit:</h4>
                    <p class="text-slate-600 leading-relaxed">
                        Për të garantuar mbarëvajtjen dhe rritjen e biznesit, stafi ka nevojë për një pasqyrë të qartë të burimeve. Ky studim shërben si një mjet vendimmarrës për të përcaktuar numrin ideal të tavolinave që i përgjigjet kërkesës së klientëve pa krijuar mbingarkesë ose kosto të panevojshme.
                    </p>
                </div>
            </div>
        </div>
    </div>

    <!-- Sllajdi 3: Kërkesat e Projektit -->
    <div class="slide" id="slide-2">
        <div class="card bg-slate-900 text-white">
            <h2 class="text-3xl font-bold mb-10 text-center text-blue-400 underline decoration-blue-400 underline-offset-8">Kërkesat e Analizës</h2>
            <div class="space-y-6 max-w-2xl mx-auto">
                <div class="flex gap-5 items-start bg-slate-800 p-6 rounded-2xl border border-slate-700">
                    <div class="step-num bg-blue-500">a</div>
                    <p class="text-lg">Të shkruhet funksioni që lidh numrin e klientëve me numrin e tavolinave kur ato kanë kapacitet të njëjtë dhe të përcaktohet lloji i funksionit.</p>
                </div>
                <div class="flex gap-5 items-start bg-slate-800 p-6 rounded-2xl border border-slate-700">
                    <div class="step-num bg-blue-500">b</div>
                    <p class="text-lg">Të shkruhet funksioni në rastin kur përdoren dy lloje tavolinash (për 4 persona dhe për 6 persona).</p>
                </div>
                <div class="flex gap-5 items-start bg-slate-800 p-6 rounded-2xl border border-slate-700">
                    <div class="step-num bg-blue-500">c</div>
                    <p class="text-lg">Të jepet numri i mundshëm i tavolinave për secilin lloj, në mënyrë që restoranti të mos ketë më shumë se 50 klientë.</p>
                </div>
            </div>
        </div>
    </div>

    <!-- Sllajdi 4: Zhvillimi i Kërkesës A -->
    <div class="slide" id="slide-3">
        <div class="card">
            <h2 class="text-3xl font-bold mb-8 text-blue-900">Zgjidhja e Kërkesës A</h2>
            <div class="grid md:grid-cols-2 gap-10">
                <div class="space-y-6">
                    <div class="p-8 bg-slate-50 border-2 border-dashed border-blue-200 rounded-3xl text-center">
                        <p class="text-slate-400 text-xs font-black uppercase tracking-widest mb-2">Modeli Matematik</p>
                        <span class="text-4xl font-mono font-bold text-blue-600">C(n) = k · n</span>
                    </div>
                    <div class="p-6 bg-slate-900 text-white rounded-2xl">
                        <h4 class="font-bold text-blue-400 mb-2 italic underline">Shënime për Prezantimin:</h4>
                        <p class="text-sm leading-relaxed opacity-90">
                            Ky është një <strong>funksion linear</strong> i cili tregon një lidhje përpjesëtimore të drejtë. Shpjegimi është i thjeshtë: çdo njësi e shtuar në <em>n</em> (tavolina) prodhon një rritje prej <em>k</em> njësi në <em>C</em> (klientë). Grafiku kalon nga origjina sepse pa tavolina nuk mund të kemi klientë të ulur.
                        </p>
                    </div>
                </div>
                <div class="h-64"><canvas id="chartA"></canvas></div>
            </div>
        </div>
    </div>

    <!-- Sllajdi 5: Zhvillimi i Kërkesës B -->
    <div class="slide" id="slide-4">
        <div class="card">
            <h2 class="text-3xl font-bold mb-8 text-blue-900 text-center">Zgjidhja e Kërkesës B</h2>
            <div class="grid md:grid-cols-2 gap-8">
                <div class="flex flex-col justify-center space-y-6">
                    <div class="p-8 bg-blue-600 text-white rounded-3xl shadow-xl text-center relative">
                        <div class="absolute -top-4 -left-4 w-12 h-12 bg-white rounded-full flex items-center justify-center text-2xl shadow-lg text-blue-600 font-bold italic underline">f</div>
                        <span class="text-4xl font-bold">C = 4x + 6y</span>
                    </div>
                    <p class="text-slate-600 leading-relaxed bg-blue-50 p-6 rounded-2xl border border-blue-100">
                        Në këtë rast, variablat <strong>x</strong> dhe <strong>y</strong> përfaqësojnë sasinë e tavolinave 4-she dhe 6-she respektivisht. Ky model na lejon të shpërndajmë klientët në mënyrë më efiçente sipas madhësisë së grupeve që vizitojnë restorantin.
                    </p>
                </div>
                <div class="flex items-center justify-center">
                    <div class="p-6 border-l-4 border-blue-600 bg-white">
                        <h4 class="font-bold text-slate-800 mb-4">Analiza e Variablave:</h4>
                        <ul class="space-y-4">
                            <li class="flex items-center gap-3"><span class="w-2 h-2 bg-blue-500 rounded-full"></span> <strong>4x:</strong> Kapaciteti nga tavolinat e vogla</li>
                            <li class="flex items-center gap-3"><span class="w-2 h-2 bg-blue-500 rounded-full"></span> <strong>6y:</strong> Kapaciteti nga tavolinat e mëdha</li>
                            <li class="flex items-center gap-3"><span class="w-2 h-2 bg-blue-500 rounded-full"></span> <strong>C:</strong> Shuma totale e klientëve</li>
                        </ul>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Sllajdi 6: Zhvillimi i Kërkesës C -->
    <div class="slide" id="slide-5">
        <div class="card">
            <h2 class="text-3xl font-bold mb-6 text-blue-900">Zgjidhja e Kërkesës C</h2>
            <div class="grid lg:grid-cols-2 gap-10">
                <div class="space-y-6">
                    <p class="text-slate-600">Për të respektuar kufirin <strong>C ≤ 50</strong>, zgjidhim inekuacionin 4x + 6y ≤ 50 për vlera të plota:</p>
                    <div class="rounded-2xl border-2 border-slate-100 overflow-hidden shadow-sm">
                        <table class="w-full text-sm">
                            <thead class="bg-slate-900 text-white">
                                <tr><th class="p-4">Skenari</th><th class="p-4">x</th><th class="p-4">y</th><th class="p-4">Total</th></tr>
                            </thead>
                            <tbody class="divide-y text-center">
                                <tr><td class="p-4 font-bold text-left">Vetëm 4-she</td><td class="p-4 italic underline font-bold">12</td><td class="p-4 italic underline font-bold">0</td><td class="p-4 text-blue-600 font-black">48</td></tr>
                                <tr><td class="p-4 font-bold text-left">Vetëm 6-she</td><td class="p-4 italic underline font-bold">0</td><td class="p-4 italic underline font-bold">8</td><td class="p-4 text-blue-600 font-black">48</td></tr>
                                <tr class="bg-blue-50"><td class="p-4 font-bold text-left">Mikse Opt.</td><td class="p-4 italic underline font-bold">5</td><td class="p-4 italic underline font-bold">5</td><td class="p-4 text-blue-600 font-black">50</td></tr>
                                <tr><td class="p-4 font-bold text-left">Mikse 2</td><td class="p-4 italic underline font-bold">8</td><td class="p-4 italic underline font-bold">3</td><td class="p-4 text-blue-600 font-black">50</td></tr>
                            </tbody>
                        </table>
                    </div>
                </div>
                <div class="p-6 bg-slate-900 text-white rounded-3xl flex flex-col justify-center">
                    <h4 class="font-bold text-blue-400 mb-4 italic underline">Logjika e Prezantimit:</h4>
                    <p class="text-sm leading-relaxed mb-4 italic">
                        Gjatë prezantimit, mund të theksoni se në opsionin "Vetëm 4-she", ne mund të vendosim vetëm 12 tavolina sepse 4 x 13 = 52, çka do ta kalonte limitin. 
                    </p>
                    <p class="text-sm leading-relaxed italic">
                        Kombinimi më i balancuar është 5 tavolina 4-she dhe 5 tavolina 6-she, pasi kjo u jep mundësi personelit të akomodojë si grupe të vogla ashtu edhe familje pa humbur asnjë vend (shfrytëzim 100% i 50 vendeve).
                    </p>
                </div>
            </div>
        </div>
    </div>

    <!-- Sllajdi 7: Përfundime -->
    <div class="slide" id="slide-6">
        <div class="card text-center">
            <h2 class="text-4xl font-extrabold mb-8 text-slate-900 italic underline">Konkluzionet e Studimit</h2>
            <div class="grid md:grid-cols-2 gap-8 text-left mb-10">
                <div class="p-8 bg-blue-50 rounded-3xl border border-blue-100">
                    <h4 class="font-bold text-blue-800 mb-2">Efikasiteti:</h4>
                    <p class="text-slate-600 text-sm">Përdorimi i modeleve matematike eliminon hamendësimet në menaxhim. Duke njohur inekuacionet e kapacitetit, ne sigurojmë që restoranti të mos bllokohet nga fluksi i tepërt.</p>
                </div>
                <div class="p-8 bg-slate-50 rounded-3xl border border-slate-200">
                    <h4 class="font-bold text-slate-800 mb-2">Vazhdimësia:</h4>
                    <p class="text-slate-600 text-sm">Ky planifikim garanton shërbim cilësor dhe vazhdimësi të punës, ashtu siç Albi dhe grupi synonin në fillim të projektit.</p>
                </div>
            </div>
            <p class="text-3xl font-black text-blue-600 italic">Faleminderit!</p>
        </div>
    </div>

    <!-- Navigimi -->
    <div class="fixed bottom-10 left-1/2 -translate-x-1/2 flex items-center gap-6 z-50">
        <button onclick="nav(-1)" class="w-14 h-14 bg-white border shadow-xl rounded-full flex items-center justify-center hover:bg-slate-50 transition-all font-bold">←</button>
        <div class="bg-white/80 backdrop-blur-md px-6 py-3 rounded-full shadow-xl border border-white font-bold text-blue-600">
            <span id="slideNum">1</span> / 7
        </div>
        <button onclick="nav(1)" class="w-14 h-14 bg-blue-600 text-white shadow-xl rounded-full flex items-center justify-center hover:bg-blue-700 transition-all font-bold">→</button>
    </div>

    <script>
        let current = 0;
        const slides = document.querySelectorAll('.slide');
        const numDisplay = document.getElementById('slideNum');

        function nav(d) {
            slides[current].classList.remove('active');
            current = (current + d + slides.length) % slides.length;
            slides[current].classList.add('active');
            numDisplay.innerText = current + 1;
            if(current === 3) initChart();
        }

        function initChart() {
            const ctx = document.getElementById('chartA').getContext('2d');
            if(window.myChart) window.myChart.destroy();
            window.myChart = new Chart(ctx, {
                type: 'line',
                data: {
                    labels: [0, 2, 4, 6, 8, 10, 12],
                    datasets: [{
                        label: 'Klientët (k=4)',
                        data: [0, 8, 16, 24, 32, 40, 48],
                        borderColor: '#2563eb',
                        backgroundColor: 'rgba(37, 99, 235, 0.1)',
                        fill: true,
                        tension: 0.3,
                        pointRadius: 5
                    }]
                },
                options: { maintainAspectRatio: false }
            });
        }

        window.onload = initChart;
    </script>
</body>
</html>

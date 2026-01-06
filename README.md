<!DOCTYPE html>
<html lang="km">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>គណនារកបរិមាណដែក និងបេតុង - Nem Linda</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://unpkg.com/lucide@latest"></script>
    <link href="https://fonts.googleapis.com/css2?family=Kantumruy+Pro:wght@300;400;700&display=swap" rel="stylesheet">
    <style>
        body { font-family: 'Kantumruy Pro', sans-serif; }
        input[type=number]::-webkit-inner-spin-button, 
        input[type=number]::-webkit-outer-spin-button { -webkit-appearance: none; margin: 0; }
    </style>
</head>
<body class="bg-slate-100 p-2 sm:p-6 min-h-screen flex flex-col items-center">

    <div id="app" class="w-full max-w-md bg-white shadow-2xl rounded-[3rem] overflow-hidden border border-white">
        <!-- Header -->
        <div class="bg-slate-900 p-8 text-white relative">
            <div class="absolute top-4 right-6 flex items-center gap-1 opacity-50">
                <i data-lucide="shield-check" class="w-3.5 h-3.5 text-blue-400"></i>
                <span class="text-[9px] font-bold uppercase tracking-tighter">Verified License</span>
            </div>
            <p class="text-blue-400 text-[10px] uppercase tracking-[0.3em] font-black mb-1">Nem Linda</p>
            <h1 class="text-xl font-bold leading-tight tracking-tight">គណនារកបរិមាណដែក និងបេតុង</h1>
        </div>

        <!-- Grade Selection -->
        <div class="px-8 py-5 bg-slate-50 border-b border-slate-100">
            <p class="text-[10px] font-bold text-slate-400 mb-3 text-center uppercase tracking-widest">កម្លាំងបេតុង (MPa)</p>
            <div class="grid grid-cols-5 gap-1.5" id="gradeContainer"></div>
        </div>

        <!-- Tabs -->
        <div class="flex bg-white px-2 border-b border-slate-50" id="tabContainer"></div>

        <!-- Inputs -->
        <div class="p-6 bg-white min-h-[400px]" id="inputContainer"></div>

        <!-- Results Section -->
        <div class="bg-slate-900 px-6 pt-10 pb-12 rounded-t-[4rem] text-white">
            <div class="grid grid-cols-2 gap-6 mb-8 border-b border-white/10 pb-6">
                <div>
                    <p class="text-[10px] font-black text-blue-400 uppercase tracking-widest mb-1">មាឌបេតុងសរុប</p>
                    <div class="text-4xl font-black"><span id="resVolume">0.00</span> <span class="text-sm font-medium opacity-40">m³</span></div>
                </div>
                <div class="text-right">
                    <p class="text-[10px] font-black text-yellow-400 uppercase tracking-widest mb-1">ទម្ងន់ដែកសរុប</p>
                    <div class="text-3xl font-black"><span id="resSteel">0.00</span> <span class="text-sm font-medium opacity-40">kg</span></div>
                </div>
            </div>

            <!-- Detailed Breakdown Section -->
            <div class="mb-8 space-y-3">
                <p class="text-[10px] font-black text-slate-400 uppercase tracking-[0.2em] mb-2">ព័ត៌មានដែកលម្អិត (ប្រវែងកាត់ និង ចំនួនដើម)</p>
                <div id="rebarDetailsList" class="space-y-3"></div>
            </div>

            <!-- Material Summary -->
            <div class="grid grid-cols-3 gap-3 mb-6">
                <div class="bg-white/5 p-4 rounded-2xl border border-white/5">
                    <p class="text-[9px] font-bold text-slate-400 uppercase mb-1">ស៊ីម៉ងត៍ (បាវ)</p>
                    <div class="text-xl font-black text-white"><span id="resCement">0.0</span></div>
                </div>
                <div class="bg-white/5 p-4 rounded-2xl border border-white/5">
                    <p class="text-[9px] font-bold text-slate-400 uppercase mb-1">ខ្សាច់ (m³)</p>
                    <div class="text-xl font-black text-white"><span id="resSandM3">0.00</span></div>
                </div>
                <div class="bg-white/5 p-4 rounded-2xl border border-white/5">
                    <p class="text-[9px] font-bold text-slate-400 uppercase mb-1">ថ្ម (m³)</p>
                    <div class="text-xl font-black text-white"><span id="resStoneM3">0.00</span></div>
                </div>
            </div>

            <!-- Buckets -->
            <div class="grid grid-cols-3 gap-2">
                <div class="bg-orange-500/10 p-3 rounded-2xl border border-orange-500/20 text-center">
                    <span class="text-[9px] text-orange-400 font-bold uppercase block mb-1">ខ្សាច់ (ធុង)</span>
                    <span class="text-base font-black text-white" id="resSandBucket">0</span>
                </div>
                <div class="bg-slate-500/10 p-3 rounded-2xl border border-slate-500/20 text-center">
                    <span class="text-[9px] text-slate-400 font-bold uppercase block mb-1">ថ្ម (ធុង)</span>
                    <span class="text-base font-black text-white" id="resStoneBucket">0</span>
                </div>
                <div class="bg-blue-600/20 p-3 rounded-2xl border border-blue-400/30 text-center">
                    <span class="text-[9px] text-blue-400 font-bold uppercase block mb-1">ទឹក (ធុង)</span>
                    <span class="text-base font-black text-white" id="resWaterBucket">0</span>
                </div>
            </div>

            <div class="pt-8 flex flex-col items-center gap-2">
                <div class="flex items-center gap-2 text-[10px] font-black text-blue-400 uppercase tracking-[0.3em]">
                    <i data-lucide="copyright" class="w-3 h-3"></i> Nem Linda 2026
                </div>
            </div>
        </div>
    </div>

    <script>
        let state = {
            activeTab: 'slab',
            concreteGrade: '25',
            data: {
                footing: { w: 1.2, l: 1.2, d: 0.4, qty: 1, rebarSize: 12, spacing: 150, cover: 50, lapFactor: 40, hookFactor: 12, layers: 1, splitLayers: false, topRebarSize: 10, topSpacing: 150 },
                slab: { w: 4, l: 5, d: 0.12, qty: 1, rebarSize: 10, spacing: 150, cover: 20, lapFactor: 40, hookFactor: 10, slabStyle: 'clipped', topRebarSize: 10, topSpacing: 150 },
                column: { w: 0.25, l: 0.25, h: 3.5, qty: 1, mainRebar: 4, mainSize: 12, stirrupSize: 6, stirrupSpacing: 200, splitStirrups: true, stirrupSupportSpacing: 100, supportZone: 0.8, cover: 30, lapFactor: 50, hookFactor: 12 },
                beam: { w: 0.2, h: 0.4, l: 4, qty: 1, mainTop: 2, mainBottom: 2, mainSize: 14, splitMainSize: false, bottomMainSize: 14, stirrupSize: 6, stirrupSpacing: 200, splitStirrups: true, stirrupSupportSpacing: 100, supportZone: 1.0, cover: 25, lapFactor: 50, hookFactor: 12 }
            }
        };

        const mixRatios = { '15': { cement: 280, sand: 0.48, stone: 0.85, water: 185 }, '20': { cement: 320, sand: 0.45, stone: 0.85, water: 190 }, '25': { cement: 380, sand: 0.43, stone: 0.83, water: 195 }, '30': { cement: 420, sand: 0.41, stone: 0.81, water: 200 }, '35': { cement: 450, sand: 0.39, stone: 0.79, water: 205 } };

        function updateUI() { renderGrades(); renderTabs(); renderInputs(); calculate(); lucide.createIcons(); }
        function renderGrades() { const container = document.getElementById('gradeContainer'); container.innerHTML = ['15', '20', '25', '30', '35'].map(g => `<button onclick="setGrade('${g}')" class="py-2.5 rounded-xl text-[10px] font-black transition-all ${state.concreteGrade === g ? 'bg-blue-600 text-white shadow-lg' : 'bg-white text-slate-400 border border-slate-200'}">${g}</button>`).join(''); }
        function renderTabs() { const tabs = [{ id: 'footing', icon: 'box', label: 'ជើងតាង' }, { id: 'slab', icon: 'square', label: 'ប្លង់សេ' }, { id: 'column', icon: 'columns', label: 'សសរ' }, { id: 'beam', icon: 'layers', label: 'ធ្នឹម' }]; const container = document.getElementById('tabContainer'); container.innerHTML = tabs.map(t => `<button onclick="setTab('${t.id}')" class="flex-1 py-5 flex flex-col items-center gap-1.5 transition-all relative ${state.activeTab === t.id ? 'text-blue-600' : 'text-slate-300'}"><i data-lucide="${t.icon}" class="w-5.5 h-5.5"></i><span class="text-[10px] font-black uppercase tracking-widest">${t.label}</span>${state.activeTab === t.id ? '<div class="absolute bottom-0 w-8 h-1 bg-blue-600 rounded-full"></div>' : ''}</button>`).join(''); }

        function renderInputs() {
            const container = document.getElementById('inputContainer');
            const d = state.data[state.activeTab];
            let html = '<div class="grid grid-cols-2 gap-x-4">';
            const field = (key, label, unit) => `<div class="mb-4"><label class="text-[11px] font-bold text-slate-500 block mb-1 ml-1">${label}</label><div class="relative group"><input type="number" value="${d[key]}" oninput="updateData('${key}', this.value)" class="w-full bg-slate-50 border border-slate-200 rounded-2xl p-3 text-sm focus:ring-2 focus:ring-blue-500 transition-all outline-none font-semibold shadow-sm"><span class="absolute right-4 top-3 text-[10px] text-slate-400 font-bold uppercase">${unit}</span></div></div>`;
            const toggle = (key, label) => `<div class="col-span-2 flex items-center justify-between mb-4 bg-blue-50 p-4 rounded-2xl border border-blue-100"><span class="text-[11px] font-bold text-blue-700 uppercase">${label}</span><label class="relative inline-flex items-center cursor-pointer"><input type="checkbox" class="sr-only peer" ${d[key] ? 'checked' : ''} onchange="updateToggle('${key}', this.checked)"><div class="w-11 h-6 bg-slate-200 peer-focus:outline-none rounded-full peer peer-checked:after:translate-x-full peer-checked:after:border-white after:content-[''] after:absolute after:top-[2px] after:left-[2px] after:bg-white after:border-gray-300 after:border after:rounded-full after:h-5 after:w-5 after:transition-all peer-checked:bg-blue-600"></div></label></div>`;
            const selector = (key, label, options) => `<div class="col-span-2 mb-4"><label class="text-[11px] font-bold text-slate-500 block mb-1 ml-1">${label}</label><div class="flex gap-2">${options.map(opt => `<button onclick="updateData('${key}', '${opt.val}')" class="flex-1 py-3 rounded-2xl text-[10px] font-black transition-all ${d[key] === opt.val ? 'bg-blue-600 text-white shadow-md' : 'bg-slate-50 text-slate-400 border border-slate-200'}">${opt.label}</button>`).join('')}</div></div>`;

            if (state.activeTab === 'slab') {
                html += field('w', 'ទទឹង (W)', 'm') + field('l', 'បណ្តោយ (L)', 'm') + field('d', 'កម្រាស់ (D)', 'm') + field('qty', 'ចំនួន', 'កន្លែង');
                html += selector('slabStyle', 'ប្រភេទដែកលើ', [{val: 'full', label: 'ដែកពេញ'}, {val: 'clipped', label: 'ដែកកាត់ (1/4)'}]);
                html += `<div class="col-span-2 text-[10px] font-black text-slate-400 mb-2 uppercase tracking-widest">-- ការកំណត់ដែក --</div>`;
                html += field('rebarSize', 'ទំហំមេក្រោម', 'mm') + field('spacing', 'ចន្លោះមេក្រោម', 'mm');
                html += field('topRebarSize', 'ទំហំដែកលើ', 'mm') + field('topSpacing', 'ចន្លោះដែកលើ', 'mm');
            } else if (state.activeTab === 'footing') {
                html += field('w', 'ទទឹង (W)', 'm') + field('l', 'បណ្តោយ (L)', 'm') + field('d', 'កម្រាស់ (D)', 'm') + field('qty', 'ចំនួន', 'កន្លែង') + toggle('splitLayers', 'ស្រទាប់លើ-ក្រោមខុសគ្នា?');
                if (d.splitLayers) { 
                    html += `<div class="col-span-2 text-[10px] font-black text-slate-400 mb-2 uppercase">-- ស្រទាប់ក្រោម --</div>` + field('rebarSize', 'ទំហំដែក', 'mm') + field('spacing', 'ចន្លោះដែក', 'mm') + `<div class="col-span-2 text-[10px] font-black text-slate-400 mb-2 mt-2 uppercase">-- ស្រទាប់លើ --</div>` + field('topRebarSize', 'ទំហំដែក', 'mm') + field('topSpacing', 'ចន្លោះដែក', 'mm'); 
                } else { 
                    html += field('layers', 'ចំនួនស្រទាប់', 'ស្រទាប់') + field('rebarSize', 'ទំហំដែក', 'mm') + field('spacing', 'ចន្លោះដែក', 'mm'); 
                }
            } else if (state.activeTab === 'column' || state.activeTab === 'beam') {
                const lenKey = state.activeTab === 'column' ? 'h' : 'l';
                const lenLabel = state.activeTab === 'column' ? 'កម្ពស់ (H)' : 'ប្រវែង (L)';
                html += field('w', 'ទទឹង (W)', 'm') + field('l', state.activeTab === 'column' ? 'បណ្តោយ (L)' : 'កម្ពស់ (H)', 'm') + field(lenKey, lenLabel, 'm') + field('qty', 'ចំនួន', 'ដើម/ភ្នែង');
                if (state.activeTab === 'column') { html += field('mainRebar', 'ដែកមេ', 'សសៃ') + field('mainSize', 'ទំហំមេ', 'mm'); } 
                else { html += field('mainTop', 'ដែកលើ', 'សសៃ') + field('mainBottom', 'ដែកក្រោម', 'សសៃ') + toggle('splitMainSize', 'ទំហំលើ-ក្រោមខុសគ្នា?'); if (d.splitMainSize) { html += field('mainSize', 'ទំហំលើ', 'mm') + field('bottomMainSize', 'ទំហំក្រោម', 'mm'); } else { html += field('mainSize', 'ទំហំមេ', 'mm') + '<div></div>'; } }
                html += toggle('splitStirrups', 'ដែកកងស៊យ (គល់-កណ្ដាល)?') + field('stirrupSize', 'ទំហំកង', 'mm');
                if (d.splitStirrups) { 
                    html += field('stirrupSupportSpacing', 'ចន្លោះកងគល់', 'mm') + field('stirrupSpacing', 'ចន្លោះកណ្ដាល', 'mm') + field('supportZone', 'ប្រវែងគល់ (ម្ខាងៗ)', 'm'); 
                } 
                else { html += field('stirrupSpacing', 'ចន្លោះដែកកង', 'mm') + '<div></div>'; }
            }
            html += field('cover', 'ការពារ', 'mm') + field('lapFactor', 'ប្រវែងត', 'D') + field('hookFactor', 'ប្រវែងពត់', 'D');
            html += '</div>';
            container.innerHTML = html;
        }

        function setTab(t) { state.activeTab = t; updateUI(); }
        function setGrade(g) { state.concreteGrade = g; updateUI(); }
        function updateData(key, val) { 
            state.data[state.activeTab][key] = (key === 'slabStyle') ? val : parseFloat(val) || 0; 
            if (key === 'slabStyle') updateUI(); else calculate(); 
        }
        function updateToggle(key, val) { state.data[state.activeTab][key] = val; updateUI(); }

        function calculate() {
            const d = state.data[state.activeTab];
            let vol = 0, totalKg = 0;
            const wpm = (s) => (s * s) / 162;
            const coverM = (d.cover || 0) / 1000;
            const getLapLenM = (size) => ((d.lapFactor || 0) * size) / 1000;
            const getHookLenM = (size) => ((d.hookFactor || 0) * size) / 1000;
            const detailsList = document.getElementById('rebarDetailsList');
            let detailsHtml = '';

            const addDetail = (label, color, perBarM, totalM, size) => {
                const kg = totalM * wpm(size);
                totalKg += kg;
                detailsHtml += `<div class="bg-white/5 p-4 rounded-2xl border border-white/5"><div class="flex justify-between items-start mb-2"><div><p class="text-[9px] font-bold text-${color}-400 uppercase mb-1">${label} (Ø${size})</p><p class="text-sm font-black text-white">${perBarM.toFixed(3)} m/សសៃ</p></div><div class="text-right"><p class="text-[10px] font-black text-white">${(totalM / 12).toFixed(1)} <span class="text-[8px] opacity-40 uppercase">ដើម (12m)</span></p><p class="text-[9px] text-slate-500 font-bold uppercase">${kg.toFixed(2)} kg</p></div></div><div class="w-full bg-white/5 h-1 rounded-full overflow-hidden"><div class="bg-${color}-500 h-full" style="width: ${Math.min(100, (totalM/12)*5)}%"></div></div></div>`;
            };

            if (state.activeTab === 'slab') {
                vol = d.w * d.l * d.d * d.qty;
                const numW = Math.floor(((d.w - 2*coverM) * 1000) / d.spacing) + 1;
                const numL = Math.floor(((d.l - 2*coverM) * 1000) / d.spacing) + 1;
                const cutL_Bot = (d.l - 2*coverM) + (2*getHookLenM(d.rebarSize)) + getLapLenM(d.rebarSize);
                const cutW_Bot = (d.w - 2*coverM) + (2*getHookLenM(d.rebarSize)) + getLapLenM(d.rebarSize);
                addDetail('មេក្រោម (L)', 'blue', cutL_Bot, numW * cutL_Bot * d.qty, d.rebarSize);
                addDetail('មេក្រោម (W)', 'blue', cutW_Bot, numL * cutW_Bot * d.qty, d.rebarSize);

                const numTW = Math.floor(((d.w - 2*coverM) * 1000) / d.topSpacing) + 1;
                const numTL = Math.floor(((d.l - 2*coverM) * 1000) / d.topSpacing) + 1;
                if (d.slabStyle === 'full') {
                    const cutL_Top = (d.l - 2*coverM) + (2*getHookLenM(d.topRebarSize)) + getLapLenM(d.topRebarSize);
                    const cutW_Top = (d.w - 2*coverM) + (2*getHookLenM(d.topRebarSize)) + getLapLenM(d.topRebarSize);
                    addDetail('មេលើ (L)', 'purple', cutL_Top, numTW * cutL_Top * d.qty, d.topRebarSize);
                    addDetail('មេលើ (W)', 'purple', cutW_Top, numTL * cutW_Top * d.qty, d.topRebarSize);
                } else {
                    const cutL_Clip = (d.l / 4) + getHookLenM(d.topRebarSize);
                    const cutW_Clip = (d.w / 4) + getHookLenM(d.topRebarSize);
                    addDetail('ដែកកាត់លើ (L)', 'orange', cutL_Clip, numTW * cutL_Clip * d.qty * 2, d.topRebarSize);
                    addDetail('ដែកកាត់លើ (W)', 'orange', cutW_Clip, numTL * cutW_Clip * d.qty * 2, d.topRebarSize);
                }
            } else if (state.activeTab === 'footing') {
                vol = d.w * d.l * d.d * d.qty;
                const processLayer = (size, spacing, label, color, layerCount) => {
                    const cutL = (d.l - 2*coverM) + (2*getHookLenM(size)) + getLapLenM(size);
                    const cutW = (d.w - 2*coverM) + (2*getHookLenM(size)) + getLapLenM(size);
                    const numW = Math.floor(((d.w - 2*coverM) * 1000) / spacing) + 1;
                    const numL = Math.floor(((d.l - 2*coverM) * 1000) / spacing) + 1;
                    addDetail(label, color, (cutL+cutW)/2, (numW*cutL + numL*cutW) * d.qty * layerCount, size);
                };
                if (d.splitLayers) { 
                    processLayer(d.rebarSize, d.spacing, 'ស្រទាប់ក្រោម', 'blue', 1); 
                    processLayer(d.topRebarSize, d.topSpacing, 'ស្រទាប់លើ', 'purple', 1); 
                } else { 
                    processLayer(d.rebarSize, d.spacing, `ដែកសរុប (${d.layers} ស្រទាប់)`, 'blue', d.layers); 
                }
            } else {
                const isCol = state.activeTab === 'column';
                const mainLen = isCol ? d.h : d.l;
                vol = d.w * (isCol ? d.l : d.h) * mainLen * d.qty;
                if (isCol) {
                    const cutMain = d.h + getLapLenM(d.mainSize) + (2*getHookLenM(d.mainSize));
                    addDetail('ដែកមេសសរ', 'blue', cutMain, cutMain * d.mainRebar * d.qty, d.mainSize);
                } else {
                    const cutTop = d.l + getLapLenM(d.mainSize) + (2*getHookLenM(d.mainSize));
                    const botSize = d.splitMainSize ? d.bottomMainSize : d.mainSize;
                    const cutBot = d.l + getLapLenM(botSize) + (2*getHookLenM(botSize));
                    addDetail('ដែកមេលើ', 'blue', cutTop, cutTop * d.mainTop * d.qty, d.mainSize);
                    addDetail('ដែកមេក្រោម', 'purple', cutBot, cutBot * d.mainBottom * d.qty, botSize);
                }
                const cutStir = ((d.w - 2*coverM) + ((isCol ? d.l : d.h) - 2*coverM)) * 2 + (2*getHookLenM(d.stirrupSize));
                let stirQty = 0;
                if (d.splitStirrups) {
                    const midLen = Math.max(0, mainLen - (2 * d.supportZone));
                    const qtySupp = (Math.floor((d.supportZone * 1000) / d.stirrupSupportSpacing) + 1) * 2;
                    const qtyMid = Math.floor((midLen * 1000) / d.stirrupSpacing);
                    stirQty = (qtySupp + qtyMid) * d.qty;
                } else {
                    stirQty = (Math.floor((mainLen * 1000) / d.stirrupSpacing) + 1) * d.qty;
                }
                addDetail('ដែកកង', 'yellow', cutStir, cutStir * stirQty, d.stirrupSize);
            }

            detailsList.innerHTML = detailsHtml;
            const mix = mixRatios[state.concreteGrade];
            document.getElementById('resVolume').innerText = vol.toFixed(2);
            document.getElementById('resSteel').innerText = totalKg.toFixed(2);
            document.getElementById('resCement').innerText = (vol * mix.cement / 50).toFixed(1);
            document.getElementById('resSandM3').innerText = (vol * mix.sand).toFixed(2);
            document.getElementById('resStoneM3').innerText = (vol * mix.stone).toFixed(2);
            document.getElementById('resSandBucket').innerText = Math.round(vol * mix.sand * 50);
            document.getElementById('resStoneBucket').innerText = Math.round(vol * mix.stone * 50);
            document.getElementById('resWaterBucket').innerText = Math.round((vol * mix.water) / 20);
        }
        window.onload = updateUI;
    </script>
</body>
</html>

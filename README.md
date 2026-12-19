<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Carb Drink Calc</title>
  <!-- โหลด Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- โหลดฟอนต์ Inter และ Noto Sans Thai เพื่อความคมชัดและอ่านง่าย -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Noto+Sans+Thai:wght@400;500;600;700&display=swap" rel="stylesheet">
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            appbg: '#0f172a',
            appcard: '#1e293b',
            appsky: '#38bdf8',
            appmint: '#22c55e',
          },
          fontFamily: {
            sans: ['Inter', 'Noto Sans Thai', 'sans-serif'],
          },
        }
      }
    }
  </script>
  <style>
    body {
      background-color: #0f172a;
      color: #f8fafc;
      font-family: 'Inter', 'Noto Sans Thai', sans-serif;
      -webkit-tap-highlight-color: transparent;
    }
    input[type="number"]::-webkit-inner-spin-button,
    input[type="number"]::-webkit-outer-spin-button {
      -webkit-appearance: none;
      margin: 0;
    }
  </style>
</head>
<body class="min-h-screen w-full px-4 py-6 pb-16 antialiased">
  <!-- คอนเทนเนอร์หลัก max-width 480px สำหรับมือถือ -->
  <main class="mx-auto w-full max-w-[480px] space-y-5">

    <!-- ส่วนหัวแอป -->
    <header class="flex items-center justify-between">
      <div>
        <h1 class="text-2xl font-extrabold tracking-tight text-white">Carb Drink Calc</h1>
        <p class="mt-0.5 text-sm text-slate-400">คำนวณความเข้มข้นเครื่องดื่มคาร์บสำหรับสายวิ่ง</p>
      </div>
      <div class="flex h-11 w-11 items-center justify-center rounded-2xl border border-slate-700 bg-appcard text-xl shadow-lg">
        ⚡
      </div>
    </header>

    <!-- กล่องแจ้งเตือนแบบ Custom (ไม่ใช้ alert/confirm) -->
    <div id="toastBox" class="hidden rounded-xl border px-4 py-3 text-sm font-medium shadow-xl transition-all duration-200"></div>

    <!-- สลับแท็บ 2 โหมดการคำนวณ -->
    <nav class="grid grid-cols-2 gap-1.5 rounded-2xl border border-slate-700/80 bg-appcard p-1.5 shadow-lg" aria-label="เลือกโหมดการคำนวณ">
      <button
        id="tabPercent"
        type="button"
        class="rounded-xl bg-appsky px-3 py-2.5 text-sm font-bold text-slate-950 shadow transition active:scale-[0.98]"
      >
        หาความเข้มข้น (%)
      </button>
      <button
        id="tabGrams"
        type="button"
        class="rounded-xl px-3 py-2.5 text-sm font-semibold text-slate-300 transition hover:bg-slate-800 active:scale-[0.98]"
      >
        หาปริมาณคาร์บ (g)
      </button>
    </nav>

    <!-- การ์ดคำนวณหลัก -->
    <section class="rounded-2xl border border-slate-700/80 bg-appcard p-5 shadow-xl space-y-4">
      
      <!-- ปริมาณน้ำ + Quick Presets -->
      <div>
        <div class="mb-2 flex items-center justify-between">
          <label for="waterInput" class="text-xs font-semibold text-slate-300">ปริมาณน้ำ (ml)</label>
          <span class="text-[11px] text-slate-400">เลือกขนาดขวดด่วน:</span>
        </div>
        <div class="mb-2.5 grid grid-cols-4 gap-2">
          <button type="button" data-water="250" class="preset-btn rounded-xl border border-slate-700 bg-appbg py-2 text-xs font-semibold text-slate-200 transition hover:border-appsky hover:text-appsky active:scale-95">250 ml</button>
          <button type="button" data-water="500" class="preset-btn rounded-xl border border-appsky bg-appsky/15 py-2 text-xs font-bold text-appsky transition active:scale-95">500 ml</button>
          <button type="button" data-water="750" class="preset-btn rounded-xl border border-slate-700 bg-appbg py-2 text-xs font-semibold text-slate-200 transition hover:border-appsky hover:text-appsky active:scale-95">750 ml</button>
          <button type="button" data-water="1000" class="preset-btn rounded-xl border border-slate-700 bg-appbg py-2 text-xs font-semibold text-slate-200 transition hover:border-appsky hover:text-appsky active:scale-95">1,000 ml</button>
        </div>
        <input
          id="waterInput"
          type="number"
          inputmode="decimal"
          min="1"
          step="any"
          value="500"
          class="w-full rounded-xl border border-slate-700 bg-appbg px-4 py-3 text-lg font-semibold text-white outline-none transition focus:border-appsky focus:ring-2 focus:ring-appsky/20"
        />
      </div>

      <!-- ช่องกรอกสำหรับโหมด 1: หาความเข้มข้น (%) -->
      <div id="carbGroup">
        <label for="carbInput" class="mb-1.5 block text-xs font-semibold text-slate-300">ปริมาณคาร์บ / ผงชง (g)</label>
        <input
          id="carbInput"
          type="number"
          inputmode="decimal"
          min="0"
          step="any"
          value="30"
          class="w-full rounded-xl border border-slate-700 bg-appbg px-4 py-3 text-lg font-semibold text-white outline-none transition focus:border-appmint focus:ring-2 focus:ring-appmint/20"
        />
      </div>

      <!-- ช่องกรอกสำหรับโหมด 2: หาปริมาณคาร์บที่ต้องใส่ -->
      <div id="targetPctGroup" class="hidden">
        <label for="targetPctInput" class="mb-1.5 block text-xs font-semibold text-slate-300">ความเข้มข้นที่ต้องการ (%)</label>
        <input
          id="targetPctInput"
          type="number"
          inputmode="decimal"
          min="0"
          max="30"
          step="any"
          value="6"
          class="w-full rounded-xl border border-slate-700 bg-appbg px-4 py-3 text-lg font-semibold text-white outline-none transition focus:border-appmint focus:ring-2 focus:ring-appmint/20"
        />
      </div>

      <!-- ผลลัพธ์หลัก -->
      <div class="rounded-2xl border border-slate-700/80 bg-appbg p-4 space-y-3">
        <div class="flex items-end justify-between gap-2">
          <div>
            <span id="mainResultLabel" class="block text-xs font-medium text-slate-400">ความเข้มข้นที่ได้ (% w/v)</span>
            <strong id="mainResultValue" class="mt-0.5 block text-3xl font-extrabold tracking-tight text-appmint">6.0%</strong>
          </div>
          <span id="zoneBadge" class="rounded-full border border-appmint/40 bg-appmint/15 px-3 py-1 text-xs font-bold text-appmint">
            Isotonic
          </span>
        </div>

        <!-- Visual Bar แสดงระดับความเข้มข้นตามโซน -->
        <div class="space-y-1.5">
          <div class="relative h-3 w-full overflow-hidden rounded-full bg-slate-800">
            <!-- แถบพื้นหลังบอกสัดส่วน 0-12%+ -->
            <div class="absolute inset-0 flex opacity-25">
              <div class="h-full w-1/3 bg-sky-400"></div>
              <div class="h-full w-1/3 bg-emerald-400"></div>
              <div class="h-full w-1/3 bg-amber-400"></div>
            </div>
            <!-- ตัวชี้ระดับความเข้มข้นปัจจุบัน -->
            <div id="zoneBarFill" class="relative h-full rounded-full bg-appmint transition-all duration-300" style="width: 50%;"></div>
          </div>
          <div class="flex justify-between text-[10px] font-medium text-slate-400">
            <span>0%</span>
            <span class="text-sky-400">&lt;4% Hypo</span>
            <span class="text-emerald-400">4–8% Iso</span>
            <span class="text-amber-400">&gt;8% Hyper</span>
            <span>12%+</span>
          </div>
        </div>

        <p id="zoneAdvice" class="text-xs leading-relaxed text-slate-300">
          สมดุลทั้งน้ำและพลังงาน ดูดซึมดี เหมาะกับการซ้อมทั่วไปและแข่งขัน
        </p>

        <!-- สถิติรอง: พลังงาน, ปริมาณคาร์บ/ความเข้มข้น, ปริมาตรรวมโดยประมาณ -->
        <div class="grid grid-cols-3 gap-2 pt-1">
          <div class="rounded-xl border border-slate-800 bg-slate-900/70 p-2.5 text-center">
            <span class="block text-[10px] text-slate-400">พลังงานโดยประมาณ</span>
            <strong id="kcalValue" class="mt-0.5 block text-sm font-bold text-white">120 kcal</strong>
          </div>
          <div class="rounded-xl border border-slate-800 bg-slate-900/70 p-2.5 text-center">
            <span id="subMetricLabel" class="block text-[10px] text-slate-400">คาร์บทั้งหมด</span>
            <strong id="subMetricValue" class="mt-0.5 block text-sm font-bold text-white">30.0 g</strong>
          </div>
          <div class="rounded-xl border border-slate-800 bg-slate-900/70 p-2.5 text-center">
            <span class="block text-[10px] text-slate-400">ปริมาตรรวม*</span>
            <strong id="totalVolValue" class="mt-0.5 block text-sm font-bold text-white">~519 ml</strong>
          </div>
        </div>
      </div>

      <!-- ส่วนตั้งชื่อและบันทึกสูตรโปรด -->
      <div class="flex gap-2 pt-1">
        <input
          id="recipeNameInput"
          type="text"
          placeholder='ตั้งชื่อสูตร เช่น "ซ้อมเช้า 10K"'
          class="min-w-0 flex-1 rounded-xl border border-slate-700 bg-appbg px-3.5 py-2.5 text-sm text-white placeholder-slate-500 outline-none transition focus:border-appsky"
        />
        <button
          id="saveRecipeBtn"
          type="button"
          class="shrink-0 rounded-xl bg-appmint px-4 py-2.5 text-sm font-bold text-emerald-950 shadow-lg shadow-emerald-500/20 transition hover:brightness-110 active:scale-95"
        >
          บันทึกสูตร
        </button>
      </div>
    </section>

    <!-- การ์ดรายการสูตรโปรดที่บันทึกไว้ -->
    <section class="rounded-2xl border border-slate-700/80 bg-appcard p-5 shadow-xl">
      <div class="mb-3 flex items-center justify-between">
        <h2 class="text-sm font-bold text-slate-200">สูตรโปรดที่บันทึกไว้</h2>
        <span id="recipeCount" class="rounded-full bg-slate-800 px-2.5 py-0.5 text-xs text-slate-400">0 สูตร</span>
      </div>
      <div id="recipeList" class="divide-y divide-slate-700/70"></div>
    </section>

    <!-- หมายเหตุมาตรฐานการคำนวณ -->
    <footer class="rounded-2xl border border-slate-800 bg-slate-900/60 p-4 text-xs leading-relaxed text-slate-400">
      <p class="font-semibold text-slate-300">หมายเหตุการคำนวณ</p>
      <p class="mt-1">
        สูตร % คิดจาก <span class="font-mono text-appsky">(กรัมคาร์บ / มิลลิลิตรน้ำ) × 100</span> ซึ่งเป็นการคำนวณมาตรฐานสำหรับผงคาร์บดริ้งทั่วไป (พลังงานคิดจากคาร์บ 1 g ≈ 4 kcal และ *ปริมาตรรวมประเมินเพิ่ม ~0.62 ml ต่อผงคาร์บ 1 g)
      </p>
    </footer>

  </main>

  <script>
    // คีย์สำหรับบันทึกสูตรโปรดลง localStorage
    const STORAGE_KEY = 'carb_drink_calc_recipes_v1';

    // ดึง DOM elements
    const tabPercent = document.getElementById('tabPercent');
    const tabGrams = document.getElementById('tabGrams');
    const waterInput = document.getElementById('waterInput');
    const carbGroup = document.getElementById('carbGroup');
    const carbInput = document.getElementById('carbInput');
    const targetPctGroup = document.getElementById('targetPctGroup');
    const targetPctInput = document.getElementById('targetPctInput');
    const presetButtons = document.querySelectorAll('.preset-btn');

    const mainResultLabel = document.getElementById('mainResultLabel');
    const mainResultValue = document.getElementById('mainResultValue');
    const zoneBadge = document.getElementById('zoneBadge');
    const zoneBarFill = document.getElementById('zoneBarFill');
    const zoneAdvice = document.getElementById('zoneAdvice');
    const kcalValue = document.getElementById('kcalValue');
    const subMetricLabel = document.getElementById('subMetricLabel');
    const subMetricValue = document.getElementById('subMetricValue');
    const totalVolValue = document.getElementById('totalVolValue');

    const recipeNameInput = document.getElementById('recipeNameInput');
    const saveRecipeBtn = document.getElementById('saveRecipeBtn');
    const recipeList = document.getElementById('recipeList');
    const recipeCount = document.getElementById('recipeCount');
    const toastBox = document.getElementById('toastBox');

    // สถานะโหมดปัจจุบัน: 'percent' หรือ 'grams'
    let currentMode = 'percent';
    let toastTimer = null;

    /**
     * แสดงข้อความแจ้งเตือนชั่วคราวแทนการใช้ alert()
     */
    function showToast(message, type = 'success') {
      clearTimeout(toastTimer);
      toastBox.textContent = message;
      toastBox.className = 'rounded-xl border px-4 py-3 text-sm font-medium shadow-xl transition-all duration-200 ' +
        (type === 'error'
          ? 'border-red-500/50 bg-red-950/90 text-red-200'
          : 'border-emerald-500/50 bg-emerald-950/90 text-emerald-200');
      toastTimer = setTimeout(() => {
        toastBox.classList.add('hidden');
      }, 2800);
    }

    /**
     * คืนค่ารายละเอียดโซนความเข้มข้นตาม % w/v
     */
    function getZoneInfo(pct) {
      if (pct < 4) {
        return {
          name: 'Hypotonic',
          advice: 'เน้นดูดซึมน้ำไว เหมาะกับอากาศร้อนหรือการวิ่งที่เสียเหงื่อมาก',
          textClass: 'text-sky-400',
          barClass: 'bg-sky-400',
          badgeClass: 'border-sky-400/40 bg-sky-400/15 text-sky-300',
        };
      }
      if (pct <= 8) {
        return {
          name: 'Isotonic',
          advice: 'สมดุลทั้งน้ำและพลังงาน ดูดซึมได้ดี เหมาะกับการซ้อมทั่วไปและแข่งขัน',
          textClass: 'text-appmint',
          barClass: 'bg-appmint',
          badgeClass: 'border-appmint/40 bg-appmint/15 text-appmint',
        };
      }
      return {
        name: 'Hypertonic / High-Carb',
        advice: 'เน้นพลังงานสูง เหมาะกับการซ้อมยาวหรือแข่งขัน (ควรจิบน้ำเปล่าตาม)',
        textClass: 'text-amber-400',
        barClass: 'bg-amber-400',
        badgeClass: 'border-amber-400/40 bg-amber-400/15 text-amber-300',
      };
    }

    /**
     * อัปเดตสถานะปุ่ม Quick Preset ให้ตรงกับปริมาณน้ำปัจจุบัน
     */
    function highlightPreset(water) {
      presetButtons.forEach((btn) => {
        const val = Number(btn.dataset.water);
        if (val === water) {
          btn.className = 'preset-btn rounded-xl border border-appsky bg-appsky/15 py-2 text-xs font-bold text-appsky transition active:scale-95';
        } else {
          btn.className = 'preset-btn rounded-xl border border-slate-700 bg-appbg py-2 text-xs font-semibold text-slate-200 transition hover:border-appsky hover:text-appsky active:scale-95';
        }
      });
    }

    /**
     * สลับโหมดการคำนวณระหว่างหาความเข้มข้น (%) กับหาปริมาณคาร์บ (g)
     */
    function setMode(mode) {
      currentMode = mode;
      if (mode === 'percent') {
        tabPercent.className = 'rounded-xl bg-appsky px-3 py-2.5 text-sm font-bold text-slate-950 shadow transition active:scale-[0.98]';
        tabGrams.className = 'rounded-xl px-3 py-2.5 text-sm font-semibold text-slate-300 transition hover:bg-slate-800 active:scale-[0.98]';
        carbGroup.classList.remove('hidden');
        targetPctGroup.classList.add('hidden');
      } else {
        tabGrams.className = 'rounded-xl bg-appsky px-3 py-2.5 text-sm font-bold text-slate-950 shadow transition active:scale-[0.98]';
        tabPercent.className = 'rounded-xl px-3 py-2.5 text-sm font-semibold text-slate-300 transition hover:bg-slate-800 active:scale-[0.98]';
        targetPctGroup.classList.remove('hidden');
        carbGroup.classList.add('hidden');
      }
      calculate();
    }

    /**
     * คำนวณค่าต่างๆ และอัปเดต UI แบบเรียลไทม์
     */
    function calculate() {
      const water = Math.max(0, parseFloat(waterInput.value) || 0);
      highlightPreset(water);

      let carbs = 0;
      let pct = 0;

      if (currentMode === 'percent') {
        carbs = Math.max(0, parseFloat(carbInput.value) || 0);
        pct = water > 0 ? (carbs / water) * 100 : 0;
        mainResultLabel.textContent = 'ความเข้มข้นที่ได้ (% w/v)';
        mainResultValue.textContent = `${pct.toFixed(1)}%`;
        subMetricLabel.textContent = 'คาร์บทั้งหมด';
        subMetricValue.textContent = `${carbs.toFixed(1)} g`;
      } else {
        pct = Math.max(0, parseFloat(targetPctInput.value) || 0);
        carbs = (water * pct) / 100;
        mainResultLabel.textContent = 'ปริมาณคาร์บที่ต้องตวงใส่';
        mainResultValue.textContent = `${carbs.toFixed(1)} g`;
        subMetricLabel.textContent = 'ความเข้มข้น';
        subMetricValue.textContent = `${pct.toFixed(1)}%`;
      }

      const kcal = carbs * 4;
      const approxTotalVol = water + carbs * 0.62;
      const zone = getZoneInfo(pct);

      // อัปเดตสีโซนและแถบ Visual Bar (สเกล 0% - 12%)
      mainResultValue.className = `mt-0.5 block text-3xl font-extrabold tracking-tight ${zone.textClass}`;
      zoneBadge.textContent = zone.name;
      zoneBadge.className = `rounded-full border px-3 py-1 text-xs font-bold ${zone.badgeClass}`;
      zoneAdvice.textContent = zone.advice;

      const barWidth = Math.min(100, Math.max(0, (pct / 12) * 100));
      zoneBarFill.style.width = `${barWidth}%`;
      zoneBarFill.className = `relative h-full rounded-full transition-all duration-300 ${zone.barClass}`;

      kcalValue.textContent = `${Math.round(kcal)} kcal`;
      totalVolValue.textContent = `~${Math.round(approxTotalVol)} ml`;

      return { water, carbs, pct, kcal, mode: currentMode };
    }

    /**
     * อ่านรายการสูตรโปรดจาก localStorage
     */
    function loadRecipes() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        return raw ? JSON.parse(raw) : [];
      } catch {
        return [];
      }
    }

    /**
     * บันทึกรายการสูตรโปรดลง localStorage
     */
    function persistRecipes(recipes) {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(recipes));
    }

    /**
     * แสดงรายการสูตรโปรดทั้งหมด
     */
    function renderRecipes() {
      const recipes = loadRecipes();
      recipeCount.textContent = `${recipes.length} สูตร`;

      if (!recipes.length) {
        recipeList.innerHTML = '<p class="py-6 text-center text-sm text-slate-400">ยังไม่มีสูตรโปรด ลองตั้งชื่อแล้วกด "บันทึกสูตร" ด้านบนได้เลย</p>';
        return;
      }

      recipeList.innerHTML = '';
      recipes.forEach((r) => {
        const zone = getZoneInfo(r.pct);
        const row = document.createElement('div');
        row.className = 'flex items-center justify-between gap-3 py-3';

        const infoBtn = document.createElement('button');
        infoBtn.type = 'button';
        infoBtn.className = 'min-w-0 flex-1 text-left transition hover:opacity-80 active:scale-[0.99]';
        infoBtn.title = 'กดเพื่อเรียกใช้สูตรนี้';
        infoBtn.addEventListener('click', () => {
          waterInput.value = r.water;
          carbInput.value = Number(r.carbs.toFixed(1));
          targetPctInput.value = Number(r.pct.toFixed(1));
          setMode(r.mode || 'percent');
          showToast(`เรียกใช้สูตร "${r.name}" แล้ว`);
        });

        infoBtn.innerHTML = `
          <div class="flex items-center gap-2">
            <span class="truncate text-sm font-semibold text-white">${r.name}</span>
            <span class="shrink-0 rounded-full border px-2 py-0.5 text-[10px] font-bold ${zone.badgeClass}">${r.pct.toFixed(1)}%</span>
          </div>
          <p class="mt-0.5 text-xs text-slate-400">น้ำ ${r.water} ml · คาร์บ ${Number(r.carbs).toFixed(1)} g · ${Math.round(r.carbs * 4)} kcal</p>
        `;

        const delBtn = document.createElement('button');
        delBtn.type = 'button';
        delBtn.setAttribute('aria-label', `ลบสูตร ${r.name}`);
        delBtn.className = 'flex h-9 w-9 shrink-0 items-center justify-center rounded-xl border border-slate-700 bg-slate-800 text-slate-400 transition hover:border-red-500/50 hover:bg-red-950/60 hover:text-red-300 active:scale-95';
        delBtn.innerHTML = `<svg class="h-4 w-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16"/></svg>`;
        delBtn.addEventListener('click', () => {
          const next = loadRecipes().filter((item) => item.id !== r.id);
          persistRecipes(next);
          renderRecipes();
          showToast(`ลบสูตร "${r.name}" เรียบร้อยแล้ว`);
        });

        row.appendChild(infoBtn);
        row.appendChild(delBtn);
        recipeList.appendChild(row);
      });
    }

    // ผูก Event Listeners
    tabPercent.addEventListener('click', () => setMode('percent'));
    tabGrams.addEventListener('click', () => setMode('grams'));

    presetButtons.forEach((btn) => {
      btn.addEventListener('click', () => {
        waterInput.value = btn.dataset.water;
        calculate();
      });
    });

    [waterInput, carbInput, targetPctInput].forEach((input) => {
      input.addEventListener('input', calculate);
      input.addEventListener('change', calculate);
    });

    saveRecipeBtn.addEventListener('click', () => {
      const current = calculate();
      if (current.water <= 0) {
        showToast('กรุณากรอกปริมาณน้ำให้มากกว่า 0 ml', 'error');
        return;
      }
      const defaultName = `ขวด ${current.water}ml ${current.pct.toFixed(1)}%`;
      const name = recipeNameInput.value.trim() || defaultName;
      const recipes = loadRecipes();
      recipes.unshift({
        id: Date.now(),
        name,
        water: current.water,
        carbs: current.carbs,
        pct: current.pct,
        mode: current.mode,
      });
      try {
        persistRecipes(recipes.slice(0, 20));
        recipeNameInput.value = '';
        renderRecipes();
        showToast(`บันทึกสูตร "${name}" เรียบร้อยแล้ว`);
      } catch {
        showToast('ไม่สามารถบันทึกสูตรได้ พื้นที่จัดเก็บอาจเต็ม', 'error');
      }
    });

    // เริ่มต้นคำนวณและแสดงสูตรที่บันทึกไว้
    calculate();
    renderRecipes();
  </script>
</body>
</html>

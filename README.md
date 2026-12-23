<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>AR Camera Shooter - เกมกล้องยิงเพื่อน</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; -webkit-tap-highlight-color: transparent; user-select: none; }
    html, body {
      width: 100%; height: 100%; overflow: hidden;
      background: #0b0f19; color: #fff;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      touch-action: manipulation;
    }

    #camera-feed {
      position: fixed; inset: 0; width: 100%; height: 100%;
      object-fit: cover; z-index: 0; background: #000;
    }
    #camera-feed.mirror { transform: scaleX(-1); }

    /* โหมดจำลองกรณีไม่มีกล้อง */
    #sim-bg {
      position: fixed; inset: 0; z-index: 0; display: none;
      background:
        radial-gradient(circle at 50% 45%, rgba(0, 229, 255, 0.14), transparent 60%),
        linear-gradient(rgba(0, 229, 255, 0.08) 1px, transparent 1px),
        linear-gradient(90deg, rgba(0, 229, 255, 0.08) 1px, transparent 1px),
        #070b14;
      background-size: 100% 100%, 40px 40px, 40px 40px, 100% 100%;
    }
    #sim-bg.active { display: block; }

    /* เป้าเล็งกลางจอ */
    #crosshair {
      position: fixed; left: 50%; top: 50%; transform: translate(-50%, -50%);
      width: 48px; height: 48px; z-index: 10; pointer-events: none;
      transition: transform 0.06s ease;
    }
    #crosshair.hit { transform: translate(-50%, -50%) scale(1.35); }
    #crosshair::before, #crosshair::after {
      content: ""; position: absolute; background: rgba(0, 255, 170, 0.9);
      box-shadow: 0 0 8px rgba(0, 255, 170, 0.8);
    }
    #crosshair::before { left: 50%; top: 0; width: 2px; height: 100%; transform: translateX(-50%); }
    #crosshair::after { top: 50%; left: 0; height: 2px; width: 100%; transform: translateY(-50%); }
    #crosshair-dot {
      position: absolute; left: 50%; top: 50%; transform: translate(-50%, -50%);
      width: 6px; height: 6px; border-radius: 50%; background: #ff3b30;
    }

    /* HUD ด้านบน */
    #hud {
      position: fixed; top: 0; left: 0; right: 0; z-index: 20;
      padding: 12px 14px;
      display: flex; justify-content: space-between; align-items: flex-start;
      background: linear-gradient(to bottom, rgba(0,0,0,0.65), transparent);
      pointer-events: none;
    }
    .hud-box {
      background: rgba(12, 18, 32, 0.72); border: 1px solid rgba(255,255,255,0.16);
      backdrop-filter: blur(8px); border-radius: 14px; padding: 8px 12px;
      pointer-events: auto;
    }
    #score-val { font-size: 26px; font-weight: 800; color: #00ffaa; line-height: 1.1; }
    #weapon-name { font-size: 13px; color: #ffd166; font-weight: 700; margin-top: 2px; }
    #next-unlock { font-size: 11px; color: #cbd5e1; margin-top: 2px; }
    .hud-actions { display: flex; gap: 8px; pointer-events: auto; }
    .icon-btn {
      width: 42px; height: 42px; border-radius: 12px; border: 1px solid rgba(255,255,255,0.2);
      background: rgba(12, 18, 32, 0.78); color: #fff; font-size: 18px;
      display: flex; align-items: center; justify-content: center; cursor: pointer;
    }
    .icon-btn:active { transform: scale(0.92); }

    /* ตัวปืนด้านล่าง */
    #weapon-wrap {
      position: fixed; bottom: -10px; left: 50%; transform: translateX(-50%);
      width: min(320px, 85vw); height: 220px; z-index: 15; pointer-events: none;
      display: flex; align-items: flex-end; justify-content: center;
      transition: transform 0.06s ease-out;
    }
    #weapon-wrap.recoil { transform: translateX(-50%) translateY(18px) rotate(-3deg) scale(1.04); }
    #muzzle-flash {
      position: fixed; left: 50%; top: 50%; transform: translate(-50%, -50%);
      width: 70px; height: 70px; border-radius: 50%;
      background: radial-gradient(circle, #fff 0%, #ffd000 35%, rgba(255,80,0,0) 70%);
      z-index: 12; pointer-events: none; opacity: 0;
    }
    #muzzle-flash.show { opacity: 1; }

    /* ปุ่มยิงด้านล่าง */
    #shoot-btn {
      position: fixed; bottom: 26px; right: 20px; z-index: 25;
      width: 84px; height: 84px; border-radius: 50%;
      border: 3px solid rgba(255,255,255,0.5);
      background: radial-gradient(circle at 30% 30%, #ff5f57, #c81d25);
      color: #fff; font-weight: 800; font-size: 15px;
      box-shadow: 0 8px 24px rgba(200, 29, 37, 0.55);
      cursor: pointer;
    }
    #shoot-btn:active { transform: scale(0.92); }

    /* ข้อความลอย +0.1 และอัปเกรด */
    .float-text {
      position: fixed; left: 50%; top: 44%; transform: translateX(-50%);
      font-size: 24px; font-weight: 900; color: #00ffaa;
      text-shadow: 0 2px 10px rgba(0,0,0,0.8); z-index: 30; pointer-events: none;
      animation: floatUp 0.65s ease-out forwards;
    }
    @keyframes floatUp {
      0% { opacity: 1; transform: translate(-50%, 0) scale(1); }
      100% { opacity: 0; transform: translate(-50%, -65px) scale(1.25); }
    }
    #banner {
      position: fixed; top: 96px; left: 50%; transform: translateX(-50%);
      background: linear-gradient(135deg, #ffb703, #fb8500);
      color: #111; font-weight: 800; padding: 10px 18px; border-radius: 999px;
      z-index: 40; display: none; box-shadow: 0 6px 20px rgba(251,133,0,0.45);
      white-space: nowrap;
    }

    /* หน้าต่างขออนุญาตเปิดกล้อง & ตั้งค่า */
    .modal-backdrop {
      position: fixed; inset: 0; z-index: 100;
      background: rgba(5, 8, 16, 0.88); backdrop-filter: blur(8px);
      display: flex; align-items: center; justify-content: center; padding: 18px;
    }
    .modal-backdrop.hidden { display: none; }
    .modal {
      width: 100%; max-width: 390px; background: #141c2f;
      border: 1px solid rgba(255,255,255,0.16); border-radius: 20px;
      padding: 22px; text-align: center; box-shadow: 0 18px 40px rgba(0,0,0,0.6);
    }
    .modal h2 { font-size: 20px; margin-bottom: 10px; color: #fff; }
    .modal p { font-size: 14px; color: #cbd5e1; line-height: 1.5; margin-bottom: 16px; }
    .btn {
      width: 100%; padding: 13px 16px; border: none; border-radius: 12px;
      font-size: 15px; font-weight: 700; cursor: pointer; margin-top: 8px;
    }
    .btn-primary { background: #00c896; color: #051b14; }
    .btn-secondary { background: #26324d; color: #fff; }
    .btn-danger { background: #c81d25; color: #fff; }
    #cam-error-box {
      display: none; text-align: left; font-size: 12.5px; color: #fecaca;
      background: rgba(200, 29, 37, 0.2); border: 1px solid rgba(255,95,87,0.45);
      border-radius: 12px; padding: 10px 12px; margin-bottom: 12px; line-height: 1.45;
    }
    input[type="text"] {
      width: 100%; padding: 11px 12px; border-radius: 10px; border: 1px solid rgba(255,255,255,0.2);
      background: #0b101d; color: #fff; font-size: 15px; text-align: center; margin-bottom: 8px;
    }
    .skin-row { display: flex; gap: 8px; margin-top: 8px; }
    .skin-btn { flex: 1; padding: 8px; border-radius: 10px; border: 1px solid rgba(255,255,255,0.2); background: #26324d; color: #fff; font-size: 13px; cursor: pointer; }
  </style>
</head>
<body>

  <video id="camera-feed" autoplay playsinline muted></video>
  <div id="sim-bg"></div>

  <div id="crosshair"><div id="crosshair-dot"></div></div>
  <div id="muzzle-flash"></div>

  <div id="hud">
    <div class="hud-box">
      <div id="score-val">0.0</div>
      <div id="weapon-name">ปืนพกไม้</div>
      <div id="next-unlock">อัปเกรดถัดไป: 1.0 คะแนน</div>
    </div>
    <div class="hud-actions">
      <button class="icon-btn" id="flip-cam-btn" title="สลับกล้อง">🔄</button>
      <button class="icon-btn" id="settings-btn" title="ตั้งค่า">⚙️</button>
    </div>
  </div>

  <div id="banner"></div>

  <div id="weapon-wrap"></div>
  <button id="shoot-btn">ยิง!</button>

  <!-- หน้าต่างขออนุญาตเปิดกล้อง -->
  <div class="modal-backdrop" id="cam-modal">
    <div class="modal">
      <h2>อนุญาตให้เปิดกล้องไหมครับ?</h2>
      <p>เกมนี้ต้องใช้กล้องจริงของคุณเพื่อเล็งยิงเพื่อน (1 นัด = +0.1 คะแนน) และเปลี่ยนปืนให้ยิงเร็วขึ้นเมื่อคะแนนถึงกำหนดครับ</p>
      <div id="cam-error-box"></div>
      <button class="btn btn-primary" id="allow-cam-btn">✅ อนุญาตเปิดกล้อง</button>
      <button class="btn btn-secondary" id="sim-mode-btn">🎮 เล่นโหมดจำลอง (ไม่ต้องใช้กล้อง)</button>
    </div>
  </div>

  <!-- หน้าต่างตั้งค่าและโค้ดลับ -->
  <div class="modal-backdrop hidden" id="settings-modal">
    <div class="modal">
      <h2>⚙️ ตั้งค่า & โค้ดลับ</h2>
      <input type="text" id="cheat-input" placeholder="ใส่โค้ดลับ (เช่น PRO หรือ GOLD)" />
      <button class="btn btn-primary" id="apply-cheat-btn">ใช้โค้ดลับ</button>
      <div class="skin-row">
        <button class="skin-btn" data-skin="default">สกินปกติ</button>
        <button class="skin-btn" data-skin="gold">สกินทอง</button>
      </div>
      <button class="btn btn-secondary" id="toggle-sound-btn">🔊 เสียง: เปิด</button>
      <button class="btn btn-secondary" id="reopen-cam-btn">📷 เปิด/ขอสิทธิ์กล้องใหม่</button>
      <button class="btn btn-danger" id="reset-score-btn">รีเซ็ตคะแนน</button>
      <button class="btn btn-secondary" id="close-settings-btn">ปิดหน้าต่าง</button>
    </div>
  </div>

  <script>
    const WEAPONS = [
      { id: 'wood', name: 'ปืนพกไม้', req: 0.0, delay: 420, auto: false, pitch: 260 },
      { id: 'pistol', name: 'ปืนพกเหล็ก', req: 1.0, delay: 290, auto: false, pitch: 380 },
      { id: 'smg', name: 'SMG', req: 3.0, delay: 140, auto: true, pitch: 520 },
      { id: 'rifle', name: 'ไรเฟิลจู่โจม', req: 6.0, delay: 95, auto: true, pitch: 440 },
      { id: 'minigun', name: 'มินิกัน', req: 10.0, delay: 55, auto: true, pitch: 660 }
    ];

    let scoreTenths = 0; // เก็บเป็นจำนวนเต็มกันเลขทศนิยมคลาดเคลื่อน
    let currentWeaponIdx = 0;
    let forcedWeaponIdx = null;
    let goldUnlocked = false;
    let currentSkin = 'default';
    let soundOn = true;
    let facingMode = 'environment';
    let activeStream = null;
    let shootTimer = null;
    let lastShot = 0;
    let audioCtx = null;

    const video = document.getElementById('camera-feed');
    const simBg = document.getElementById('sim-bg');
    const scoreVal = document.getElementById('score-val');
    const weaponName = document.getElementById('weapon-name');
    const nextUnlock = document.getElementById('next-unlock');
    const weaponWrap = document.getElementById('weapon-wrap');
    const crosshair = document.getElementById('crosshair');
    const flash = document.getElementById('muzzle-flash');
    const banner = document.getElementById('banner');
    const camModal = document.getElementById('cam-modal');
    const camErrorBox = document.getElementById('cam-error-box');
    const settingsModal = document.getElementById('settings-modal');

    function getWeaponSVG(id, skin) {
      const isGold = skin === 'gold' && goldUnlocked;
      const metal = isGold ? '#f4c430' : (id === 'wood' ? '#8d5524' : '#4b5563');
      const dark = isGold ? '#b8860b' : (id === 'wood' ? '#5c3317' : '#1f2937');
      const accent = isGold ? '#fff3a1' : (id === 'wood' ? '#c68642' : '#9ca3af');

      if (id === 'wood' || id === 'pistol') {
        return `<svg viewBox="0 0 220 180" width="210" height="175">
          <rect x="88" y="88" width="44" height="86" rx="8" fill="${dark}" transform="rotate(-12 110 130)"/>
          <rect x="78" y="34" width="64" height="72" rx="10" fill="${metal}"/>
          <rect x="92" y="18" width="36" height="28" rx="6" fill="${dark}"/>
          <rect x="100" y="20" width="20" height="8" rx="3" fill="${accent}"/>
          <circle cx="110" cy="70" r="9" fill="${accent}" opacity="0.7"/>
        </svg>`;
      }
      if (id === 'smg') {
        return `<svg viewBox="0 0 240 190" width="230" height="185">
          <rect x="102" y="100" width="36" height="82" rx="6" fill="${dark}"/>
          <rect x="80" y="42" width="80" height="68" rx="8" fill="${metal}"/>
          <rect x="96" y="16" width="48" height="32" rx="5" fill="${dark}"/>
          <rect x="106" y="10" width="28" height="14" rx="4" fill="${accent}"/>
          <rect x="88" y="54" width="64" height="10" rx="4" fill="${accent}"/>
        </svg>`;
      }
      if (id === 'rifle') {
        return `<svg viewBox="0 0 260 200" width="250" height="195">
          <rect x="110" y="110" width="40" height="86" rx="6" fill="${dark}"/>
          <rect x="88" y="50" width="84" height="72" rx="8" fill="${metal}"/>
          <rect x="108" y="8" width="44" height="50" rx="6" fill="${dark}"/>
          <rect x="118" y="2" width="24" height="18" rx="4" fill="${accent}"/>
          <rect x="94" y="64" width="72" height="14" rx="4" fill="${accent}"/>
          <circle cx="130" cy="88" r="11" fill="#00e5ff" opacity="0.75"/>
        </svg>`;
      }
      return `<svg viewBox="0 0 280 210" width="270" height="205">
        <rect x="112" y="118" width="56" height="88" rx="8" fill="${dark}"/>
        <rect x="80" y="58" width="120" height="74" rx="12" fill="${metal}"/>
        <circle cx="110" cy="36" r="16" fill="${dark}" stroke="${accent}" stroke-width="4"/>
        <circle cx="140" cy="24" r="16" fill="${dark}" stroke="${accent}" stroke-width="4"/>
        <circle cx="170" cy="36" r="16" fill="${dark}" stroke="${accent}" stroke-width="4"/>
        <circle cx="140" cy="52" r="16" fill="${dark}" stroke="${accent}" stroke-width="4"/>
        <rect x="96" y="76" width="88" height="16" rx="6" fill="#00ffaa" opacity="0.8"/>
      </svg>`;
    }

    function updateHUD() {
      const score = scoreTenths / 10;
      scoreVal.textContent = score.toFixed(1);

      let unlockedIdx = 0;
      WEAPONS.forEach((w, i) => {
        if (score >= w.req) unlockedIdx = i;
      });
      const newIdx = forcedWeaponIdx !== null ? forcedWeaponIdx : unlockedIdx;
      if (newIdx > currentWeaponIdx) {
        showBanner(`อัปเกรด! ${WEAPONS[newIdx].name}`);
      }
      currentWeaponIdx = newIdx;
      const w = WEAPONS[currentWeaponIdx];
      weaponName.textContent = w.name + (currentSkin === 'gold' && goldUnlocked ? ' (ทอง)' : '');

      const nextW = WEAPONS[currentWeaponIdx + 1];
      nextUnlock.textContent = nextW ? `อัปเกรดถัดไป: ${nextW.req.toFixed(1)} คะแนน` : 'ระดับสูงสุดแล้ว!';
      weaponWrap.innerHTML = getWeaponSVG(w.id, currentSkin);
    }

    function showBanner(text) {
      banner.textContent = text;
      banner.style.display = 'block';
      clearTimeout(banner._t);
      banner._t = setTimeout(() => banner.style.display = 'none', 2000);
    }

    function playSound(pitch) {
      if (!soundOn) return;
      try {
        if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
        if (audioCtx.state === 'suspended') audioCtx.resume();
        const osc = audioCtx.createOscillator();
        const gain = audioCtx.createGain();
        osc.type = currentWeaponIdx >= 2 ? 'sawtooth' : 'triangle';
        osc.frequency.setValueAtTime(pitch, audioCtx.currentTime);
        osc.frequency.exponentialRampToValueAtTime(60, audioCtx.currentTime + 0.08);
        gain.gain.setValueAtTime(0.18, audioCtx.currentTime);
        gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + 0.09);
        osc.connect(gain);
        gain.connect(audioCtx.destination);
        osc.start();
        osc.stop(audioCtx.currentTime + 0.09);
      } catch (e) {}
    }

    function fireShot() {
      const now = Date.now();
      const w = WEAPONS[currentWeaponIdx];
      if (now - lastShot < w.delay) return;
      lastShot = now;

      scoreTenths += 1;
      updateHUD();
      playSound(w.pitch);

      weaponWrap.classList.add('recoil');
      crosshair.classList.add('hit');
      flash.classList.add('show');
      setTimeout(() => {
        weaponWrap.classList.remove('recoil');
        crosshair.classList.remove('hit');
        flash.classList.remove('show');
      }, 65);

      const ft = document.createElement('div');
      ft.className = 'float-text';
      ft.textContent = '+0.1';
      ft.style.left = (50 + (Math.random() * 14 - 7)) + '%';
      document.body.appendChild(ft);
      setTimeout(() => ft.remove(), 650);
    }

    const shootBtn = document.getElementById('shoot-btn');
    shootBtn.addEventListener('pointerdown', (e) => {
      e.preventDefault();
      fireShot();
      if (WEAPONS[currentWeaponIdx].auto) {
        clearInterval(shootTimer);
        shootTimer = setInterval(fireShot, WEAPONS[currentWeaponIdx].delay);
      }
    });
    ['pointerup', 'pointercancel', 'pointerleave'].forEach(ev => {
      shootBtn.addEventListener(ev, () => clearInterval(shootTimer));
    });

    async function startCamera() {
      camErrorBox.style.display = 'none';
      if (activeStream) activeStream.getTracks().forEach(t => t.stop());

      if (!navigator.mediaDevices || !navigator.mediaDevices.getUserMedia) {
        camErrorBox.style.display = 'block';
        camErrorBox.innerHTML = '⚠️ เบราว์เซอร์นี้ไม่รองรับการเปิดกล้องในหน้าต่างนี้ กรุณาเปิดผ่านลิงก์ <b>https://</b> ใน Google Chrome หรือกดเล่นโหมดจำลองด้านล่างครับ';
        return;
      }

      try {
        activeStream = await navigator.mediaDevices.getUserMedia({
          video: { facingMode }, audio: false
        });
      } catch (err1) {
        try {
          activeStream = await navigator.mediaDevices.getUserMedia({ video: true, audio: false });
        } catch (err2) {
          camErrorBox.style.display = 'block';
          camErrorBox.innerHTML = '❌ เปิดกล้องไม่ได้: ' + (err2.name || err2.message) +
            '<br>1) แตะไอคอนตั้งค่าข้างช่อง URL ใน Chrome → สิทธิ์ → กล้อง → อนุญาต<br>2) รีเฟรชหน้าเว็บแล้วกดอนุญาตอีกครั้ง หรือเลือกเล่นโหมดจำลองครับ';
          return;
        }
      }

      video.srcObject = activeStream;
      video.classList.toggle('mirror', facingMode === 'user');
      simBg.classList.remove('active');
      camModal.classList.add('hidden');
    }

    document.getElementById('allow-cam-btn').addEventListener('click', startCamera);
    document.getElementById('sim-mode-btn').addEventListener('click', () => {
      if (activeStream) activeStream.getTracks().forEach(t => t.stop());
      video.srcObject = null;
      simBg.classList.add('active');
      camModal.classList.add('hidden');
    });

    document.getElementById('flip-cam-btn').addEventListener('click', () => {
      facingMode = facingMode === 'environment' ? 'user' : 'environment';
      startCamera();
    });

    document.getElementById('settings-btn').addEventListener('click', () => settingsModal.classList.remove('hidden'));
    document.getElementById('close-settings-btn').addEventListener('click', () => settingsModal.classList.add('hidden'));
    document.getElementById('reopen-cam-btn').addEventListener('click', () => {
      settingsModal.classList.add('hidden');
      camModal.classList.remove('hidden');
    });
    document.getElementById('toggle-sound-btn').addEventListener('click', (e) => {
      soundOn = !soundOn;
      e.target.textContent = soundOn ? '🔊 เสียง: เปิด' : '🔇 เสียง: ปิด';
    });
    document.getElementById('reset-score-btn').addEventListener('click', () => {
      scoreTenths = 0;
      forcedWeaponIdx = null;
      currentWeaponIdx = 0;
      updateHUD();
      showBanner('รีเซ็ตคะแนนแล้ว');
    });
    document.getElementById('apply-cheat-btn').addEventListener('click', () => {
      const code = document.getElementById('cheat-input').value.trim().toUpperCase();
      if (code === 'PRO') {
        forcedWeaponIdx = WEAPONS.length - 1;
        updateHUD();
        showBanner('ปลดล็อกมินิกัน!');
      } else if (code === 'GOLD') {
        goldUnlocked = true;
        currentSkin = 'gold';
        updateHUD();
        showBanner('ปลดล็อกสกินปืนทอง!');
      } else {
        showBanner('โค้ดไม่ถูกต้อง');
      }
      document.getElementById('cheat-input').value = '';
    });
    document.querySelectorAll('.skin-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        if (btn.dataset.skin === 'gold' && !goldUnlocked) {
          showBanner('ใส่โค้ด GOLD เพื่อปลดล็อก');
          return;
        }
        currentSkin = btn.dataset.skin;
        updateHUD();
      });
    });

    updateHUD();
  </script>
</body>
</html>

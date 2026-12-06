# didactic-chainsaw
YouTube
name: Build VR Emulator APK

on:
  workflow_dispatch:
  push:
    paths:
      - 'VR_Emulyator_2_Android_Project.zip'
      - '.github/workflows/build-apk.yml'

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Unpack Android project
        run: unzip -o VR_Emulyator_2_Android_Project.zip -d .

      - name: Set up Java
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Set up Gradle
        uses: gradle/actions/setup-gradle@v4

      - name: Set up Android SDK
        uses: android-actions/setup-android@v3

      - name: Install Android SDK packages
        run: sdkmanager "platforms;android-36" "build-tools;36.0.0"

      - name: Build debug APK
        working-directory: VR_Emulyator_2_Android
        run: |
          chmod +x ./gradlew
          ./gradlew --no-daemon assembleDebug

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: VR-Emulyator-2-APK
          path: VR_Emulyator_2_Android/app/build/outputs/apk/debug/*.apk
          if-no-files-found: error
          VR_Emulyator_2_Android_Project.zip<!doctype html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no">
<meta name="theme-color" content="#10172b">
<title>VR ЭМУЛЯТОР</title>
<style>
  * { box-sizing: border-box; }
  html, body { margin:0; width:100%; height:100%; overflow:hidden; background:#080d19; color:#fff; font-family:system-ui,Arial,sans-serif; }
  #scene { position:fixed; inset:0; overflow:hidden; background:linear-gradient(#172d54 0%,#5688a8 52%,#263d3c 53%,#101b25 100%); }
  #sky { position:absolute; inset:-25%; transform:translate3d(0,0,0); will-change:transform; }
  .sun { position:absolute; width:90px; height:90px; border-radius:50%; background:#ffe7a0; box-shadow:0 0 70px 25px #ffd78b88; top:19%; left:47%; }
  .mountain { position:absolute; bottom:34%; width:0;height:0;border-left:32vw solid transparent;border-right:32vw solid transparent;border-bottom:40vh solid #344d63; }
  .m1 { left:-5%; } .m2 { left:35%; border-bottom-color:#263e55; transform:scale(1.25); }
  .ground { position:absolute; bottom:-10%; left:-20%; width:140%; height:48%; background:linear-gradient(#284c45,#10251f); border-radius:50% 50% 0 0; }
  .star { position:absolute; width:3px;height:3px;border-radius:50%;background:white;opacity:.8; }
  #hud { position:fixed; inset:0; display:flex; flex-direction:column; justify-content:space-between; padding:18px; pointer-events:none; }
  header, footer { text-align:center; text-shadow:0 2px 8px #000; }
  h1 { font-size:clamp(20px,5vw,32px); margin:4px 0; letter-spacing:2px; }
  #status { font-size:14px; opacity:.9; }
  #controls { pointer-events:auto; display:flex; justify-content:center; flex-wrap:wrap; gap:9px; }
  button { border:1px solid #ffffff55; border-radius:14px; padding:12px 16px; background:#172642dd; color:white; font-size:15px; font-weight:600; }
  button:active { background:#31527d; }
  #help { max-width:540px; margin:0 auto 12px; font-size:12px; opacity:.85; }
  body.vr #hud { display:none; }
  body.vr #scene { width:100vw; }
  #divider { display:none; }
  body.vr #divider { display:block; position:fixed; left:50%; top:0; bottom:0; width:2px; background:#000; z-index:5; }
  #reticle { position:fixed; display:none; left:50%; top:50%; width:8px;height:8px;border:1px solid #ffffff99;border-radius:50%;transform:translate(-50%,-50%); }
  body.vr #reticle { display:block; }
  #hint { font-size:12px; opacity:.8; margin-top:6px; }
</style>
</head>
<body>
<div id="scene">
  <div id="sky">
    <div class="sun"></div><div class="mountain m1"></div><div class="mountain m2"></div><div class="ground"></div>
  </div>
</div>
<div id="divider"></div><div id="reticle"></div>
<div id="hud">
  <header>
    <h1>🥽 VR ЭМУЛЯТОР</h1>
    <div id="status">Демонстрационная VR-сцена · телефонный гироскоп</div>
  </header>
  <footer>
    <div id="help">Нажми «Включить движение», разреши доступ к датчикам, затем нажми «VR-режим» и вставь телефон в очки.</div>
    <div id="controls">
      <button id="motion">Включить движение</button>
      <button id="vr">VR-режим</button>
      <button id="full">На весь экран</button>
      <button id="reset">Сбросить вид</button>
    </div>
    <div id="hint">Если датчики недоступны, сцену можно двигать пальцем.</div>
  </footer>
</div>
<script>
(() => {
  const sky = document.getElementById('sky');
  const status = document.getElementById('status');
  let yaw = 0, pitch = 0, baseYaw = null, baseBeta = null, dragging = false, lastX = 0, lastY = 0;
  let sensorOn = false;
  // Decorative stars
  for (let i=0;i<55;i++) {
    const s=document.createElement('i'); s.className='star';
    s.style.left=(Math.random()*100)+'%'; s.style.top=(Math.random()*48)+'%';
    s.style.opacity=(.25+Math.random()*.7); sky.appendChild(s);
  }
  function draw() {
    const x = Math.max(-35,Math.min(35,yaw))*-5;
    const y = Math.max(-25,Math.min(25,pitch))*3;
    sky.style.transform = `translate3d(${x}px,${y}px,0) scale(1.08)`;
  }
  document.getElementById('motion').addEventListener('click', async () => {
    try {
      if (typeof DeviceOrientationEvent !== 'undefined' &&
          typeof DeviceOrientationEvent.requestPermission === 'function') {
        const p = await DeviceOrientationEvent.requestPermission();
        if (p !== 'granted') throw new Error('Доступ к датчикам не разрешён');
      }
      window.addEventListener('deviceorientation', e => {
        if (e.alpha == null || e.beta == null) return;
        if (baseYaw === null) { baseYaw=e.alpha; baseBeta=e.beta; }
        yaw = ((e.alpha-baseYaw+540)%360)-180;
        pitch = e.beta-baseBeta;
        draw();
      });
      sensorOn = true;
      status.textContent = 'Движение головы включено — поворачивай телефон';
    } catch(err) {
      status.textContent = err.message || 'Не удалось включить датчики. Попробуй двигать сцену пальцем.';
    }
  });
  document.getElementById('vr').addEventListener('click', () => {
    document.body.classList.toggle('vr');
    status.textContent = document.body.classList.contains('vr') ?
      'VR-режим включён · экран разделён на две половины' :
      'Демонстрационная VR-сцена · телефонный гироскоп';
  });
  document.getElementById('full').addEventListener('click', async () => {
    try {
      if (!document.fullscreenElement) await document.documentElement.requestFullscreen();
      else await document.exitFullscreen();
    } catch(e) { status.textContent='Полноэкранный режим недоступен в этом браузере.'; }
  });
  document.getElementById('reset').addEventListener('click', () => {
    yaw=0; pitch=0; baseYaw=null; baseBeta=null; draw();
    status.textContent='Вид сброшен. Поверни телефон в нужное начальное положение.';
  });
  document.getElementById('scene').addEventListener('pointerdown', e => {
    dragging=true; lastX=e.clientX; lastY=e.clientY;
    document.getElementById('scene').setPointerCapture(e.pointerId);
  });
  document.getElementById('scene').addEventListener('pointermove', e => {
    if (!dragging || sensorOn) return;
    yaw += (e.clientX-lastX)*.12; pitch += (e.clientY-lastY)*.12;
    lastX=e.clientX; lastY=e.clientY; draw();
  });
  document.getElementById('scene').addEventListener('pointerup', () => dragging=false);
  draw();
})();
</script>
</body>
</html>name: Build VR Emulator APK
on:
  workflow_dispatch:
  push:
    paths:
      - 'VR_Emulyator_2_Android_Project.zip'
      - '.github/workflows/build-apk.yml'

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4
      - name: Unpack Android project
        run: unzip VR_Emulyator_2_Android_Project.zip -d .
      - name: Set up Java
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
      - name: Set up Gradle
        uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '9.6.0'
      - name: Set up Android SDK
        uses: android-actions/setup-android@v3
      - name: Install Android SDK packages
        run: sdkmanager "platforms;android-36" "build-tools;36.0.0"
      - name: Build debug APK
        working-directory: VR_Emulyator_2_Android
        run: gradle --no-daemon assembleDebug
      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: VR-Emulyator-2-APK
          path: VR_Emulyator_2_Android/app/build/outpu

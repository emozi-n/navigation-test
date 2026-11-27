<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Pull Compass (BLE)</title>
<link rel="stylesheet" href="destination-search.css">
<script src="destination-search.js" defer></script>
<style>
:root{--bg:#12151A;--panel:#191D24;--line:#262B33;--ink:#E9EAE6;--muted:#7C8794;--lock:#FFB020;--self:#4FD1FF;--bad:#FF5C5C;}
*{box-sizing:border-box}
html,body{margin:0;background:var(--bg);color:var(--ink);font-family:ui-monospace,Menlo,Consolas,monospace;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
main{max-width:520px;margin:0 auto;padding:0 20px 40px}
header{padding:20px;border-bottom:1px solid var(--line)}
h1{margin:0;font-size:22px}
.dot{display:inline-block;width:8px;height:8px;border-radius:50%;margin-right:6px;background:var(--bad)}
.dot.on{background:var(--lock)}
.small{font-size:12px;color:var(--muted)}
.gauge{position:relative;width:240px;height:240px;margin:28px auto 8px;border:1px solid var(--line);border-radius:50%;transition:box-shadow .25s}
.gauge.lock{box-shadow:0 0 36px 6px rgba(255,176,32,.35)}
.arrow{position:absolute;left:50%;top:0;width:0;height:100%;transition:transform .15s linear}
.arrow::before{content:"";position:absolute;left:-10px;top:8px;border:10px solid transparent;border-bottom:34px solid var(--lock);border-top:0}
.read{position:absolute;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center}
.read b{font-size:40px;color:var(--lock)}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:1px;background:var(--line);border:1px solid var(--line);border-radius:10px;overflow:hidden;margin-top:16px}
.cell{background:var(--panel);padding:10px 12px}.cell .v{margin-top:4px}
section{margin-top:20px;border:1px solid var(--line);border-radius:10px;background:var(--panel);padding:16px}
h2{margin:0 0 10px;font-size:15px}
label{display:block;font-size:11px;color:var(--muted);margin:8px 0 4px}
input[type=number],input[type=search],input[type=text]{width:100%;background:#0F1216;border:1px solid var(--line);border-radius:7px;padding:9px;color:var(--ink);font:inherit}
input[type=range]{width:100%;accent-color:var(--lock)}
button{font:inherit;border:1px solid var(--line);background:#0F1216;color:var(--ink);padding:10px 14px;border-radius:7px;cursor:pointer;margin:6px 6px 0 0}
button.primary{background:var(--lock);border-color:var(--lock);color:#1A1400}
.row{display:flex;gap:10px}.row>div{flex:1}
</style>
</head>
<body>
<header>
  <div class="small">子機 / Wearable Unit</div>
  <h1>Pull Compass</h1>
  <div class="small"><span class="dot" id="gpsDot"></span><span id="gpsText">GPS未開始</span></div>
  <div class="small"><span class="dot" id="bleDot"></span><span id="bleText">BLE未接続</span></div>
</header>
<main>
  <div class="gauge" id="gauge">
    <div class="arrow" id="arrow"></div>
    <div class="read"><b id="diff">--°</b><span class="small">目的地とのズレ</span></div>
  </div>
  <div class="grid">
    <div class="cell"><div class="small">手の向き</div><div class="v" id="head">--°</div></div>
    <div class="cell"><div class="small">目的地への方位</div><div class="v" id="bearing">--°</div></div>
    <div class="cell"><div class="small">自分の位置</div><div class="v" id="pos">未取得</div></div>
    <div class="cell"><div class="small">距離</div><div class="v" id="dist">--</div></div>
  </div>

  <section>
    <h2>01 開始(位置情報・BLE)</h2>
    <button class="primary" id="btnGps">位置情報を開始</button>
    <button id="btnBle">BLE接続</button>
    <div class="small" style="margin-top:10px">Android版Chromeで開いてください。端末の位置情報はオンにしてください。画面は点灯したままにします。</div>
  </section>

  <section>
    <h2>02 目的地</h2>
    <div class="destination-search">
      <label for="destinationQuery">住所・施設名</label>
      <div class="destination-search__row">
        <input id="destinationQuery" type="search" placeholder="例: 東京駅">
        <button id="destinationSearchButton" type="button">検索</button>
      </div>
      <p id="destinationSearchStatus" class="destination-search__status" role="status" aria-live="polite"></p>
      <div id="destinationResults" class="destination-search__results"></div>
      <p class="destination-search__credit">住所はOpenStreetMapの検索サービスへ送信されます。<br>© OpenStreetMap contributors</p>
    </div>
    <div class="row">
      <div><label>緯度</label><input type="number" step="0.000001" id="targetLat"></div>
      <div><label>経度</label><input type="number" step="0.000001" id="targetLng"></div>
    </div>
    <button id="btnSetTarget">この座標を目的地にする</button>
    <button id="btnUseCurrent">今の位置を目的地に(確認用)</button>
  </section>

  <section>
    <h2>03 設定</h2>
    <label>一致の角度幅: <span id="thVal">15</span>°(外れるときは+8°で判定)</label>
    <input type="range" min="3" max="45" value="15" id="th">
    <label>方位の補正(度)。磁気偏角(東が+、西が−)と取り付けのずれの合計</label>
    <input type="number" step="1" value="0" id="offset">
    <label><input type="checkbox" id="invert"> 回す向きと値の増減が逆なら、チェック</label>
  </section>
</main>

<script>
(() => {
  const SVC='6e5c0001-7a4b-4c0e-9d1a-0a2b3c4d5e6f', HEAD='6e5c0002-7a4b-4c0e-9d1a-0a2b3c4d5e6f', CMD='6e5c0003-7a4b-4c0e-9d1a-0a2b3c4d5e6f';
  const $ = id => document.getElementById(id);
  let selfLat=null, selfLng=null, tLat=null, tLng=null;
  let rawHead=null, headAt=0, cmdChar=null, aligned=false, busy=false, lastSend=0, lastOn=false, watchId=null;

  const rad = d => d*Math.PI/180, deg = r => r*180/Math.PI;
  const bearingTo = (a,b,c,d) => { const y=Math.sin(rad(d-b))*Math.cos(rad(c)); const x=Math.cos(rad(a))*Math.sin(rad(c))-Math.sin(rad(a))*Math.cos(rad(c))*Math.cos(rad(d-b)); return (deg(Math.atan2(y,x))+360)%360; };
  const distM = (a,b,c,d) => { const h=Math.sin(rad(c-a)/2)**2+Math.cos(rad(a))*Math.cos(rad(c))*Math.sin(rad(d-b)/2)**2; return 12742000*Math.asin(Math.sqrt(h)); };
  const angleDiff = (a,b) => ((b-a+540)%360)-180;
  const setGps = (on,t) => { $('gpsDot').classList.toggle('on',on); $('gpsText').textContent=t; };
  const setBle = (on,t) => { $('bleDot').classList.toggle('on',on); $('bleText').textContent=t; };

  async function send(on, level){
    if(!cmdChar || busy) return;
    busy = true;
    try{
      const v = new Uint8Array([on?1:0, level]);
      if(cmdChar.writeValueWithoutResponse) await cmdChar.writeValueWithoutResponse(v); else await cmdChar.writeValue(v);
      lastSend = performance.now(); lastOn = on;
    }catch(e){ setBle(true,'送信エラー: '+e.message); }
    finally{ busy = false; }
  }

  function currentHeading(){
    if(rawHead==null || performance.now()-headAt>1500) return null;   // 古い値は使わない
    return (rawHead*($('invert').checked?-1:1)+Number($('offset').value||0)+720)%360;
  }

  function update(){
    const h = currentHeading();
    $('head').textContent = h==null ? '--°' : h.toFixed(0)+'°';
    let diff = null;
    if(selfLat!=null) $('pos').textContent = selfLat.toFixed(5)+', '+selfLng.toFixed(5);
    if(selfLat!=null && tLat!=null){
      const b = bearingTo(selfLat,selfLng,tLat,tLng), d = distM(selfLat,selfLng,tLat,tLng);
      $('bearing').textContent = b.toFixed(0)+'°';
      $('dist').textContent = d<1000 ? d.toFixed(0)+' m' : (d/1000).toFixed(2)+' km';
      if(h!=null) diff = angleDiff(h,b);
    }
    if(diff==null){
      $('diff').textContent='--°'; $('gauge').classList.remove('lock'); aligned=false;
      if(lastOn) send(false,0);
      return;
    }
    const th = Number($('th').value);
    aligned = aligned ? Math.abs(diff)<=th+8 : Math.abs(diff)<=th;   // ちらつき防止
    $('diff').textContent = (diff>0?'+':'')+diff.toFixed(0)+'°';
    $('arrow').style.transform = 'rotate('+diff+'deg)';
    $('gauge').classList.toggle('lock', aligned);
    const now = performance.now();
    if(aligned){
      if(now-lastSend>500) send(true, Math.round(Math.max(60, 255-(Math.abs(diff)/(th+8))*195)));  // 生存信号を兼ねて再送
    }else if(lastOn){
      send(false,0);
    }
  }

  $('btnGps').onclick = async () => {
    if(!navigator.geolocation){ setGps(false,'位置情報に非対応'); return; }
    try{ if(navigator.wakeLock) await navigator.wakeLock.request('screen'); }catch(e){}
    if(watchId!=null) navigator.geolocation.clearWatch(watchId);
    watchId = navigator.geolocation.watchPosition(p => {
      selfLat=p.coords.latitude; selfLng=p.coords.longitude;
      setGps(true,'GPS取得中 (±'+p.coords.accuracy.toFixed(0)+'m)');
    }, e => setGps(false,'位置情報エラー: '+e.message), {enableHighAccuracy:true, maximumAge:1000, timeout:15000});
  };

  $('btnBle').onclick = async () => {
    if(!navigator.bluetooth){ setBle(false,'Web Bluetooth非対応(Android版Chromeで開く)'); return; }
    try{
      const dev = await navigator.bluetooth.requestDevice({filters:[{services:[SVC]}]});
      dev.addEventListener('gattserverdisconnected', () => { cmdChar=null; rawHead=null; setBle(false,'切断されました'); });
      const srv = await dev.gatt.connect();
      const sv = await srv.getPrimaryService(SVC);
      cmdChar = await sv.getCharacteristic(CMD);
      const hc = await sv.getCharacteristic(HEAD);
      hc.addEventListener('characteristicvaluechanged', e => {
        const v = e.target.value;
        if(v.getUint8(2)&1){ rawHead = v.getUint16(0,true)/10; headAt = performance.now(); }   // 異常値のときは更新しない
      });
      await hc.startNotifications();
      setBle(true,'接続中: '+(dev.name||'PullCompass'));
    }catch(e){ setBle(false,'接続失敗: '+e.message); }
  };

  $('btnSetTarget').onclick = () => {
    const la=parseFloat($('targetLat').value), ln=parseFloat($('targetLng').value);
    if(isNaN(la)||isNaN(ln)){ alert('緯度経度を入力してください'); return; }
    tLat=la; tLng=ln;
  };
  $('btnUseCurrent').onclick = () => {
    if(selfLat==null){ alert('先に位置情報を開始してください'); return; }
    $('targetLat').value=selfLat.toFixed(6); $('targetLng').value=selfLng.toFixed(6);
    tLat=selfLat; tLng=selfLng;
  };
  $('th').oninput = () => { $('thVal').textContent = $('th').value; };

  setInterval(update, 200);
})();
</script>
</body>
</html>

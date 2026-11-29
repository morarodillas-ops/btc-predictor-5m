index.html<!doctype html>
<html lang="es">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#101827">
<title>BTC Predictor 5m - Binance</title>
<style>
:root{color-scheme:dark;--bg:#0b1220;--panel:#151f30;--muted:#9aabc2;--line:#29364b;--green:#27c58b;--red:#ff6577;--yellow:#f3c969}
*{box-sizing:border-box}body{margin:0;background:linear-gradient(160deg,#101b2d,#080d17);font:16px system-ui,-apple-system,Segoe UI,sans-serif;color:#edf3fb;padding:20px}
main{max-width:620px;margin:auto}.top{display:flex;justify-content:space-between;align-items:center;gap:12px}h1{font-size:23px;margin:0}.muted{color:var(--muted);font-size:13px}
.panel{background:var(--panel);border:1px solid var(--line);border-radius:16px;padding:18px;margin-top:15px}
.price{font-size:32px;font-weight:750;margin:8px 0}.signal{text-align:center;padding:24px 12px}.signal strong{display:block;font-size:35px;margin:6px}.up{color:var(--green)}.down{color:var(--red)}.wait{color:var(--yellow)}
.grid{display:grid;grid-template-columns:repeat(2,1fr);gap:10px}.metric{background:#0e1726;padding:12px;border-radius:12px}.metric b{display:block;font-size:19px;margin-top:5px}
.status{display:inline-flex;align-items:center;gap:7px}.dot{width:9px;height:9px;border-radius:50%;background:var(--yellow)}.dot.on{background:var(--green)}.dot.off{background:var(--red)}
button{border:0;border-radius:10px;padding:12px 16px;background:#315eaa;color:white;font-weight:650;font-size:15px;width:100%;margin-top:14px}
.note{font-size:12px;line-height:1.55;color:var(--muted)}.bar{height:7px;border-radius:10px;background:#26344a;overflow:hidden;margin-top:8px}.bar span{display:block;height:100%;width:0;background:#7e9bd1}
</style>
</head>
<body><main>
<div class="top"><div><h1>BTC Predictor · 5 minutos</h1><div class="muted">BTC/USDT · datos públicos de Binance</div></div><div class="status muted"><i id="dot" class="dot"></i><span id="connection">Conectando…</span></div></div>
<section class="panel">
 <div class="muted">Precio BTC/USDT</div><div class="price" id="price">—</div>
 <div class="muted">Último dato: <span id="updated">—</span></div>
</section>
<section class="panel signal">
 <div class="muted">SEÑAL TÉCNICA PARA EL PRÓXIMO MOVIMIENTO DE 5 MIN</div>
 <strong id="signal" class="wait">ESPERAR</strong>
 <div id="reason" class="muted">Cargando velas e indicadores…</div>
 <div style="margin-top:15px">Fuerza de señales: <b id="strength">—</b></div><div class="bar"><span id="bar"></span></div>
</section>
<section class="panel">
 <div class="grid">
  <div class="metric"><span class="muted">RSI (7)</span><b id="rsi">—</b></div>
  <div class="metric"><span class="muted">EMA 9 / EMA 21</span><b id="ema">—</b></div>
  <div class="metric"><span class="muted">MACD</span><b id="macd">—</b></div>
  <div class="metric"><span class="muted">Volumen</span><b id="volume">—</b></div>
 </div>
 <button id="reconnect">Reconectar datos</button>
</section>
<section class="panel note">
<b>Importante:</b> esto es un indicador experimental, no una predicción garantizada ni una probabilidad real de acierto. La fuerza mostrada es una puntuación interna de reglas técnicas, no un porcentaje de éxito demostrado. No realiza operaciones ni necesita claves de Binance. Comprueba siempre la hora y que la conexión esté activa. Las señales pueden fallar, especialmente en movimientos rápidos.
</section>
<div class="muted" style="text-align:center;margin:16px">Actualiza con el flujo de mercado de Binance · Solo BTC</div>
</main>
<script>
const $=id=>document.getElementById(id);
let socket=null, candles=[], lastMessage=0, reconnectTimer=null;
const fmt=n=>Number(n).toLocaleString('en-US',{minimumFractionDigits:2,maximumFractionDigits:2});
function status(s,on){$('connection').textContent=s;$('dot').className='dot '+(on?'on':s==='Desconectado'?'off':'');}
function ema(values,p){let k=2/(p+1),v=values[0];for(let i=1;i<values.length;i++)v=values[i]*k+v*(1-k);return v;}
function rsi(values,p=7){if(values.length<=p)return 50;let g=0,l=0;for(let i=values.length-p;i<values.length;i++){let d=values[i]-values[i-1];if(d>0)g+=d;else l-=d;}if(l===0)return 100;return 100-100/(1+(g/p)/(l/p));}
function macd(values){if(values.length<30)return 0;return ema(values.slice(-40),12)-ema(values.slice(-40),26);}
function render(){
 if(!candles.length)return;
 const closes=candles.map(c=>c.close), last=candles[candles.length-1], e9=ema(closes.slice(-40),9),e21=ema(closes.slice(-60),21),rv=rsi(closes,7),m=macd(closes);
 const avgVol=candles.slice(-21,-1).reduce((a,c)=>a+c.volume,0)/20;
 const volRatio=avgVol?last.volume/avgVol:1;
 let score=0,parts=[];
 if(e9>e21){score++;parts.push('EMA alcista')}else{score--;parts.push('EMA bajista')}
 if(rv>55){score++;parts.push('RSI favorable al alza')}else if(rv<45){score--;parts.push('RSI favorable a la baja')}
 if(m>0){score++;parts.push('MACD positivo')}else{score--;parts.push('MACD negativo')}
 if(last.close>last.open){score+=.5;parts.push('vela verde')}else if(last.close<last.open){score-=.5;parts.push('vela roja')}
 let label='ESPERAR',cls='wait';
 if(score>=2){label='SUBIR';cls='up'}else if(score<=-2){label='BAJAR';cls='down'}
 const strength=Math.round(Math.min(90,Math.abs(score)/3.5*100));
 $('signal').textContent=label;$('signal').className=cls;
 $('reason').textContent=label==='ESPERAR'?'Señales mixtas o insuficientes. '+parts.join(' · '):parts.join(' · ');
 $('strength').textContent=strength+'/100 (fuerza técnica)';$('bar').style.width=strength+'%';
 $('rsi').textContent=rv.toFixed(1);$('ema').textContent=e9>e21?'9 por encima de 21':'9 por debajo de 21';$('macd').textContent=m.toFixed(2);
 $('volume').textContent=volRatio.toFixed(2)+'× promedio';
}
function addCandle(k){const c={time:k.t,open:+k.o,high:+k.h,low:+k.l,close:+k.c,volume:+k.v};const i=candles.findIndex(x=>x.time===c.time);if(i>=0)candles[i]=c;else{candles.push(c);candles.sort((a,b)=>a.time-b.time);if(candles.length>150)candles.shift();} $('price').textContent='$'+fmt(c.close);$('updated').textContent=new Date().toLocaleTimeString();render();}
async function loadHistory(){const res=await fetch('https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&limit=100',{cache:'no-store'});if(!res.ok)throw new Error('No se pudo cargar el historial');const rows=await res.json();candles=rows.map(k=>({time:k[0],open:+k[1],high:+k[2],low:+k[3],close:+k[4],volume:+k[5]}));render();}
function connect(){clearTimeout(reconnectTimer);if(socket)socket.close();status('Conectando…',false);socket=new WebSocket('wss://stream.binance.com:9443/ws/btcusdt@kline_5m');socket.onopen=()=>status('En vivo',true);socket.onmessage=e=>{lastMessage=Date.now();const d=JSON.parse(e.data);if(d.k){addCandle(d.k);status('En vivo',true);}};socket.onerror=()=>status('Problema de conexión',false);socket.onclose=()=>{status('Desconectado',false);reconnectTimer=setTimeout(connect,4000);};}
async function start(){try{await loadHistory();connect();}catch(e){status('Error al cargar',false);$('reason').textContent='No se pudo obtener el precio. Revisa tu conexión o pulsa Reconectar.';}}
$('reconnect').onclick=()=>{if(socket)socket.close();start();};
start();
setInterval(()=>{if(lastMessage&&Date.now()-lastMessage>20000)status('Datos retrasados',false);},5000);
</script></body></html>

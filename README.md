<!DOCTYPE html>
<html lang="bn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>JAVED AI</title>
<style>
* {box-sizing:border-box}
body {
 margin:0;
 background:#050b18;
 color:#fff;
 font-family:Arial,sans-serif;
 text-align:center;
 padding:25px 15px;
}
h1 {
 color:#00d9ff;
 letter-spacing:4px;
 text-shadow:0 0 15px #00d9ff;
}
.orb {
 width:190px;height:190px;
 border:3px solid #00d9ff;
 border-radius:50%;
 margin:55px auto 25px;
 display:grid;place-items:center;
 box-shadow:0 0 25px #00bfff,
 inset 0 0 25px #00bfff;
 animation:pulse 2s infinite;
}
.orb span {font-size:65px;color:#00d9ff}
@keyframes pulse {
 50% {box-shadow:0 0 45px #00d9ff,
 inset 0 0 40px #00bfff}
}
button {
 background:#00cfff;color:#00101c;
 border:0;border-radius:30px;
 padding:15px 28px;font-size:17px;
 margin:8px;font-weight:bold;
}
#reply {
 margin:30px auto;padding:18px;
 border:1px solid #087b9d;
 border-radius:12px;
 min-height:65px;
 line-height:1.6;
}
small {color:#8cb7c9}
</style>
</head>
<body>
<h1>JAVED AI</h1>
<small>YOUR PERSONAL VOICE ASSISTANT</small>

<div class="orb"><span>AI</span></div>

<p id="status">SYSTEM ONLINE</p>

<button onclick="listen()">🎤 কথা বলুন</button>
<button onclick="speak('আসসালামু আলাইকুম। আমি জাভেদ এ আই।')">
🔊 Voice Test
</button>

<div id="reply">আমি আপনার নির্দেশের অপেক্ষায় আছি।</div>

<script>
function speak(text) {
 const msg = new SpeechSynthesisUtterance(text);
 msg.lang = "bn-BD";
 speechSynthesis.speak(msg);
 document.getElementById("reply").innerText=text;
}

function listen() {
 const SR = window.SpeechRecognition ||
            window.webkitSpeechRecognition;

 if (!SR) {
  alert("এই ব্রাউজারে Voice Recognition নেই।");
  return;
 }

 const rec = new SR();
 rec.lang = "bn-BD";
 rec.onstart = () => {
  document.getElementById("status").innerText="LISTENING...";
 };
 rec.onresult = (event) => {
  const text=event.results[0][0].transcript;
  document.getElementById("reply").innerText="আপনি বলেছেন: "+text;
  speak("আপনি বলেছেন "+text);
 };
 rec.onerror = () => {
  document.getElementById("status").innerText="VOICE ERROR";
 };
 rec.onend = () => {
  document.getElementById("status").innerText="SYSTEM ONLINE";
 };
 rec.start();
}
</script>
</body>
</html>

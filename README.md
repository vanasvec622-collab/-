<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<title>KS-банк — Ksayvor Chat</title>
<style>
  :root {
    --cell-size: 24px;
    --green: #00ff00;
    --black: #000;
  }
  body {
    margin: 0; font-family: Arial, sans-serif; background:#111; color:#fff;
    display:flex; justify-content:center; align-items:center; min-height:100vh;
  }
  .page { display:flex; gap:30px; max-width:1200px; width:95%; padding:20px; box-sizing:border-box; }
  .card {
    flex-shrink:0; position:relative; width:320px; height:200px;
    background:repeating-conic-gradient(from 0deg at 50% 50%, var(--green) 0% 25%, var(--black) 0% 50%);
    border-radius:16px; overflow:hidden; box-shadow:0 8px 24px rgba(0,255,0,0.3);
    padding:20px; box-sizing:border-box;
  }
  .card-header { display:flex; justify-content:space-between; align-items:center; }
  .logo { font-weight:bold; font-size:20px; letter-spacing:1px; }
  .chip { width:70px; height:48px; background:#d4af37; border-radius:6px; margin-top:10px; }
  .number { font-family:"Courier New", monospace; font-size:20px; letter-spacing:6px; margin:20px 0; text-shadow:0 0 6px #0f0; }
  .name { font-size:18px; text-transform:uppercase; letter-spacing:1px; }
  .chat {
    flex:1; display:flex; flex-direction:column; background:#1a1a1a; border-radius:16px; overflow:hidden;
    max-height:600px; min-height:400px;
  }
  .messages { flex:1; padding:16px; overflow-y:auto; display:flex; flex-direction:column; gap:10px; }
  .msg { max-width:70%; padding:10px 14px; border-radius:18px; line-height:1.4; }
  .msg.user { align-self:flex-end; background:#00ff00; color:#000; }
  .msg.bot { align-self:flex-start; background:#222; color:#ddd; }
  .input-area { display:flex; padding:12px; border-top:1px solid #333; gap:8px; }
  .input-area input {
    flex:1; padding:10px; border:none; border-radius:20px; background:#222; color:#fff;
  }
  .input-area button {
    padding:0 18px; border:none; border-radius:20px; background:#00ff00; color:#000; font-weight:bold; cursor:pointer;
  }
</style>
</head>
<body>
<div class="page">
  <!-- Банковская карта -->
  <div class="card">
    <div class="card-header">
      <div class="logo">KS-банк</div>
      <div style="font-size:24px;">📡</div>
    </div>
    <div class="chip"></div>
    <div class="number">8888 8888 8888 8888</div>
    <div class="name">Ksayvor</div>
    <div style="position:absolute; bottom:20px; right:20px; font-size:12px; opacity:0.8;">1 Ksayvor = 5 ₽</div>
  </div>

  <!-- Чат -->
  <div class="chat">
    <div class="messages" id="messages">
      <div class="msg bot">Привет! Это чат KS-банка. Баланс: 0 Ksayvor (0 ₽). Пиши сообщения.</div>
    </div>
    <div class="input-area">
      <input type="text" id="msgInput" placeholder="Напиши сообщение...">
      <button onclick="sendMessage()">Отправить</button>
    </div>
  </div>
</div>

<script>
const messagesEl = document.getElementById('messages');
const input = document.getElementById('msgInput');
let balanceCoins = 0;
let balanceRub = 0;

function addMessage(text, fromUser){
  const div = document.createElement('div');
  div.className = 'msg ' + (fromUser ? 'user' : 'bot');
  div.textContent = text;
  messagesEl.appendChild(div);
  messagesEl.scrollTop = messagesEl.scrollHeight;
}

function sendMessage(){
  const text = input.value.trim();
  if(!text) return;
  addMessage(text, true);
  input.value = '';
  
  // Простые команды
  if(text.toLowerCase() === 'баланс'){
    addMessage(`Твой баланс: ${balanceCoins} Ksayvor (${balanceRub} ₽)`, false);
  } else if(text.toLowerCase().startsWith('пополнить')){
    const n = parseInt(text.replace(/[^\d]/g,''));
    if(n > 0){
      balanceCoins += n;
      balanceRub = balanceCoins * 5;
      addMessage(`Пополнено на ${n} монет. Теперь: ${balanceCoins} Ksayvor (${balanceRub} ₽)`, false);
    } else {
      addMessage('Укажи число монет после слова пополнить.', false);
    }
  } else {
    addMessage('Команда не распознана. Попробуй: баланс, пополнить 10', false);
  }
}

input.addEventListener('keydown', e => { if(e.key==='Enter') sendMessage(); });
</script>
</body>
</html>

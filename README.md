DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Talk9</title>

<style>
:root{
  --roxo:#4b2cff;
  --azul:#00b3ff;
  --fundo:#f4f6fb;
  --cinza:#e5e7eb;
  --texto:#1f2933;
}
*{box-sizing:border-box}
body{
  margin:0;
  font-family:system-ui, Arial;
  background:var(--fundo);
}
.app{
  max-width:480px;
  margin:auto;
  min-height:100vh;
  background:var(--fundo);
}
.header{
  background:linear-gradient(135deg,var(--roxo),var(--azul));
  color:#fff;
  padding:14px;
  text-align:center;
  font-size:18px;
  font-weight:600;
}
.screen{display:none;height:calc(100vh - 56px)}
.screen.active{display:block}
.login{
  padding:30px;
}
.login input{
  width:100%;
  padding:14px;
  font-size:16px;
  margin-bottom:14px;
  border-radius:14px;
  border:1px solid #ccc;
}
.login button{
  width:100%;
  padding:14px;
  border:none;
  border-radius:14px;
  background:linear-gradient(135deg,var(--roxo),var(--azul));
  color:#fff;
  font-size:16px;
}
.chat-list{padding:12px}
.chat-item{
  background:#fff;
  border-radius:16px;
  padding:14px;
  display:flex;
  align-items:center;
  margin-bottom:12px;
  box-shadow:0 6px 18px rgba(0,0,0,.06);
  cursor:pointer;
}
.avatar{
  width:48px;
  height:48px;
  border-radius:50%;
  background:linear-gradient(135deg,var(--roxo),var(--azul));
  margin-right:12px;
}
.chat-info strong{display:block}
.chat-info span{font-size:13px;color:#666}
.messages{
  padding:12px;
  height:calc(100% - 64px);
  overflow-y:auto;
}
.msg{
  max-width:75%;
  padding:12px 14px;
  border-radius:16px;
  margin-bottom:10px;
}
.me{
  background:linear-gradient(135deg,var(--roxo),var(--azul));
  color:#fff;
  margin-left:auto;
}
.other{background:var(--cinza)}
.input-box{
  display:flex;
  padding:10px;
  background:#fff;
  border-top:1px solid #ddd;
}
.input-box input{
  flex:1;
  border:none;
  outline:none;
  font-size:16px;
}
.input-box button{
  background:linear-gradient(135deg,var(--roxo),var(--azul));
  color:#fff;
  border:none;
  padding:10px 18px;
  border-radius:14px;
}
@media(min-width:768px){
  .app{
    margin-top:30px;
    border-radius:18px;
    box-shadow:0 10px 40px rgba(0,0,0,.1);
  }
}
</style>
</head>

<body>
<div class="app">
  <div class="header">Talk9</div>

  <!-- LOGIN -->
  <div id="login" class="screen login">
    <input id="nome" placeholder="Seu nome">
    <button onclick="entrar()">Entrar</button>
  </div>

  <!-- CONVERSAS -->
  <div id="conversas" class="screen">
    <div class="chat-list">
      <div class="chat-item" onclick="abrirChat('geral')">
        <div class="avatar"></div>
        <div class="chat-info">
          <strong>Chat Geral</strong>
          <span>Conversa pública</span>
        </div>
      </div>
    </div>
  </div>

  <!-- CHAT -->
  <div id="chat" class="screen">
    <div class="messages" id="msgs"></div>
    <div class="input-box">
      <input id="texto" placeholder="Mensagem">
      <button onclick="enviar()">➤</button>
    </div>
  </div>
</div>

<!-- FIREBASE -->
<script type="module">
import { initializeApp } from "https://www.gstatic.com/firebasejs/10.12.0/firebase-app.js";
import { getAuth, signInAnonymously } from "https://www.gstatic.com/firebasejs/10.12.0/firebase-auth.js";
import { getFirestore, collection, addDoc, onSnapshot, query, orderBy } from "https://www.gstatic.com/firebasejs/10.12.0/firebase-firestore.js";

const firebaseConfig = {
  apiKey: "AIzaSyCTP7nmgdDssb1sS1--aczWyJHM-LZxfLM",
  authDomain: "talk9-875b0.firebaseapp.com",
  projectId: "talk9-875b0",
  storageBucket: "talk9-875b0.firebasestorage.app",
  messagingSenderId: "775406586129",
  appId: "1:775406586129:web:d8572ea1b39a4fef2ee4b0"
};

const app = initializeApp(firebaseConfig);
const auth = getAuth(app);
const db = getFirestore(app);

const login = document.getElementById("login");
const conversas = document.getElementById("conversas");
const chat = document.getElementById("chat");
const msgs = document.getElementById("msgs");

let usuario = "";
let salaAtual = "";

window.entrar = async () => {
  usuario = document.getElementById("nome").value;
  if(!usuario) return alert("Digite um nome");

  localStorage.setItem("usuario", usuario);
  await signInAnonymously(auth);

  login.classList.remove("active");
  conversas.classList.add("active");
};

window.abrirChat = (sala) => {
  salaAtual = sala;
  conversas.classList.remove("active");
  chat.classList.add("active");
  carregarMensagens();
};

window.enviar = async () => {
  const texto = document.getElementById("texto");
  if(!texto.value) return;

  await addDoc(collection(db, "salas", salaAtual, "mensagens"), {
    user: usuario,
    texto: texto.value,
    time: Date.now()
  });

  texto.value = "";
};

function carregarMensagens(){
  msgs.innerHTML = "";
  const q = query(
    collection(db, "salas", salaAtual, "mensagens"),
    orderBy("time")
  );

  onSnapshot(q, snap => {
    msgs.innerHTML = "";
    snap.forEach(doc => {
      const m = doc.data();
      const div = document.createElement("div");
      div.className = "msg " + (m.user === usuario ? "me" : "other");
      div.innerText = m.user + ": " + m.texto;
      msgs.appendChild(div);
    });
  });
}

if(localStorage.getItem("usuario")){
  usuario = localStorage.getItem("usuario");
  login.classList.remove("active");
  conversas.classList.add("active");
}else{
  login.classList.add("active");
}
</script>
</body>
</html>

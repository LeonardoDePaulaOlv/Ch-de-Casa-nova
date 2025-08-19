<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <title>Lista de Presentes</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f7f7f7;
      padding: 20px;
      text-align: center;
    }
    h1 {
      color: #333;
    }
    ul {
      list-style: none;
      padding: 0;
      max-width: 400px;
      margin: 20px auto;
    }
    li {
      background: #fff;
      margin: 8px 0;
      padding: 12px;
      border-radius: 8px;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
      cursor: pointer;
      transition: 0.2s;
    }
    li:hover {
      background: #e6ffe6;
    }
    input, button {
      padding: 10px;
      margin: 5px;
      border: 1px solid #ccc;
      border-radius: 6px;
    }
    button {
      cursor: pointer;
      background: #28a745;
      color: white;
      border: none;
    }
    button:hover {
      background: #218838;
    }
  </style>
</head>
<body>
  <h1>🎁 Lista de Presentes 🎁</h1>
  <p>Clique em um presente para escolher. Ele vai sumir da lista.</p>

  <ul id="gift-list"></ul>

  <h3>Adicionar presente</h3>
  <input type="text" id="newGift" placeholder="Nome do presente">
  <button onclick="addGift()">Adicionar</button>

  <script type="module">
    // Importando SDK do Firebase
    import { initializeApp } from "https://www.gstatic.com/firebasejs/9.22.2/firebase-app.js";
    import { getDatabase, ref, onValue, set, remove } from "https://www.gstatic.com/firebasejs/9.22.2/firebase-database.js";

    // ⚠️ COLE SUAS CREDENCIAIS AQUI (do Firebase Console)
    const firebaseConfig = {
      apiKey: "SUA-API-KEY",
      authDomain: "SEU-PROJETO.firebaseapp.com",
      databaseURL: "https://SEU-PROJETO.firebaseio.com",
      projectId: "SEU-PROJETO",
      storageBucket: "SEU-PROJETO.appspot.com",
      messagingSenderId: "SENDER-ID",
      appId: "APP-ID"
    };

    // Inicializar Firebase
    const app = initializeApp(firebaseConfig);
    const db = getDatabase(app);

    // Referência da lista
    const giftsRef = ref(db, "presentes");

    // Renderiza lista
    function renderList(snapshot) {
      const container = document.getElementById("gift-list");
      container.innerHTML = "";
      snapshot.forEach(child => {
        const gift = child.key;
        const li = document.createElement("li");
        li.textContent = gift;
        li.onclick = () => {
          remove(ref(db, "presentes/" + gift)); // remove do banco
        };
        container.appendChild(li);
      });
    }

    // Escuta alterações em tempo real
    onValue(giftsRef, (snapshot) => {
      renderList(snapshot);
    });

    // Adicionar novo presente
    function addGift() {
      const input = document.getElementById("newGift");
      const gift = input.value.trim();
      if (gift) {
        set(ref(db, "presentes/" + gift), true);
        input.value = "";
      }
    }
    window.addGift = addGift;
  </script>
</body>
</html>

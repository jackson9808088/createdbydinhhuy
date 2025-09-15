<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <title>mc dang cap</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f2f2f2;
      margin: 0;
      padding: 0;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
    }
    #loginBox {
      background: white;
      padding: 20px;
      border-radius: 10px;
      box-shadow: 0px 4px 8px rgba(0,0,0,0.2);
      width: 300px;
      text-align: center;
    }
    input {
      width: 90%;
      padding: 8px;
      margin: 10px 0;
      border-radius: 5px;
      border: 1px solid #ccc;
    }
    button {
      padding: 8px 15px;
      border: none;
      background: green;
      color: white;
      border-radius: 5px;
      cursor: pointer;
    }
    #main {
      display: none;
      width: 100%;
      height: 100vh;
      justify-content: space-between;
      padding: 20px;
      box-sizing: border-box;
    }
    .card {
      background: white;
      padding: 15px;
      width: 200px;
      border-radius: 10px;
      box-shadow: 0px 4px 8px rgba(0,0,0,0.1);
      height: fit-content;
    }
    .field {
      margin: auto;
      width: 700px;
      height: 450px;
      background: green;
      position: relative;
      border: 5px solid white;
      border-radius: 5px;
      overflow: hidden;
    }
    .half-line {
      position: absolute;
      top: 0;
      left: 50%;
      width: 2px;
      height: 100%;
      background: white;
      transform: translateX(-50%);
    }
    .center-circle {
      width: 120px;
      height: 120px;
      border: 2px solid white;
      border-radius: 50%;
      position: absolute;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
    }
    .penalty-box {
      position: absolute;
      width: 160px;
      height: 250px;
      border: 2px solid white;
    }
    .penalty-box.left { left: 0; top: 100px; border-left: none; }
    .penalty-box.right { right: 0; top: 100px; border-right: none; }
    .player {
      position: absolute;
      border-radius: 50%;
      width: 50px;
      height: 50px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 11px;
      text-align: center;
      color: white;
      cursor: grab;
      user-select: none;
    }
    .red { background: red; }
    .blue { background: blue; }
    li {
      cursor: pointer;
      margin: 5px 0;
    }
  </style>
</head>
<body>

  <!-- Đăng nhập -->
  <div id="loginBox">
    <h2>Đăng nhập</h2>
    <input type="text" id="username" placeholder="Tên đăng nhập"><br>
    <input type="password" id="password" placeholder="Mật khẩu"><br>
    <button onclick="login()">Vào sân bóng</button>
  </div>

  <!-- Giao diện chính -->
  <div id="main">
    <div class="card">
      <h2>Đội Đỏ</h2>
      <ul id="playersRed"></ul>
    </div>

    <div class="field" id="footballField">
      <div class="half-line"></div>
      <div class="center-circle"></div>
      <div class="penalty-box left"></div>
      <div class="penalty-box right"></div>
    </div>

    <div class="card">
      <h2>Đội Xanh</h2>
      <ul id="playersBlue"></ul>
    </div>
  </div>

  <script>
    // Tài khoản mẫu
    const demoAccount = {user:"admin", pass:"mcdangcap"};

    function login() {
      let u = document.getElementById("username").value;
      let p = document.getElementById("password").value;
      if(u===demoAccount.user && p===demoAccount.pass) {
        document.getElementById("loginBox").style.display="none";
        document.getElementById("main").style.display="flex";
        loadData();
        showPlayers();
      } else {
        alert("Sai tài khoản hoặc mật khẩu!");
      }
    }

    // Danh sách cầu thủ
    let playersRed = ["GK","LB","CB1","CB2","RB","CDM","CM1","CM2","LW","ST","RW"];
    let playersBlue = ["GK","LB","CB1","CB2","RB","CDM","CM1","CM2","LW","ST","RW"];

    // Load dữ liệu từ localStorage
    let savedData = JSON.parse(localStorage.getItem("footballData")) || {positions:{}, names:{}};

    function saveData() {
      localStorage.setItem("footballData", JSON.stringify(savedData));
    }

    function renderField() {
      let field = document.getElementById("footballField");
      field.querySelectorAll(".player").forEach(p=>p.remove());

      function createPlayer(p,team,color,defaultX,defaultY) {
        let key = team+"_"+p;
        let pos = savedData.positions[key] || {x: defaultX, y: defaultY};
        let name = savedData.names[key] || p;

        let div = document.createElement("div");
        div.className = "player "+color;
        div.innerText = name;
        div.style.left = pos.x+"px";
        div.style.top = pos.y+"px";

        // Drag bằng chuột
        let offsetX, offsetY, dragging = false;
        div.addEventListener("mousedown", e=>{
          dragging = true;
          offsetX = e.offsetX;
          offsetY = e.offsetY;
          div.style.cursor = "grabbing";
        });
        document.addEventListener("mousemove", e=>{
          if(dragging){
            let rect = field.getBoundingClientRect();
            let x = e.clientX - rect.left - offsetX;
            let y = e.clientY - rect.top - offsetY;
            if(x<0) x=0;
            if(y<0) y=0;
            if(x>rect.width-50) x=rect.width-50;
            if(y>rect.height-50) y=rect.height-50;
            div.style.left = x+"px";
            div.style.top = y+"px";
          }
        });
        document.addEventListener("mouseup", ()=>{
          if(dragging){
            dragging=false;
            div.style.cursor = "grab";
            savedData.positions[key] = {x: parseInt(div.style.left), y: parseInt(div.style.top)};
            saveData();
          }
        });

        field.appendChild(div);
      }

      playersRed.forEach((p,i)=>createPlayer(p,"red","red",50+(i%4)*80, 50+Math.floor(i/4)*80));
      playersBlue.forEach((p,i)=>createPlayer(p,"blue","blue",400+(i%4)*80, 50+Math.floor(i/4)*80));
    }

    function showPlayers() {
      let redList = document.getElementById("playersRed");
      let blueList = document.getElementById("playersBlue");

      redList.innerHTML = "";
      blueList.innerHTML = "";

      playersRed.forEach(p=>{
        let key = "red_"+p;
        let name = savedData.names[key] || p;
        let li = document.createElement("li");
        li.innerText = name;
        li.onclick = ()=>renamePlayer(key);
        redList.appendChild(li);
      });

      playersBlue.forEach(p=>{
        let key = "blue_"+p;
        let name = savedData.names[key] || p;
        let li = document.createElement("li");
        li.innerText = name;
        li.onclick = ()=>renamePlayer(key);
        blueList.appendChild(li);
      });

      renderField();
    }

    function renamePlayer(key) {
      let newName = prompt("Nhập tên mới cho cầu thủ:", savedData.names[key] || key.split("_")[1]);
      if(newName && newName.trim()!=="") {
        savedData.names[key] = newName.trim();
        saveData();
        showPlayers();
      }
    }

    function loadData(){
      savedData = JSON.parse(localStorage.getItem("footballData")) || {positions:{}, names:{}};
    }
  </script>
</body>
</html>

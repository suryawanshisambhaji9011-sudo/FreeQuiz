# FreeQuiz
Nice
<!DOCTYPE html>
<html lang="mr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>FreeQuiz Marathi</title>
<style>
body{font-family:sans-serif;margin:0;background:#f2f2f2;}
header{background:#ff9800;color:#fff;padding:12px;text-align:center;}
.container{padding:15px;}
.card{background:#fff;padding:10px;margin-bottom:10px;border-radius:8px;}
button{padding:8px 12px;border:none;background:#2196f3;color:#fff;border-radius:5px;margin:3px 0;cursor:pointer;}
input,select{width:100%;padding:8px;margin:5px 0;}
iframe{width:100%;height:200px;border-radius:8px;}
.deleteBtn{background:#ff4d4d;color:white;padding:4px 8px;margin-left:5px;border-radius:4px;}
</style>
</head>
<body>

<header>
<h2>FreeQuiz Marathi</h2>
<p>Online Users: <span id="online">0</span></p>
</header>

<div class="container">

<!-- Video Advertisement -->
<div class="card">
<h4>Video Advertisement</h4>
<iframe id="videoFrame" src=""></iframe>
</div>

<!-- Quiz -->
<div class="card" id="quiz"></div>

<!-- Login -->
<div class="card">
<h3>Admin / Teacher Login</h3>
<select id="classSelect"></select>
<input id="userName" placeholder="तुमचं नाव टाका">
<input id="pass" placeholder="Password">
<button onclick="login()">Login</button>
</div>

<!-- Admin / Teacher Panel -->
<div class="card" id="panel" style="display:none">
<h3>Admin / Teacher Panel</h3>

<!-- Admin Video URL -->
<div id="videoAdmin" style="display:none">
<input id="videoUrl" placeholder="YouTube Video URL टाका (Admin)">
<button onclick="saveVideo()">Update Video</button>
<hr>
</div>

<!-- Question Add -->
<input id="q" placeholder="प्रश्न">
<input id="a" placeholder="उत्तर">
<button onclick="addQ()">प्रश्न Add करा</button>
<hr>

<h4>Class-wise Questions</h4>
<select id="manageClass" onchange="loadQList()"></select>
<div id="qList"></div>

<h4>Leaderboard</h4>
<div id="leaderboard"></div>
<button onclick="logout()">Logout</button>
</div>

</div>

<script type="module">
// 🔹 Firebase v9+ modular
import { initializeApp } from "https://www.gstatic.com/firebasejs/9.23.0/firebase-app.js";
import { getFirestore, collection, doc, setDoc, addDoc, getDocs, onSnapshot, query, where, deleteDoc } from "https://www.gstatic.com/firebasejs/9.23.0/firebase-firestore.js";
import { getAnalytics } from "https://www.gstatic.com/firebasejs/9.23.0/firebase-analytics.js";

// 🔹 Firebase config (तुझा project)
const firebaseConfig = {
  apiKey: "AIzaSyCsFnY5CfUllsSaHgwdgGXvPAE_UMaZutg",
  authDomain: "freequiz-bf0ee.firebaseapp.com",
  projectId: "freequiz-bf0ee",
  storageBucket: "freequiz-bf0ee.appspot.com",
  messagingSenderId: "416005344759",
  appId: "1:416005344759:web:3ba301840410c1373c32f2",
  measurementId: "G-6RZ7CTT26H"
};

const app = initializeApp(firebaseConfig);
const analytics = getAnalytics(app);
const db = getFirestore(app);

// 🔹 Setup Classes
for(let i=1;i<=12;i++){
 document.getElementById("classSelect").innerHTML+=`<option value="${i}">Class ${i}</option>`;
 document.getElementById("manageClass").innerHTML+=`<option value="${i}">Class ${i}</option>`;
}

// 🔹 Online Users
const userId = Date.now().toString();
addDoc(collection(db,"online"),{id:userId,time:Date.now()});
window.addEventListener("beforeunload", async ()=>{
 const onlineSnap = await getDocs(collection(db,"online"));
 onlineSnap.forEach(async d=>{
  if(d.data().id===userId) await deleteDoc(doc(db,"online",d.id));
 });
});
onSnapshot(collection(db,"online"), snap=>{
 document.getElementById("online").innerText = snap.size;
});

// 🔹 Load Video URL live
onSnapshot(doc(db,"settings","video"), snap=>{
 if(snap.exists()) document.getElementById("videoFrame").src = snap.data().url;
});

// 🔹 Global
let isAdmin = false;
let currentClass = 1;
let userName = "";

// 🔹 Login
window.login = async function(){
 userName = document.getElementById("userName").value.trim();
 currentClass = document.getElementById("classSelect").value;
 const pass = document.getElementById("pass").value;
 if(!userName){alert("नाव टाका"); return;}
 if(pass==="Htshp@1720"){isAdmin=true; document.getElementById("videoAdmin").style.display="block";}
 else if(pass==="Teacher@123"){isAdmin=false; document.getElementById("videoAdmin").style.display="none";}
 else{alert("चुकीचा Password"); return;}
 document.getElementById("panel").style.display="block";
 loadQList();
 loadLeaderboard();
 loadQuiz(currentClass);
};

// 🔹 Save Video
window.saveVideo = async function(){
 if(!isAdmin){alert("फक्त Admin"); return;}
 const url = document.getElementById("videoUrl").value;
 const id = url.split("v=")[1];
 if(!id){alert("चुकीचा URL"); return;}
 const embed = "https://www.youtube.com/embed/"+id+"?autoplay=0&loop=1&playlist="+id;
 await setDoc(doc(db,"settings","video"),{url:embed});
 alert("Video Update झाला");
};

// 🔹 Add Question
window.addQ = async function(){
 const qText = document.getElementById("q").value;
 const ans = document.getElementById("a").value;
 await addDoc(collection(db,"questions"),{q:qText,a:ans,qClass:currentClass,user:userName});
 document.getElementById("q").value=""; document.getElementById("a").value="";
};

// 🔹 Load Questions List
window.loadQList = function(){
 const c = document.getElementById("manageClass").value;
 currentClass = c;
 const qRef = collection(db,"questions");
 const qQuery = query(qRef, where("qClass","==",c));
 onSnapshot(qQuery, snap=>{
  let html="";
  snap.forEach(d=>{
   html+=`<div class="card"><b>${d.data().q}</b> - <b>उत्तर:</b> ${d.data().a}`;
   html+=`<button class="deleteBtn" onclick="deleteQ('${d.id}')">Delete</button>`;
   html+="</div>";
  });
  document.getElementById("qList").innerHTML=html;
 });
};

// 🔹 Delete Question
window.deleteQ = async function(id){
 if(!confirm("Delete करायचं?")) return;
 await deleteDoc(doc(db,"questions",id));
};

// 🔹 Load Quiz
window.loadQuiz = function(c){
 const qRef = collection(db,"questions");
 const qQuery = query(qRef, where("qClass","==",c));
 onSnapshot(qQuery, snap=>{
  let html="";
  snap.forEach(d=>{
   html+=`<div class="card"><b>${d.data().q}</b></div>`;
  });
  document.getElementById("quiz").innerHTML=html;
 });
};

// 🔹 Leaderboard
window.loadLeaderboard = async function(){
 const res = await getDocs(collection(db,"results"));
 let html="";
 res.forEach(d=>{
  html+=`<div class="card">${d.data().name} (Class ${d.data().class}) - ${d.data().score}</div>`;
 });
 document.getElementById("leaderboard").innerHTML=html;
};

// 🔹 Logout
window.logout = function(){location.reload();};

</script>

</body>
</html>

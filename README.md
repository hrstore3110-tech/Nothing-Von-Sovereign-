# Nothing-Von-Sovereign-
Hi all thanks for support ya
setTimeout(()=>{
  document.getElementById("loading").style.display="none";
  document.getElementById("page1").classList.add("active");
  typeText();
},3000);

let text="Selamat datang ke Secret Group 4444";
let i=0;

function typeText(){
  if(i<text.length){
    document.getElementById("typing").innerHTML += text.charAt(i);
    i++;
    setTimeout(typeText,50);
  }
}

function next(page){
  document.querySelectorAll(".page").forEach(p=>p.classList.remove("active"));
  document.getElementById("page"+page).classList.add("active");
}

function buatKad(){
  document.getElementById("cNama").innerText=document.getElementById("nama").value;
  document.getElementById("cTempat").innerText=document.getElementById("tempat").value;
  document.getElementById("cUmur").innerText=document.getElementById("umur").value;
  document.getElementById("cGender").innerText=document.getElementById("gender").value;

  document.getElementById("id").innerText=Math.floor(Math.random()*99999);

  next(3);
}

function join(){
  window.location.href="https://t.me/yourgroup";
}

function screenshot(){
  alert("Gunakan screen capture telefon 👍");
}
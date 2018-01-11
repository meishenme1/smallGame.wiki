<!DOCTYPE html>
<html>
  <head>
   <link rel="stylesheet" href="gallery-start/style.css " type="text/css"/>
  </head>
  <body>
<h1>Image gallery example</h1>

    <div class="full-img">
      <img class="displayed-img" src="gallery-start/images/pic1.jpg">
      <div class="overlay"></div>
      <button class="dark">Darken</button>
    </div>

    <div class="thumb-bar">


    </div>
    <script>
var  displayedImg = document.querySelector(".displayed-img");
var  overlay = document.querySelector(".overlay");
var  dark = document.querySelector(".dark");
var  thumb = document.querySelector(".thumb-bar");
var  btn = document.querySelector("button");
for (var i = 1; i < 6; i++) {
var xxx = "gallery-start/images/pic" + i +".jpg";
var  newImg = document.createElement("img");
newImg.setAttribute("src", xxx);
thumb.appendChild(newImg);
newImg.onclick = function() {
var newSrc = event.target.getAttribute("src");
changeImg(newSrc);};
}
function changeImg(newSrc) {
displayedImg.src = newSrc;
}
btn.onclick = function() {
var classValue = btn.getAttribute("class");
var newClass;
if (classValue === "dark") {
newClass = "light";
btn.textContent = "Lighten";
overlay.style.backgroundColor = "rgba(0,0,0,0.5)";
} else {
newClass = "dark";
btn.textContent = "Dark";
overlay.style.backgroundColor = "rgba(0,0,0,0)";
}
btn.setAttribute("class", newClass);
}
</script>
  </body>
</html>
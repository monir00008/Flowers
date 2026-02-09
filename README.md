<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Blossoming Flower</title>

<style>
body{
  background:#0b1025;
  display:flex;
  justify-content:center;
  align-items:center;
  height:100vh;
}

/* flower */
.flower{
  position:relative;
  width:120px;
  height:120px;
  animation:bloom 3s ease infinite alternate;
}

.petal{
  width:60px;
  height:60px;
  background:#7df9ff;
  position:absolute;
  border-radius:60px 60px 0 60px;
  transform-origin:bottom right;
}

.petal:nth-child(1){transform:rotate(0deg);}
.petal:nth-child(2){transform:rotate(90deg);}
.petal:nth-child(3){transform:rotate(180deg);}
.petal:nth-child(4){transform:rotate(270deg);}

.center{
  width:40px;
  height:40px;
  background:yellow;
  border-radius:50%;
  position:absolute;
  top:40px;
  left:40px;
}

@keyframes bloom{
  from{transform:scale(.3) rotate(0deg);}
  to{transform:scale(1.1) rotate(360deg);}
}
</style>
</head>

<body>

<div class="flower">
  <div class="petal"></div>
  <div class="petal"></div>
  <div class="petal"></div>
  <div class="petal"></div>
  <div class="center"></div>
</div>

</body>
</html># Flowers

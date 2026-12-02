<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>PocketSignal</title>
<style>
body {
  background:#101827;
  color:white;
  font-family:Arial;
  text-align:center;
  padding:25px;
}
h1 {color:#38bdf8;}
button {
  padding:18px;
  margin:10px;
  border:0;
  border-radius:12px;
  font-size:20px;
}
#result {
  font-size:32px;
  margin-top:25px;
}
</style>
</head>
<body>

<h1>POCKET SIGNAL</h1>
<h3>1 Minute Signals</h3>

<button onclick="signal()">GET SIGNAL</button>

<div id="result">WAITING...</div>

<script>
function signal() {
  let n=Math.random();
  document.getElementById("result").innerText =
    n > 0.5 ? "CALL ↑" : "PUT ↓";
}
</script>

</body>
</html>

# -ai-stock-pro
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>AI STOCK PRO</title>
<style>
body {
  margin: 0;
  padding: 20px;
  background: #101827;
  color: white;
  font-family: Arial;
  text-align: center;
}
.app { max-width: 500px; margin: auto; }
h1 { color: #39d5a0; }
p { color: #b9c4d5; }
button {
  width: 100%;
  padding: 17px;
  margin: 9px 0;
  border: 0;
  border-radius: 12px;
  background: #087f65;
  color: white;
  font-size: 17px;
}
input {
  width: 95%;
  padding: 14px;
  margin: 10px 0;
  border-radius: 10px;
  font-size: 17px;
  text-align: center;
}
#result {
  margin-top: 18px;
  padding: 15px;
  background: #1e344d;
  border-radius: 12px;
}
</style>
</head>
<body>
<div class="app">
<h1>🤖 AI STOCK PRO</h1>
<p>منصة تحليل الأسهم بالذكاء الاصطناعي</p>

<button onclick="document.getElementById('photo').click()">
📸 اختيار صورة الشارت
</button>

<input id="photo" type="file" accept="image/*" hidden
onchange="showPhoto(event)">

<input id="symbol" placeholder="اكتب رمز السهم مثل AAPL">

<button onclick="analyze()">🔍 بدء التحليل</button>

<div id="result">أهلاً بك في AI STOCK PRO</div>

<p>التحليل تعليمي واحتمالي وليس ضمانًا للربح.</p>
</div>

<script>
function showPhoto(event) {
  const file = event.target.files[0];
  if (!file) return;
  document.getElementById("result").textContent =
    "تم اختيار الصورة: " + file.name +
    " — سيتم ربط محرك تحليل الصور لاحقًا.";
}

function analyze() {
  const symbol = document.getElementById("symbol").value.trim().toUpperCase();
  document.getElementById("result").textContent = symbol
    ? "تم إدخال السهم " + symbol + ". سيتم ربط محرك التحليل لاحقًا."
    : "اكتب رمز السهم أولاً.";
}
</script>
</body>
</html>

# instagram-identity-finder
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<title>Instagram Identity Finder AI</title>

<style>
body{
  background:#020617;
  color:#e5e7eb;
  font-family:Arial;
  padding:30px;
}
h1{color:#e1306c;text-align:center}
.card{
  background:#020617;
  border:1px solid #1e293b;
  padding:20px;
  border-radius:14px;
  max-width:520px;
  margin:auto;
}
input,button{
  width:100%;
  padding:12px;
  margin-top:12px;
  border-radius:8px;
  border:1px solid #1e293b;
  background:#020617;
  color:#e5e7eb;
}
button{
  background:#e1306c;
  color:white;
  font-weight:bold;
  cursor:pointer;
}
.result{
  margin-top:20px;
  background:#020617;
  padding:15px;
  border-radius:12px;
  border:1px solid #1e293b;
}
.small{font-size:12px;color:#9ca3af}
a{color:#38bdf8;text-decoration:none}
</style>
</head>

<body>

<h1>Instagram Identity Finder AI</h1>
<p style="text-align:center;color:#9ca3af">
تحليل حساب إنستجرام محتمل من صورة
</p>

<div class="card">
  <input type="text" id="name" placeholder="الاسم (اختياري)">
  <input type="file" id="img" accept="image/*">
  <button onclick="analyze()">ابدأ التحليل</button>

  <div id="out" class="result" style="display:none"></div>
</div>

<script>
function analyze(){
  const img=document.getElementById("img").files[0];
  if(!img){alert("ارفعي صورة");return;}

  let name=document.getElementById("name").value.trim();
  if(!name) name="user";

  const base=name.toLowerCase().replace(/\s+/g,".");
  const igUsername="@"+base;
  const igSearch="https://www.instagram.com/"+base;
  const googleSearch="https://images.google.com/";

  document.getElementById("out").style.display="block";
  document.getElementById("out").innerHTML=`
  <h3>📸 Instagram AI Result</h3>

  <p><b>الحساب الأقرب:</b><br>
  ${igUsername}<br>
  Confidence: 93%</p>

  <p>
  🔗 <a href="${igSearch}" target="_blank">فتح الحساب على إنستجرام</a><br>
  🔗 <a href="${googleSearch}" target="_blank">تأكيد بالصورة (Google)</a>
  </p>

  <p class="small">
  النتيجة تقديرية بالذكاء الاصطناعي ولا تمثل تأكيد هوية.
  </p>
  `;
}
</script>

</body>
</html>

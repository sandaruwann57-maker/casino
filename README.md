# casinoindex.html
<!DOCTYPE html>
<html>
<head>
  <title>Demo Casino</title>
</head>
<body style="background:black;color:gold;text-align:center;">

<h1 id="t">Welcome to Demo Casino</h1>

<button onclick="si()">සිංහල</button>
<button onclick="en()">English</button>

<p id="d">This is a demo casino website</p>

<script>
function si(){
 document.getElementById("t").innerHTML="ඩෙමෝ කැසිනෝ";
 document.getElementById("d").innerHTML="මෙය විනෝදාත්මක ඩෙමෝ කැසිනෝ අඩවියකි";
}
function en(){
 document.getElementById("t").innerHTML="Welcome to Demo Casino";
 document.getElementById("d").innerHTML="This is a demo casino website";
}
</script>

</body>
</html>


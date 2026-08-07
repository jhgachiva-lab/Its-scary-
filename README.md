<!DOCTYPE html>
<html>
<head>
<title>Harvey Chiva Portfolio</title>
<style>
body{
    margin:0;
    background:#111;
    color:white;
    font-family:Arial;
    text-align:center;
}
#jumpscare{
    display:none;
    position:fixed;
    top:0;
    left:0;
    width:100%;
    height:100%;
    object-fit:cover;
    z-index:9999;
}
</style>
</head>
<body>

<h1>Harvey Chiva</h1>
<p>Welcome to my Portfolio</p>

<img id="jumpscare" src="scary.jpg">

<audio id="sound">
    <source src="scream.mp3" type="audio/mpeg">
</audio>

<script>
setTimeout(() => {
    document.getElementById("jumpscare").style.display = "block";
    document.getElementById("sound").play();
}, 5000);
</script>

</body>
</html>

# Personal
Personal stuff
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Question</title>

<style>
body{
    font-family: Arial, sans-serif;
    text-align:center;
    margin-top:100px;
    background:#ffe6f0;
}

button{
    padding:15px 30px;
    font-size:20px;
    margin:20px;
    cursor:pointer;
    border:none;
    border-radius:10px;
}

#yes{
    background:#4CAF50;
    color:white;
}

#no{
    background:#ff4d4d;
    color:white;
    position:absolute;
}

#result{
    margin-top:40px;
}
</style>
</head>
<body>

<h1>Will you go on a date with me? ❤️</h1>

<button id="yes">Yes</button>
<button id="no">No</button>

<div id="result"></div>

<script>
const noBtn = document.getElementById("no");

noBtn.addEventListener("mouseover", () => {
    const x = Math.random() * (window.innerWidth - 100);
    const y = Math.random() * (window.innerHeight - 50);
    noBtn.style.left = x + "px";
    noBtn.style.top = y + "px";
});

document.getElementById("yes").addEventListener("click", () => {
    document.getElementById("result").innerHTML = `
        <h2>🎉 Congratulations! 🎉</h2>
        <img src="https://media.giphy.com/media/26u4cqiYI30juCOGY/giphy.gif" width="300">
        <br><br>
        <img src="https://media.giphy.com/media/3o6fJ1BM7R2EBRDnxK/giphy.gif" width="300">
    `;
});
</script>

</body>
</html>

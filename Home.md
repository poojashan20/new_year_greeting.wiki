<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Happy New Year 2026</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<div class="card">
    <h1>🎉 Happy New Year 2026 🎉</h1>
    <p>May this year bring happiness, success,<br>
       health and lots of smiles 😊</p>
    <h3>✨ With Love,<br> Your Friend ✨</h3>
</div>

</body>
</html>


body {
    margin: 0;
    padding: 0;
    height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    background: linear-gradient(135deg, #ff9a9e, #fad0c4);
    font-family: 'Segoe UI', sans-serif;
}

.card {
    background: white;
    padding: 40px;
    border-radius: 20px;
    text-align: center;
    box-shadow: 0 10px 30px rgba(0,0,0,0.2);
    animation: pop 1.5s ease-in-out;
}

h1 {
    color: #ff4b2b;
    font-size: 36px;
}

p {
    font-size: 18px;
    color: #333;
}

h3 {
    margin-top: 20px;
    color: #555;
}

@keyframes pop {
    from {
        transform: scale(0.5);
        opacity: 0;
    }
    to {
        transform: scale(1);
        opacity: 1;
    }
}


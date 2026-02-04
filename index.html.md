<!DOCTYPE html>  
<html lang="en">  
<head>  
    <meta charset="UTF-8">  
    <meta name="viewport" content="width=device-width, initial-scale=1.0">  
    <title>For My Favorite Person</title>  
    <style>  
        body {  
            margin: 0;  
            padding: 20px;  
            font-family: 'Georgia', serif;  
            background-color: #fff0f3;  
            color: #444;  
            display: flex;  
            flex-direction: column;  
            align-items: center;  
        }  
  
        .container {  
            background: white;  
            padding: 2.5rem;  
            border-radius: 30px;  
            box-shadow: 0 15px 35px rgba(255, 77, 109, 0.15);  
            max-width: 600px;  
            width: 100%;  
            text-align: center;  
            border: 1px solid #ffccd5;  
        }  
  
        h1 { color: #ff4d6d; font-size: 2.2rem; }  
          
        .heart {  
            color: #ff4d6d;  
            font-size: 60px;  
            animation: beat 1.2s infinite;  
            margin-bottom: 10px;  
        }  
  
        @keyframes beat {  
            0%, 100% { transform: scale(1); }  
            50% { transform: scale(1.1); }  
        }  
  
        .poem-box {  
            font-style: italic;  
            background: #fff5f5;  
            padding: 20px;  
            border-left: 5px solid #ff4d6d;  
            margin: 20px 0;  
            line-height: 1.8;  
            color: #555;  
        }  
  
        .reasons-list {  
            text-align: left;  
            margin: 20px auto;  
            display: inline-block;  
        }  
  
        .reason-item {  
            background: #ffe5ec;  
            margin: 10px 0;  
            padding: 12px 20px;  
            border-radius: 50px;  
            display: flex;  
            align-items: center;  
            transition: 0.3s;  
        }  
  
        .reason-item:hover {  
            transform: scale(1.05);  
            background: #ffc2d1;  
        }  
  
        .reason-item span { margin-right: 15px; }  
  
        .btn {  
            background-color: #ff4d6d;  
            color: white;  
            padding: 15px 30px;  
            border: none;  
            border-radius: 50px;  
            font-size: 1.1rem;  
            cursor: pointer;  
            text-decoration: none;  
            display: inline-block;  
            margin-top: 30px;  
            font-weight: bold;  
        }  
    </style>  
</head>  
<body>  
  
    <div class="container">  
        <div class="heart">❤</div>  
        <h1>To My Favorite Person</h1>  
          
        <div class="poem-box">  
            In a world of noise and endless pace,<br>  
            I find my peace within your face.<br>  
            A steady hand, a heart so true,<br>  
            My favorite thing is simply... you.  
        </div>  
  
        <h3>Why I Love You</h3>  
          
        <div class="reasons-list">  
            <div class="reason-item"><span>🌟</span> Your laugh is my favorite soundtrack.</div>  
            <div class="reason-item"><span>✨</span> How you make even boring days feel like an adventure.</div>  
            <div class="reason-item"><span>☕</span> The way you know exactly how I like my coffee (and life).</div>  
            <div class="reason-item"><span>🛡️</span> You are my safest place and my biggest supporter.</div>  
            <div class="reason-item"><span>🌈</span> Because you're the first person I want to tell my news to.</div>  
        </div>  
  
        <br>  
        <button class="btn" onclick="alert('Happy Valentine\'s Day! You’re getting a big hug later!')">Click for a Virtual Hug</button>  
    </div>  
  
</body>  
</html>  

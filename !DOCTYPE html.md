<!DOCTYPE html>  
<html lang="en">  
<head>  
<meta charset="UTF-8">  
<title>Happy Birthday Surprise</title>  
<meta name="viewport" content="width=device-width, initial-scale=1">  
<link rel="stylesheet" href="style.css">  
</head>  
<body>  
  
<audio id="song" src="YOUR-SONG-LINK.mp3"></audio>  
  
<div class="container">  
    <h1 class="tap">Tap to Start 🎉</h1>  
    <button class="startBtn" onclick="startSurprise()">OPEN</button>  
</div>  
  
<div id="balloons" class="hide">  
    🎈🎈🎈🎈🎈🎈  
</div>  
  
<div id="cake" class="hide">  
    🎂    
</div>  
  
<div id="envelope" class="hide">  
    <div class="env" onclick="openLetter()">  
        ✉️ Tap to open the letter  
    </div>  
</div>  
  
<div id="letter" class="hide letterBox">  
    <h2>Happy Birthday My Love ❤️</h2>  
    <p>  
        Today is your day…    
        The day when the world unknowingly received its most beautiful soul.    
        And I received the reason to smile every day.    
        You are the softness in my storms,    
        the glow in my nights,    
        the peace inside my noise.    
        I wish I could hold you right now and tell you—    
        <br><br>  
        **You are the most precious part of me.**  
        <br><br>  
        Happy Birthday, Angel.    
        I love you more than words will ever say.  
    </p>  
</div>  
  
<script src="script.js"></script>  
</body>  
</html>  

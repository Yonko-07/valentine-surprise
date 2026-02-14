<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Whispers of the Heart</title>
    <style>
        body {
            font-family: 'Comic Sans MS', cursive, sans-serif; /* Fun, playful font for humor */
            background: linear-gradient(135deg, #ff9a9e, #fecfef, #a8edea); /* Soft, lovely gradient */
            color: #333;
            text-align: center;
            margin: 0;
            padding: 20px;
            overflow: hidden;
            position: relative;
            perspective: 1500px; /* Increased perspective for deeper 3D */
        }
        /* Floating hearts for lovely, funny effect with more 3D movement */
        .heart {
            position: absolute;
            color: #e91e63;
            font-size: 2em;
            animation: float3D 8s infinite ease-in-out;
            pointer-events: none;
            text-shadow: 0 0 10px rgba(233,30,99,0.5); /* Added glow for 3D depth */
        }
        .heart:nth-child(1) { left: 10%; animation-delay: 0s; }
        .heart:nth-child(2) { left: 20%; animation-delay: 1s; }
        .heart:nth-child(3) { left: 70%; animation-delay: 2s; }
        .heart:nth-child(4) { left: 80%; animation-delay: 3s; }
        .heart:nth-child(5) { left: 50%; animation-delay: 4s; }
        @keyframes float3D {
            0%, 100% { transform: translateY(0) translateZ(0) rotateY(0deg) rotateX(0deg); }
            25% { transform: translateY(-30px) translateZ(20px) rotateY(90deg) rotateX(10deg); }
            50% { transform: translateY(-20px) translateZ(40px) rotateY(180deg) rotateX(0deg); }
            75% { transform: translateY(-10px) translateZ(20px) rotateY(270deg) rotateX(-10deg); }
        }
        .container {
            max-width: 600px;
            margin: 0 auto;
            padding: 20px;
            background: rgba(255, 255, 255, 0.95);
            border-radius: 20px;
            box-shadow: 0 15px 40px rgba(0,0,0,0.3), 0 0 0 5px #ff69b4, inset 0 0 20px rgba(255,105,180,0.1); /* Enhanced 3D shadow, border, and inset glow */
            transform: perspective(1500px) rotateX(10deg) rotateY(-5deg) translateZ(50px); /* More pronounced 3D tilt and depth */
            transition: transform 0.5s ease;
        }
        .container:hover {
            transform: perspective(1500px) rotateX(0deg) rotateY(0deg) translateZ(0px); /* Smooth 3D hover correction */
        }
        h1 {
            font-size: 2.5em;
            color: #e91e63;
            animation: heartbeat3D 1.5s infinite, wiggle3D 2s infinite; /* Enhanced 3D heartbeat and wiggle */
            text-shadow: 3px 3px 6px rgba(0,0,0,0.4), 0 0 15px #e91e63; /* Deeper 3D text shadow and glow */
            transform: translateZ(20px); /* Added depth */
        }
        @keyframes heartbeat3D {
            0%, 100% { transform: scale(1) translateZ(20px); }
            50% { transform: scale(1.1) translateZ(30px); }
        }
        @keyframes wiggle3D {
            0%, 100% { transform: rotateY(0deg) translateZ(20px); }
            25% { transform: rotateY(-10deg) translateZ(25px); }
            75% { transform: rotateY(10deg) translateZ(25px); }
        }
        .message {
            font-size: 1.2em;
            margin: 20px 0;
            opacity: 0;
            transition: opacity 1s, transform 1s;
            transform: translateY(20px) translateZ(-10px) rotateX(15deg); /* Added 3D slide-in with rotation */
        }
        .reveal {
            opacity: 1;
            transform: translateY(0) translateZ(0) rotateX(0deg);
        }
        button {
            background: linear-gradient(45deg, #e91e63, #ff5722); /* Gradient for 3D feel */
            color: white;
            border: none;
            padding: 12px 24px;
            font-size: 1em;
            border-radius: 25px;
            cursor: pointer;
            margin: 10px;
            transition: all 0.4s ease;
            box-shadow: 0 8px 20px rgba(0,0,0,0.3), inset 0 2px 5px rgba(255,255,255,0.2); /* Enhanced 3D button shadow with inset */
            transform: translateY(0) translateZ(10px) rotateX(0deg);
        }
        button:hover {
            transform: translateY(-5px) translateZ(20px) rotateX(-10deg); /* More 3D lift and tilt */
            box-shadow: 0 12px 25px rgba(0,0,0,0.4), inset 0 3px 8px rgba(255,255,255,0.3);
        }
        button:active {
            transform: translateY(2px) translateZ(5px) rotateX(5deg); /* Pressed 3D effect */
        }
        .hidden {
            display: none;
        }
        .surprise {
            font-size: 1.5em;
            color: #ff5722;
            animation: fadeIn3D 2s, bounce3D 1s infinite alternate; /* Enhanced 3D fade and bounce */
            text-shadow: 2px 2px 4px rgba(0,0,0,0.3), 0 0 10px #ff5722; /* Added glow */
            transform: translateZ(15px);
        }
        @keyframes fadeIn3D {
            from { opacity: 0; transform: scale(0.8) translateZ(-10px) rotateY(20deg); }
            to { opacity: 1; transform: scale(1) translateZ(15px) rotateY(0deg); }
        }
        @keyframes bounce3D {
            from { transform: translateY(0) translateZ(15px); }
            to { transform: translateY(-15px) translateZ(20px); }
        }
        .image {
            max-width: 100%;
            height: auto;
            border-radius: 15px;
            margin: 20px 0;
            opacity: 0;
            transition: opacity 1.5s, transform 1.5s;
            transform: scale(0.9) rotateY(20deg) translateZ(-20px); /* More 3D scale, rotate, and depth */
            box-shadow: 0 10px 25px rgba(0,0,0,0.3), 0 0 15px rgba(233,30,99,0.2); /* Added glow */
        }
        .image.reveal {
            opacity: 1;
            transform: scale(1) rotateY(0deg) translateZ(0px);
        }
        .funny-note {
            font-size: 0.9em;
            color: #666;
            margin-top: 10px;
            animation: slideIn3D 1s;
            transform: translateZ(5px);
        }
        @keyframes slideIn3D {
            from { transform: translateX(-100%) translateZ(-10px) rotateY(30deg); opacity: 0; }
            to { transform: translateX(0) translateZ(5px) rotateY(0deg); opacity: 1; }
        }
    </style>
</head>
<body>
    <!-- Floating hearts for lovely ambiance -->
    <div class="heart">❤️</div>
    <div class="heart">💖</div>
    <div class="heart">😘</div>
    <div class="heart">💕</div>
    <div class="heart">🌹</div>

    <div class="container">
        <h1>Whispers of the Heart 💓</h1>
        <p class="message" id="msg1">Dear SOUMAYA ELAMIRI, Every beat of my heart whispers your name. You make my life brighter.</p>
        <button onclick="reveal(1)">Click to Continue (Don't be shy!)</button>
        
        <div id="part2" class="hidden">
            <p class="message" id="msg2">I’m so lucky to love you and even luckier that you love me back. ❤️ You’re always the one I want to text first, call first, and see first❤️</p>
            <p class="funny-note"> You’re not just my girl. You’re my peace, my comfort, and the person I want beside me through everything life brings.</p>
            <button onclick="reveal(2)">Reveal More (Brace yourself for cuteness!)</button>
        </div>
        
        <div id="part3" class="hidden">
            <p class="surprise">Happy Valentine’s Day my love ❤️ (Surprise! No actual surprises, just more love!)</p>
            <p class="message" id="msg3">Almost two years with you, and somehow my feelings are stronger than ever. You’ve become my favorite person, my safe place, and my greatest blessing. I’m still crazy about you. You’re still the one I want to text first, call first, and see first. Looks like you’re stuck with me for many more Valentine’s to come 😘❤️</p>
            <button onclick="finalReveal()">One Last Thing (It's a doozy!)</button>
        </div>
        
        <div id="final" class="hidden">
            <img class="image" id="img" src="your-photo.jpg" alt="A special memory"> <!-- https://drive.google.com/file/d/1aWBOI5LgLGOqSn1oTfP2Yl5GBK-Lth2s/view?usp=sharing -->
            <p class="message" id="msg4">Happy Valentine's Day! I love you more than words can fully explain. ❤️ </p>
            <p class="funny-note">Fun fact: My heart beats for you... literally! 💓</p>
            <audio id="audio" src="your-love-song.mp3" preload="auto"></audio> <!-- https://drive.google.com/file/d/1X6M2-6m_2IPnUS3nvCS7_xsS24nUJQjA/view?usp=drive_link -->
        </div>
    </div>

    <script>
        let step = 0;
        function reveal(num) {
            if (num === 1) {
                document.getElementById('msg1').classList.add('reveal');
                document.getElementById('part2').classList.remove('hidden');
            } else if (num === 2) {
                document.getElementById('msg2').classList.add('reveal');
                document.getElementById('part3').classList.remove('hidden');
            }
        }
        function finalReveal() {
            document.getElementById('msg3').classList.add('reveal');
            document.getElementById('final').classList.remove('hidden');
            document.getElementById('img').classList.add('reveal');
            document.getElementById('audio').play(); // Plays if audio is added
        }
    </script>
</body>
</html>

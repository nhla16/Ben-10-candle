<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Ben 10 Omnitrix Candle</title>
    <style>
        body {
            margin: 0;
            padding: 0;
            min-height: 100vh;
            background: linear-gradient(135deg, #0a0a0a 0%, #1a1a2e 50%, #16213e 100%);
            display: flex;
            justify-content: center;
            align-items: center;
            font-family: 'Arial', sans-serif;
            overflow: hidden;
        }

        .candle-container {
            position: relative;
            display: flex;
            flex-direction: column;
            align-items: center;
            animation: glow 3s ease-in-out infinite alternate;
        }

        .flame {
            width: 30px;
            height: 40px;
            background: radial-gradient(circle, #00ff41 10%, #00cc33 40%, #ff6b00 70%, #ff0000 90%);
            border-radius: 50% 50% 50% 50% / 60% 60% 40% 40%;
            position: relative;
            margin-bottom: 5px;
            animation: flicker 0.5s ease-in-out infinite alternate;
            box-shadow: 0 0 20px #00ff41, 0 0 40px #00cc33, 0 0 60px #00ff41;
            z-index: 10;
        }

        .flame::before {
            content: '';
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 15px;
            height: 25px;
            background: radial-gradient(circle, #00ff88 20%, transparent 70%);
            border-radius: 50%;
            animation: innerFlicker 0.3s ease-in-out infinite alternate;
        }

        .wick {
            width: 3px;
            height: 8px;
            background: #2a2a2a;
            margin-bottom: 2px;
            border-radius: 1px;
        }

        .candle-body {
            width: 80px;
            height: 120px;
            background: linear-gradient(180deg, #00ff41 0%, #00cc33 30%, #009926 70%, #00661a 100%);
            border-radius: 8px 8px 15px 15px;
            position: relative;
            box-shadow: inset 0 0 20px rgba(0, 0, 0, 0.3), 0 10px 30px rgba(0, 255, 65, 0.3);
            overflow: hidden;
        }

        .omnitrix-symbol {
            position: absolute;
            top: 20px;
            left: 50%;
            transform: translateX(-50%);
            width: 50px;
            height: 50px;
            background: radial-gradient(circle, #ffffff 30%, #00ff41 40%, #000000 70%);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 0 15px rgba(255, 255, 255, 0.5), inset 0 0 10px rgba(0, 0, 0, 0.3);
            animation: pulse 2s ease-in-out infinite;
        }

        .omnitrix-symbol::before {
            content: '';
            position: absolute;
            width: 30px;
            height: 30px;
            background: linear-gradient(45deg, #000000 25%, transparent 25%, transparent 75%, #000000 75%),
                        linear-gradient(45deg, #000000 25%, transparent 25%, transparent 75%, #000000 75%);
            background-size: 6px 6px;
            background-position: 0 0, 3px 3px;
            border-radius: 50%;
        }

        .alien-pattern {
            position: absolute;
            top: 80px;
            left: 10px;
            right: 10px;
            height: 30px;
            background: repeating-linear-gradient(
                45deg,
                rgba(0, 0, 0, 0.1) 0px,
                rgba(0, 0, 0, 0.1) 2px,
                transparent 2px,
                transparent 8px
            );
            border-radius: 3px;
        }

        .wax-drip {
            position: absolute;
            width: 8px;
            height: 25px;
            background: linear-gradient(180deg, rgba(0, 255, 65, 0.8) 0%, rgba(0, 204, 51, 0.6) 100%);
            border-radius: 0 0 50% 50%;
        }

        .wax-drip:nth-child(1) {
            left: 15px;
            top: 115px;
            animation: drip 4s ease-in-out infinite;
        }

        .wax-drip:nth-child(2) {
            right: 20px;
            top: 110px;
            width: 6px;
            height: 20px;
            animation: drip 5s ease-in-out infinite 1s;
        }

        .base {
            width: 100px;
            height: 15px;
            background: linear-gradient(180deg, #333333 0%, #1a1a1a 100%);
            border-radius: 8px;
            margin-top: 5px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.4);
        }

        .energy-ring {
            position: absolute;
            top: -20px;
            left: 50%;
            transform: translateX(-50%);
            width: 120px;
            height: 120px;
            border: 2px solid rgba(0, 255, 65, 0.3);
            border-radius: 50%;
            animation: rotate 8s linear infinite;
        }

        .energy-ring::before {
            content: '';
            position: absolute;
            top: -2px;
            left: -2px;
            width: 8px;
            height: 8px;
            background: #00ff41;
            border-radius: 50%;
            box-shadow: 0 0 10px #00ff41;
        }

        .title {
            position: absolute;
            bottom: -60px;
            color: #00ff41;
            font-size: 20px;
            font-weight: bold;
            text-shadow: 0 0 10px #00ff41;
            text-align: center;
            letter-spacing: 2px;
        }

        .switch-container {
            position: absolute;
            top: 20px;
            right: 20px;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .switch {
            position: relative;
            width: 60px;
            height: 30px;
            background: #333;
            border-radius: 15px;
            cursor: pointer;
            transition: background 0.3s ease;
        }

        .switch.on {
            background: #00ff41;
            box-shadow: 0 0 20px rgba(0, 255, 65, 0.5);
        }

        .switch-knob {
            position: absolute;
            top: 3px;
            left: 3px;
            width: 24px;
            height: 24px;
            background: white;
            border-radius: 50%;
            transition: transform 0.3s ease;
            box-shadow: 0 2px 5px rgba(0, 0, 0, 0.3);
        }

        .switch.on .switch-knob {
            transform: translateX(30px);
        }

        .switch-label {
            color: #00ff41;
            font-weight: bold;
            text-shadow: 0 0 10px #00ff41;
        }

        .candle-container.off .flame,
        .candle-container.off .wick {
            display: none;
        }

        .candle-container.off .energy-ring {
            opacity: 0.3;
            animation-play-state: paused;
        }

        .candle-container.off .omnitrix-symbol {
            animation: none;
            box-shadow: 0 0 5px rgba(255, 255, 255, 0.2), inset 0 0 10px rgba(0, 0, 0, 0.5);
        }

        .candle-container.off {
            animation: none;
            filter: brightness(0.5);
        }

        @keyframes flicker {
            0% {
                transform: scale(1) rotate(-1deg);
                filter: brightness(1);
            }
            25% {
                transform: scale(1.05) rotate(1deg);
                filter: brightness(1.1);
            }
            50% {
                transform: scale(0.98) rotate(-0.5deg);
                filter: brightness(0.95);
            }
            75% {
                transform: scale(1.02) rotate(0.5deg);
                filter: brightness(1.05);
            }
            100% {
                transform: scale(1) rotate(0deg);
                filter: brightness(1);
            }
        }

        @keyframes innerFlicker {
            0% { opacity: 0.8; transform: translate(-50%, -50%) scale(1); }
            100% { opacity: 1; transform: translate(-50%, -50%) scale(1.1); }
        }

        @keyframes pulse {
            0% { box-shadow: 0 0 15px rgba(255, 255, 255, 0.5), inset 0 0 10px rgba(0, 0, 0, 0.3); }
            50% { box-shadow: 0 0 25px rgba(0, 255, 65, 0.8), inset 0 0 15px rgba(0, 0, 0, 0.2); }
            100% { box-shadow: 0 0 15px rgba(255, 255, 255, 0.5), inset 0 0 10px rgba(0, 0, 0, 0.3); }
        }

        @keyframes glow {
            0% { filter: drop-shadow(0 0 20px rgba(0, 255, 65, 0.3)); }
            100% { filter: drop-shadow(0 0 40px rgba(0, 255, 65, 0.6)); }
        }

        @keyframes drip {
            0% { transform: translateY(0) scaleY(1); }
            50% { transform: translateY(2px) scaleY(1.1); }
            100% { transform: translateY(0) scaleY(1); }
        }

        @keyframes rotate {
            0% { transform: translateX(-50%) rotate(0deg); }
            100% { transform: translateX(-50%) rotate(360deg); }
        }

        .stars {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
        }

        .star {
            position: absolute;
            width: 2px;
            height: 2px;
            background: #ffffff;
            border-radius: 50%;
            animation: twinkle 3s ease-in-out infinite;
        }

        .star:nth-child(1) { top: 20%; left: 10%; animation-delay: 0s; }
        .star:nth-child(2) { top: 30%; left: 80%; animation-delay: 1s; }
        .star:nth-child(3) { top: 60%; left: 15%; animation-delay: 2s; }
        .star:nth-child(4) { top: 80%; left: 90%; animation-delay: 0.5s; }
        .star:nth-child(5) { top: 10%; left: 60%; animation-delay: 1.5s; }

        @keyframes twinkle {
            0%, 100% { opacity: 0.3; transform: scale(1); }
            50% { opacity: 1; transform: scale(1.5); }
        }
    </style>
</head>
<body>
    <div class="stars">
        <div class="star"></div>
        <div class="star"></div>
        <div class="star"></div>
        <div class="star"></div>
        <div class="star"></div>
    </div>

    <div class="switch-container">
        <span class="switch-label">POWER</span>
        <div class="switch on" onclick="toggleCandle()">
            <div class="switch-knob"></div>
        </div>
    </div>

    <div class="candle-container" id="candle">
        <div class="energy-ring"></div>
        
        <div class="flame"></div>
        <div class="wick"></div>
        
        <div class="candle-body">
            <div class="omnitrix-symbol"></div>
            <div class="alien-pattern"></div>
            <div class="wax-drip"></div>
            <div class="wax-drip"></div>
        </div>
        
        <div class="base"></div>
        <div class="title">DEATH NOTE</div>
    </div>

    <script>
        function toggleCandle() {
            const candle = document.getElementById('candle');
            const switchElement = document.querySelector('.switch');
            
            candle.classList.toggle('off');
            switchElement.classList.toggle('on');
        }
    </script>
</body>
</html>

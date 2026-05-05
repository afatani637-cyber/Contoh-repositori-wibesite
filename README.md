<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Radio Gela FM Player</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            background: linear-gradient(135deg, #000000 0%, #1a1a1a 50%, #000000 100%);
            color: #ffffff;
            font-family: 'Arial', sans-serif;
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            overflow: hidden;
        }

        .container {
            text-align: center;
            padding: 20px;
            max-width: 500px;
            width: 90%;
        }

        .logo {
            font-size: 3rem;
            font-weight: bold;
            background: linear-gradient(45deg, #ff6b6b, #4ecdc4, #45b7d1, #f9ca24);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            margin-bottom: 20px;
            text-shadow: 0 0 30px rgba(255, 107, 107, 0.5);
            animation: glow 2s ease-in-out infinite alternate;
        }

        @keyframes glow {
            from {
                filter: drop-shadow(0 0 20px #ff6b6b);
            }
            to {
                filter: drop-shadow(0 0 30px #4ecdc4);
            }
        }

        .radio-info {
            margin-bottom: 30px;
        }

        .station-name {
            font-size: 1.5rem;
            margin-bottom: 10px;
            opacity: 0.9;
        }

        .status {
            font-size: 0.9rem;
            color: #4ecdc4;
            margin-bottom: 20px;
        }

        .audio-player {
            background: rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(10px);
            border-radius: 20px;
            padding: 30px;
            border: 1px solid rgba(255, 255, 255, 0.1);
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.5);
            transition: all 0.3s ease;
        }

        .audio-player:hover {
            transform: translateY(-5px);
            box-shadow: 0 25px 50px rgba(0, 0, 0, 0.7);
        }

        #audio {
            width: 100%;
            margin-bottom: 20px;
            outline: none;
        }

        .controls {
            display: flex;
            gap: 15px;
            justify-content: center;
            align-items: center;
            flex-wrap: wrap;
        }

        .btn {
            background: linear-gradient(45deg, #ff6b6b, #4ecdc4);
            border: none;
            padding: 12px 24px;
            border-radius: 50px;
            color: white;
            font-size: 1rem;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 0 10px 20px rgba(255, 107, 107, 0.3);
        }

        .btn:hover {
            transform: scale(1.05);
            box-shadow: 0 15px 30px rgba(255, 107, 107, 0.5);
        }

        .btn:active {
            transform: scale(0.98);
        }

        .volume-control {
            display: flex;
            align-items: center;
            gap: 10px;
            margin-top: 15px;
        }

        .volume-control input {
            width: 100px;
            height: 6px;
            background: rgba(255, 255, 255, 0.2);
            border-radius: 3px;
            outline: none;
            -webkit-appearance: none;
        }

        .volume-control input::-webkit-slider-thumb {
            -webkit-appearance: none;
            width: 20px;
            height: 20px;
            background: #4ecdc4;
            border-radius: 50%;
            cursor: pointer;
            box-shadow: 0 0 10px rgba(78, 205, 196, 0.5);
        }

        .now-playing {
            margin-top: 20px;
            font-size: 0.8rem;
            opacity: 0.7;
            font-style: italic;
        }

        @media (max-width: 480px) {
            .logo {
                font-size: 2rem;
            }
            
            .audio-player {
                padding: 20px;
            }
            
            .controls {
                flex-direction: column;
            }
            
            .btn {
                width: 100%;
                max-width: 200px;
            }
        }

        /* Animasi visualizer sederhana */
        .visualizer {
            height: 4px;
            background: linear-gradient(90deg, #ff6b6b, #4ecdc4, #45b7d1);
            border-radius: 2px;
            margin: 10px 0;
            overflow: hidden;
            display: none;
        }

        .visualizer.active {
            display: block;
            animation: pulse 1s infinite;
        }

        @keyframes pulse {
            0%, 100% { width: 20%; opacity: 0.5; }
            50% { width: 100%; opacity: 1; }
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="logo">📻 GELA FM</div>
        
        <div class="radio-info">
            <div class="station-name">Gela FM Online</div>
            <div class="status" id="status">Klik Play untuk mendengarkan</div>
        </div>

        <div class="audio-player">
            <audio id="audio" preload="metadata">
                <!-- Stream akan dimuat via JavaScript -->
            </audio>
            
            <div class="visualizer" id="visualizer"></div>
            
            <div class="controls">
                <button class="btn" id="playBtn">▶️ PLAY</button>
                <button class="btn" id="stopBtn">⏹️ STOP</button>
            </div>
            
            <div class="volume-control">
                <span>🔊</span>
                <input type="range" id="volume" min="0" max="1" step="0.1" value="0.7">
                <span id="volumeValue">70%</span>
            </div>
            
            <div class="now-playing" id="nowPlaying">Loading...</div>
        </div>
    </div>

    <script>
        const audio = document.getElementById('audio');
        const playBtn = document.getElementById('playBtn');
        const stopBtn = document.getElementById('stopBtn');
        const status = document.getElementById('status');
        const visualizer = document.getElementById('visualizer');
        const volume = document.getElementById('volume');
        const volumeValue = document.getElementById('volumeValue');
        const nowPlaying = document.getElementById('nowPlaying');

        // URL stream radio Gela FM
        const streamUrl = 'https://galaufm.myradio.online.com/stream';

        // Set volume awal
        audio.volume = 0.7;

        // Event listener untuk volume
        volume.addEventListener('input', function() {
            audio.volume = this.value;
            volumeValue.textContent = Math.round(this.value * 100) + '%';
        });

        // Fungsi play
        playBtn.addEventListener('click', async function() {
           

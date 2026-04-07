<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>ナイトボーイズチャット</title>

<style>
body {
    background: #111;
    color: #fff;
    font-family: Arial;
    text-align: center;
}

h1 {
    color: #ff2a2a;
}

.stream-container {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 20px;
    padding: 20px;
}

.video-box {
    width: 300px;
    height: 220px;
    background: #000;
}

.controls {
    margin: 20px;
}

button {
    padding: 10px;
    margin: 5px;
    background: red;
    color: white;
    border: none;
}
</style>
</head>

<body>

<h1>ナイトボーイズチャット</h1>

<div class="controls">

<label>
<input type="radio" name="role" value="host" checked>
配信者
</label>

<label>
<input type="radio" name="role" value="audience">
視聴者
</label>

<br>

<input id="channel" placeholder="ルーム名" value="test123">

<br>

<button onclick="join()">参加</button>
<button onclick="leave()">退出</button>
<button onclick="toggleMic()">マイクON/OFF</button>
<button onclick="toggleCam()">カメラON/OFF</button>

<p id="status">未接続</p>

</div>

<div id="videos" class="stream-container"></div>

<script src="https://download.agora.io/sdk/release/AgoraRTC_N-4.17.2.js"></script>
<script src="streaming.js"></script>

</body>
</html>

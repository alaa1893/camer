# camer    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Live Camera & Record</title>
    <style>
        body {
            display: flex;
            justify-content: center;
            align-items: center;
            flex-direction: column;
            height: 100vh;
            background: #111;
            color: #fff;
        }
        video {
            border: 2px solid #fff;
            border-radius: 10px;
        }
        button {
            margin: 10px;
            padding: 10px 20px;
            font-size: 16px;
            cursor: pointer;
        }
    </style>
</head>
<body>
    <h1>الكاميرا + تسجيل الفيديو 🎥</h1>
    <video id="camera" width="640" height="480" autoplay></video>
    <div>
        <button onclick="startCamera()">تشغيل الكاميرا</button>
        <button onclick="startRecording()">بدء التسجيل ⏺️</button>
        <button onclick="stopRecording()">إيقاف التسجيل ⏹️</button>
    </div>

    <script>
        let mediaStream;
        let mediaRecorder;
        let recordedChunks = [];

        async function startCamera() {
            const video = document.getElementById('camera');
            try {
                mediaStream = await navigator.mediaDevices.getUserMedia({ video: true });
                video.srcObject = mediaStream;
            } catch (err) {
                alert('خطأ في الوصول للكاميرا 😢: ' + err.message);
            }
        }

        function startRecording() {
            recordedChunks = [];
            mediaRecorder = new MediaRecorder(mediaStream);
            mediaRecorder.ondataavailable = e => {
                if (e.data.size > 0) recordedChunks.push(e.data);
            };
            mediaRecorder.start();
            alert('تم بدء التسجيل 🎬');
        }

        function stopRecording() {
            mediaRecorder.stop();
            mediaRecorder.onstop = () => {
                const blob = new Blob(recordedChunks, { type: 'video/webm' });
                const url = URL.createObjectURL(blob);
                const a = document.createElement('a');
                a.href = url;
                a.download = 'video.webm';
                a.click();
                alert('تم حفظ الفيديو ✅');
            };
        }
    </script>
</body>
</html>

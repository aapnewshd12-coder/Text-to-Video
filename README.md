<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Create ultra-realistic text-to-video content easily with our AI Video Generator. Choose quality and generate 8K videos online.">
    <meta name="keywords" content="AI video generator, text to video, 8K video, ultra-realistic, online video generator">
    <meta name="author" content="Your Name">
    <title>AI Text to Video Generator</title>

    <!-- SEO Optimized canonical link -->
    <link rel="canonical" href="https://www.yourdomain.com/">

    <!-- Favicon -->
    <link rel="icon" href="favicon.ico" type="image/x-icon">

    <!-- Responsive CSS -->
    <style>
        * {
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background: #f4f4f4;
            color: #333;
        }

        header {
            background: #1e1e1e;
            color: #fff;
            padding: 20px 0;
            text-align: center;
        }

        main {
            padding: 20px;
            max-width: 1200px;
            margin: auto;
        }

        h1 {
            margin-bottom: 10px;
        }

        .form-container {
            background: #fff;
            padding: 20px;
            border-radius: 10px;
            box-shadow: 0 0 10px rgba(0,0,0,0.1);
            margin-bottom: 20px;
        }

        .form-group {
            margin-bottom: 15px;
        }

        label {
            display: block;
            margin-bottom: 5px;
            font-weight: bold;
        }

        textarea, select, input[type="text"], input[type="number"] {
            width: 100%;
            padding: 10px;
            border-radius: 5px;
            border: 1px solid #ccc;
        }

        button {
            background: #1e88e5;
            color: white;
            border: none;
            padding: 12px 20px;
            font-size: 16px;
            border-radius: 5px;
            cursor: pointer;
        }

        button:hover {
            background: #1565c0;
        }

        .video-output {
            margin-top: 20px;
            text-align: center;
        }

        /* Responsive Grid for Ads and Video */
        .grid-container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
        }

        .ad-space {
            background: #ececec;
            padding: 20px;
            text-align: center;
            border-radius: 10px;
        }

        @media screen and (max-width: 768px) {
            .grid-container {
                grid-template-columns: 1fr;
            }
        }

        footer {
            background: #1e1e1e;
            color: #fff;
            text-align: center;
            padding: 15px 0;
            margin-top: 30px;
        }
    </style>
</head>
<body>

<header>
    <h1>AI Text-to-Video Generator</h1>
    <p>Create professional ultra-realistic videos from text in seconds!</p>
</header>

<main>
    <div class="form-container">
        <div class="form-group">
            <label for="video-text">Enter Your Text/Prompt:</label>
            <textarea id="video-text" rows="5" placeholder="Type your video description here..."></textarea>
        </div>

        <div class="form-group">
            <label for="video-quality">Select Video Quality:</label>
            <select id="video-quality">
                <option value="720p">720p</option>
                <option value="1080p">1080p</option>
                <option value="4k">4K</option>
                <option value="8k">8K</option>
            </select>
        </div>

        <div class="form-group">
            <button id="generate-video">Generate Video</button>
        </div>
    </div>

    <!-- Ads + Video Output Grid -->
    <div class="grid-container">
        <div class="video-output" id="video-output">
            <p>Your generated video will appear here!</p>
        </div>

        <div class="ad-space">
            <!-- Google AdSense code -->
            <ins class="adsbygoogle"
                style="display:block"
                data-ad-client="ca-pub-YOUR_AD_CLIENT_ID"
                data-ad-slot="YOUR_AD_SLOT_ID"
                data-ad-format="auto"
                data-full-width-responsive="true"></ins>
        </div>
    </div>
</main>

<footer>
    <p>© 2025 Your Website Name | AI Video Generator</p>
</footer>

<!-- Google AdSense Script -->
<script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js"></script>
<script>
    (adsbygoogle = window.adsbygoogle || []).push({});
</script>

<!-- JavaScript for Dynamic Video Generation -->
<script>
    document.getElementById('generate-video').addEventListener('click', function() {
        const text = document.getElementById('video-text').value.trim();
        const quality = document.getElementById('video-quality').value;
        const output = document.getElementById('video-output');

        if(!text) {
            alert('Please enter your text or prompt!');
            return;
        }

        // Clear previous output
        output.innerHTML = '<p>Generating video... Please wait.</p>';

        // Simulated Video Generation (Replace with your backend API call)
        setTimeout(() => {
            const videoSrc = `https://dummyvideo.com/sample-${quality}.mp4`; // Replace with real generated video URL
            output.innerHTML = `
                <video width="100%" controls autoplay loop>
                    <source src="${videoSrc}" type="video/mp4">
                    Your browser does not support the video tag.
                </video>
            `;
        }, 2000); // Simulate 2 sec generation
    });
</script>

</body>
</html>

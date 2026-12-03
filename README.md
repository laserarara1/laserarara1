<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Rafael Profile</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      background-color: #0b131e;
      color: #d1d9e0;
      font-family: 'JetBrains Mono', 'Fira Code', 'Consolas', monospace;
      display: flex;
      justify-content: center;
      padding: 32px 16px;
      line-height: 1.5;
    }

    .wrapper {
      max-width: 960px;
      width: 100%;
    }

    h1 {
      text-align: center;
      font-size: 26px;
      font-weight: 400;
      color: #ffffff;
      margin-bottom: 24px;
      letter-spacing: 0.5px;
    }

    .name {
      color: #4aa3f0;
    }

    .bio {
      font-size: 15px;
      margin-bottom: 18px;
      color: #d1d9e0;
    }

    .highlight {
      color: #58a6ff;
      font-weight: 700;
    }

    .box-group {
      border: 1px solid #233246;
      border-radius: 6px;
      background-color: #101a28;
      overflow: hidden;
    }

    .box-section {
      padding: 12px 16px;
      font-size: 14px;
    }

    .box-section + .box-section {
      border-top: 1px solid #233246;
    }

    .heading {
      color: #58a6ff;
      font-weight: 600;
      margin-bottom: 4px;
    }

    .item {
      margin-bottom: 4px;
    }

    .indented {
      padding-left: 20px;
    }
  </style>
</head>
<body>

  <div class="wrapper">
    <h1>Hello, World! I'm <span class="name">Rafael</span> 👋</h1>

    <p class="bio">
      I'm a <span class="highlight">14-year-old</span> tech enthusiast and digital creator. My main focus is <span class="highlight">**turning ideas into real, useful tools**</span> using Artificial Intelligence as my primary development partner.
    </p>

    <div class="box-group">
      <div class="box-section">
        <div class="heading">🚀 About me:</div>
        <div class="item">💡 Exploring technology, UI design, and digital product creation from an early age.</div>
        <div class="item">🤖 Building projects through AI-Assisted Coding (bringing complete solutions to life with AI).</div>
        <div class="item">🎨 Combining design (Figma) with functionality to build clean and practical apps.</div>
        <div class="item">🌱 Always learning, experimenting with new tools, and building something new every day.</div>

        <div class="heading" style="margin-top: 8px;">🛠️ My Creation Stack:</div>
        <div class="indented">
          <div>AI &amp; Development: ChatGPT and Claude</div>
          <div>Design &amp; Visuals: Figma</div>
          <div>Hosting &amp; Version Control: GitHub, Vercel</div>
        </div>
      </div>

      <div class="box-section">
        <div class="heading">✉️ Get in touch:</div>
        <div class="indented">
          Project Email: superlabtech100@gmail.com
        </div>
      </div>
    </div>
  </div>

</body>
</html>

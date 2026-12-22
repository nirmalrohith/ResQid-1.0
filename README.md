<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>ResQid - Emergency Details JPEG & QR Generator</title>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
  <!-- Premium Google Fonts -->
  <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@700;800&family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <style>
    :root {
      --primary-dark: #063529;
      --accent-red: #dc2626;
      --accent-green: #16a34a;
      --brass-gold: #c69b3c;
      --brass-light: #e5c46b;
      --brass-dark: #8c681c;
      --green-deep: #063529;
      --green-mid: #0e5a44;
      --box-ivory-1: #fbfdfb;
      --box-ivory-2: #edf5f0;
      --box-ivory-3: #e1eee7;
      --text-ink: #0f2922;
      --text-label: #14532d;
      --border-color: rgba(198, 155, 60, 0.45);
    }

    body {
      font-family: 'Plus Jakarta Sans', sans-serif;
      background-color: var(--green-deep);
      background-image:
        radial-gradient(at 15% 12%, rgba(82, 183, 136, 0.34) 0px, transparent 52%),
        radial-gradient(at 88% 85%, rgba(16, 185, 129, 0.24) 0px, transparent 55%),
        linear-gradient(145deg, var(--green-deep) 0%, var(--green-mid) 58%, #144d3b 100%);
      background-attachment: fixed;
      color: var(--text-ink);
      margin: 0;
      padding: 36px 16px;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
    }

    .form-box {
      position: relative;
      overflow: hidden;
      background: linear-gradient(165deg, var(--box-ivory-1) 0%, var(--box-ivory-2) 60%, var(--box-ivory-3) 100%);
      backdrop-filter: blur(16px);
      -webkit-backdrop-filter: blur(16px);
      padding: 38px 34px;
      border-radius: 24px;
      /* Brass Gold Double-Ring Border */
      border: 2.5px solid var(--brass-gold);
      box-shadow:
        0 26px 54px -14px rgba(2, 24, 18, 0.7),
        inset 0 0 0 4px rgba(255, 255, 255, 0.75),
        inset 0 0 0 5.5px rgba(198, 155, 60, 0.55);
      width: 100%;
      max-width: 540px;
      margin-bottom: 32px;
      box-sizing: border-box;
      color: var(--text-ink);
    }

    /* Brass Gold & Emerald Top Accent Bar */
    .form-box::before {
      content: "";
      position: absolute;
      top: 0;
      left: 0;
      right: 0;
      height: 6px;
      background: linear-gradient(90deg, var(--brass-dark) 0%, var(--brass-light) 35%, #10b981 70%, var(--brass-gold) 100%);
    }

    .logo-container {
      text-align: center;
      margin-bottom: 4px;
    }

    .brand-logo {
      font-family: 'Cinzel', serif;
      font-size: 46px;
      font-weight: 800;
      letter-spacing: 2px;
      margin: 0;
      display: inline-block;
    }

    .brand-red {
      color: var(--accent-red);
      text-shadow: 0 2px 12px rgba(220, 38, 38, 0.18);
    }

    .brand-green {
      color: var(--accent-green);
      text-shadow: 0 2px 14px rgba(22, 163, 74, 0.28);
    }

    .form-box h2 {
      margin-top: 6px;
      margin-bottom: 22px;
      text-align: center;
      font-size: 16px;
      font-weight: 800;
      letter-spacing: 0.6px;
      text-transform: uppercase;
      padding-bottom: 14px;
      border-bottom: 1.5px solid rgba(198, 155, 60, 0.35);
      background: linear-gradient(90deg, #063529 0%, #0f766e 55%, #064e3b 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    /* Profile Photo Upload Box */
    .photo-upload-row {
      display: flex;
      align-items: center;
      gap: 16px;
      background: #ffffff;
      padding: 12px 14px;
      border-radius: 14px;
      border: 1.5px dashed var(--brass-gold);
      margin-bottom: 6px;
    }

    .photo-thumb {
      width: 64px;
      height: 76px;
      border-radius: 10px;
      border: 2px solid var(--brass-gold);
      background: #f1f7f4;
      display: flex;
      align-items: center;
      justify-content: center;
      overflow: hidden;
      flex-shrink: 0;
      color: #4b6b5e;
      font-size: 11px;
      font-weight: 700;
      text-align: center;
      line-height: 1.2;
    }

    .photo-thumb img {
      width: 100%;
      height: 100%;
      object-fit: cover;
    }

    .photo-controls {
      flex: 1;
    }

    .photo-controls label {
      margin-top: 0;
      margin-bottom: 6px;
    }

    .photo-controls input[type="file"] {
      padding: 7px 10px;
      margin-top: 0;
      font-size: 12.5px;
      background: #f8fbf9;
      border: 1px solid rgba(198, 155, 60, 0.5);
      cursor: pointer;
    }

    .form-box label {
      display: block;
      font-weight: 700;
      margin-top: 15px;
      color: var(--text-label);
      font-size: 13px;
      letter-spacing: 0.2px;
    }

    .form-box input,
    .form-box textarea {
      width: 100%;
      padding: 12px 14px;
      margin-top: 6px;
      background: #ffffff;
      border: 1.5px solid var(--border-color);
      border-radius: 12px;
      box-sizing: border-box;
      font-family: 'Plus Jakarta Sans', sans-serif;
      font-size: 14px;
      font-weight: 600;
      color: #0f172a;
      transition: all 0.25s ease;
    }

    .form-box input:focus,
    .form-box textarea:focus {
      outline: none;
      background: #ffffff;
      border-color: var(--brass-gold);
      box-shadow: 0 0 0 4px rgba(198, 155, 60, 0.22), 0 4px 12px rgba(6, 53, 41, 0.1);
    }

    .form-box input::placeholder,
    .form-box textarea::placeholder {
      color: #64748b;
      font-weight: 400;
    }

    .row-group {
      display: flex;
      gap: 14px;
    }

    .row-group > div {
      flex: 1;
    }

    button {
      width: 100%;
      padding: 15px;
      margin-top: 26px;
      background: linear-gradient(135deg, #064e3b 0%, #14532d 52%, #047857 100%);
      color: #fdfbf7;
      border: 2px solid var(--brass-gold);
      border-radius: 14px;
      font-family: 'Plus Jakarta Sans', sans-serif;
      font-size: 15px;
      font-weight: 700;
      letter-spacing: 0.5px;
      cursor: pointer;
      box-shadow: 0 12px 24px -8px rgba(6, 78, 59, 0.65);
      transition: all 0.25s ease;
    }

    button:hover {
      transform: translateY(-2px);
      background: linear-gradient(135deg, #047857 0%, #166534 52%, #059669 100%);
      box-shadow: 0 16px 30px -8px rgba(198, 155, 60, 0.45);
    }

    button:active {
      transform: translateY(0);
    }

    .result-box {
      display: none;
      position: relative;
      overflow: hidden;
      background: linear-gradient(180deg, #f4fbf7 0%, #ffffff 100%);
      padding: 30px;
      border-radius: 24px;
      border: 2.5px solid var(--brass-gold);
      box-shadow:
        0 25px 50px -12px rgba(2, 24, 18, 0.65),
        inset 0 0 0 4px rgba(255, 255, 255, 0.8),
        inset 0 0 0 5.5px rgba(198, 155, 60, 0.55);
      max-width: 860px;
      width: 100%;
      text-align: center;
      box-sizing: border-box;
    }

    .result-box::before {
      content: "";
      position: absolute;
      top: 0;
      left: 0;
      right: 0;
      height: 6px;
      background: linear-gradient(90deg, var(--brass-dark) 0%, var(--brass-light) 35%, #10b981 70%, var(--brass-gold) 100%);
    }

    .result-box h3 {
      margin-top: 0;
      color: #063529;
      font-size: 19px;
      font-weight: 800;
    }

    #jpegPreview {
      max-width: 100%;
      height: auto;
      border-radius: 14px;
      border: 2px solid var(--brass-gold);
      box-shadow: 0 12px 30px rgba(0, 0, 0, 0.16);
      margin-top: 12px;
    }

    .download-btn {
      background: linear-gradient(135deg, #15803d 0%, #059669 55%, #0d9488 100%);
      max-width: 290px;
      border: 2px solid var(--brass-gold);
      box-shadow: 0 12px 24px -8px rgba(5, 150, 105, 0.6);
    }

    .download-btn:hover {
      background: linear-gradient(135deg, #16a34a 0%, #10b981 55%, #14b8a6 100%);
      box-shadow: 0 16px 30px -8px rgba(198, 155, 60, 0.5);
    }

    #tempQr {
      display: none;
    }

    @media (max-width: 480px) {
      .row-group {
        flex-direction: column;
        gap: 0;
      }
      .form-box {
        padding: 28px 20px;
      }
    }
  </style>
</head>
<body>

  <div class="form-box">
    <div class="logo-container">
      <h1 class="brand-logo">
        <span class="brand-red">Res</span><span class="brand-green">Q</span><span class="brand-red">id</span>
      </h1>
    </div>
    <h2><b>Emergency Details & QR Maker</b></h2>

    <!-- Optional Profile Photo Upload -->
    <div class="photo-upload-row">
      <div class="photo-thumb" id="photoThumb">NO<br>PHOTO</div>
      <div class="photo-controls">
        <label for="profilePhoto">Profile Photo (Optional)</label>
        <input type="file" id="profilePhoto" accept="image/*" onchange="handlePhotoUpload(event)">
      </div>
    </div>

    <label for="name">Full Name *</label>
    <input type="text" id="name" placeholder="Ex: Karthik">

    <div class="row-group">
      <div>
        <label for="phone">Phone Number *</label>
        <input type="tel" id="phone" placeholder="Ex: +91 9876543210">
      </div>
      <div>
        <label for="blood">Blood Group</label>
        <input type="text" id="blood" placeholder="Ex: O+">
      </div>
    </div>

    <div class="row-group">
      <div>
        <label for="emergencyName">Emergency Contact Name</label>
        <input type="text" id="emergencyName" placeholder="Ex: Ramesh">
      </div>
      <div>
        <label for="emergencyRelation">Relation</label>
        <input type="text" id="emergencyRelation" placeholder="Ex: Father / Friend">
      </div>
    </div>

    <label for="emergency">Emergency Contact Number</label>
    <input type="tel" id="emergency" placeholder="Ex: +91 9123456789">

    <label for="allergies">Allergies</label>
    <input type="text" id="allergies" placeholder="Ex: Dust, Peanuts, Penicillin (or None)">

    <label for="medicalCondition">Medical Condition</label>
    <input type="text" id="medicalCondition" placeholder="Ex: Asthma, Diabetes, BP (or None)">

    <label for="tablets">Tablets / Medications Used</label>
    <input type="text" id="tablets" placeholder="Ex: Paracetamol, Inhaler (or None)">

    <label for="address">Address / Extra Details</label>
    <textarea id="address" rows="2" placeholder="Enter address or extra notes..."></textarea>

    <button onclick="createDetailsJPEG()">Generate Emergency Card</button>
  </div>

  <div class="result-box" id="resultBox">
    <h3>Generated Emergency JPEG Card</h3>
    <img id="jpegPreview" alt="Details JPEG">
    <br>
    <button class="download-btn" onclick="saveJPEG()">Download .JPEG Image</button>
  </div>

  <!-- Canvas & Temp QR -->
  <canvas id="cardCanvas" width="980" height="710" style="display:none;"></canvas>
  <div id="tempQr"></div>

  <script>
    let finalJpegUrl = "";
    let uploadedPhotoImg = null;

    function handlePhotoUpload(event) {
      const file = event.target.files[0];
      const thumb = document.getElementById("photoThumb");
      if (!file) {
        uploadedPhotoImg = null;
        thumb.innerHTML = "NO<br>PHOTO";
        return;
      }
      const reader = new FileReader();
      reader.onload = function(e) {
        const img = new Image();
        img.onload = function() {
          uploadedPhotoImg = img;
          thumb.innerHTML = `<img src="${e.target.result}" alt="Profile Preview">`;
        };
        img.src = e.target.result;
      };
      reader.readAsDataURL(file);
    }

    function wrapText(ctx, text, x, y, maxWidth, lineHeight) {
      const words = text.split(" ");
      let line = "";
      for (let n = 0; n < words.length; n++) {
        const testLine = line + words[n] + " ";
        const metrics = ctx.measureText(testLine);
        if (metrics.width > maxWidth && n > 0) {
          ctx.fillText(line, x, y);
          line = words[n] + " ";
          y += lineHeight;
        } else {
          line = testLine;
        }
      }
      ctx.fillText(line, x, y);
      return y + lineHeight;
    }

    // Center-crop helper so portrait/landscape photos fill the ID box cleanly
    function drawCoverImage(ctx, img, x, y, w, h) {
      const imgRatio = img.width / img.height;
      const boxRatio = w / h;
      let sx, sy, sw, sh;
      if (imgRatio > boxRatio) {
        sh = img.height;
        sw = img.height * boxRatio;
        sx = (img.width - sw) / 2;
        sy = 0;
      } else {
        sw = img.width;
        sh = img.width / boxRatio;
        sx = 0;
        sy = (img.height - sh) / 2;
      }
      ctx.drawImage(img, sx, sy, sw, sh, x, y, w, h);
    }

    function createDetailsJPEG() {
      const name = document.getElementById("name").value.trim();
      const phone = document.getElementById("phone").value.trim();
      const blood = document.getElementById("blood").value.trim() || "Not specified";

      const emergencyName = document.getElementById("emergencyName").value.trim();
      const emergencyRelation = document.getElementById("emergencyRelation").value.trim();
      const emergencyPhone = document.getElementById("emergency").value.trim();

      const allergies = document.getElementById("allergies").value.trim() || "None";
      const medicalCondition = document.getElementById("medicalCondition").value.trim() || "None";
      const tablets = document.getElementById("tablets").value.trim() || "None";
      const address = document.getElementById("address").value.trim() || "Not specified";

      if (!name || !phone) {
        alert("Please enter Name and Phone Number!");
        return;
      }

      let emergencyDisplay = "Not specified";
      if (emergencyName || emergencyPhone) {
        const namePart = emergencyName ? emergencyName : "";
        const relPart = emergencyRelation ? ` (${emergencyRelation})` : "";
        const phonePart = emergencyPhone ? ` - ${emergencyPhone}` : "";
        emergencyDisplay = `${namePart}${relPart}${phonePart}`.trim();
        if (emergencyDisplay.startsWith("- ")) {
          emergencyDisplay = emergencyDisplay.substring(2);
        }
      }

      const qrText =
`ResQid Emergency Card
Name: ${name}
Phone: ${phone}
Blood: ${blood}
Emergency: ${emergencyDisplay}
Allergies: ${allergies}
Medical Condition: ${medicalCondition}
Tablets: ${tablets}
Address: ${address}`;

      const tempQr = document.getElementById("tempQr");
      tempQr.innerHTML = "";
      new QRCode(tempQr, {
        text: qrText,
        width: 220,
        height: 220,
        correctLevel: QRCode.CorrectLevel.M
      });

      setTimeout(() => {
        const qrCanvas = tempQr.querySelector("canvas");
        const qrImg = tempQr.querySelector("img");

        const canvas = document.getElementById("cardCanvas");
        const ctx = canvas.getContext("2d");

        // Card Background
        ctx.fillStyle = "#ffffff";
        ctx.fillRect(0, 0, canvas.width, canvas.height);

        // Dual-Tone Green Card Header
        const headerGrad = ctx.createLinearGradient(0, 0, canvas.width, 0);
        headerGrad.addColorStop(0, "#063529");
        headerGrad.addColorStop(1, "#146c52");
        ctx.fillStyle = headerGrad;
        ctx.fillRect(0, 0, canvas.width, 88);

        // Brass Gold Metallic Stripe under Header
        const brassGrad = ctx.createLinearGradient(0, 0, canvas.width, 0);
        brassGrad.addColorStop(0, "#8c681c");
        brassGrad.addColorStop(0.5, "#e5c46b");
        brassGrad.addColorStop(1, "#c69b3c");
        ctx.fillStyle = brassGrad;
        ctx.fillRect(0, 88, canvas.width, 7);

        ctx.fillStyle = "#f4eade";
        ctx.font = "bold 26px Arial";
        ctx.fillText("EMERGENCY & MEDICAL ID CARD", 40, 55);

        // ResQid Brand Stamp on Top Right of Card
        ctx.font = "bold 32px Georgia";
        ctx.fillStyle = "#ef4444";
        ctx.fillText("Res", 812, 55);
        ctx.fillStyle = "#4ade80";
        ctx.fillText("Q", 870, 55);
        ctx.fillStyle = "#ef4444";
        ctx.fillText("id", 897, 55);

        // Double Brass Gold Card Border
        ctx.strokeStyle = "#c69b3c";
        ctx.lineWidth = 6;
        ctx.strokeRect(3, 3, canvas.width - 6, canvas.height - 6);

        ctx.strokeStyle = "#8c681c";
        ctx.lineWidth = 1.5;
        ctx.strokeRect(11, 11, canvas.width - 22, canvas.height - 22);

        // Details Text (Left Side)
        let y = 148;
        const labelX = 40;
        const valueX = 272;
        const maxWidth = 395;
        const lineHeight = 28;
        const rowGap = 15;

        function drawRow(label, value, isHighlight = false) {
          ctx.fillStyle = "#1b4332";
          ctx.font = "bold 20px Arial";
          ctx.fillText(label, labelX, y);

          ctx.fillStyle = isHighlight ? "#dc2626" : "#0f172a";
          ctx.font = isHighlight ? "bold 21px Arial" : "20px Arial";
          y = wrapText(ctx, value, valueX, y, maxWidth, lineHeight);
          y += rowGap;
        }

        drawRow("Full Name:", name);
        drawRow("Phone Number:", phone);
        drawRow("Blood Group:", blood, true);
        drawRow("Emergency Contact:", emergencyDisplay);
        drawRow("Allergies:", allergies, allergies.toLowerCase() !== "none");
        drawRow("Medical Condition:", medicalCondition, medicalCondition.toLowerCase() !== "none");
        drawRow("Tablets / Meds:", tablets);
        drawRow("Address / Info:", address);

        // Right Column: Profile Photo Frame + QR Code Frame (College ID Style)
        const rightX = 696;
        const boxW = 244;

        // 1. Profile Photo Box (Top Right)
        const photoH = 210;
        ctx.fillStyle = "#f4fbf7";
        ctx.fillRect(rightX, 126, boxW, photoH);
        ctx.strokeStyle = "#c69b3c";
        ctx.lineWidth = 3;
        ctx.strokeRect(rightX, 126, boxW, photoH);

        if (uploadedPhotoImg) {
          drawCoverImage(ctx, uploadedPhotoImg, rightX + 4, 130, boxW - 8, photoH - 8);
        } else {
          // Clean Blood-Group / ID Placeholder when no photo is uploaded
          ctx.fillStyle = "#063529";
          ctx.beginPath();
          ctx.arc(rightX + boxW / 2, 206, 36, 0, Math.PI * 2);
          ctx.fill();

          ctx.fillStyle = "#e5c46b";
          ctx.font = "bold 26px Arial";
          ctx.textAlign = "center";
          ctx.fillText(blood.substring(0, 4), rightX + boxW / 2, 215);

          ctx.fillStyle = "#1b4332";
          ctx.font = "bold 14px Arial";
          ctx.fillText("ID HOLDER", rightX + boxW / 2, 275);
          ctx.textAlign = "left";
        }

        // 2. QR Code Box (Bottom Right)
        const qrTop = 356;
        const qrBoxH = 276;
        ctx.fillStyle = "#f4fbf7";
        ctx.fillRect(rightX, qrTop, boxW, qrBoxH);
        ctx.strokeStyle = "#c69b3c";
        ctx.lineWidth = 3;
        ctx.strokeRect(rightX, qrTop, boxW, qrBoxH);

        if (qrCanvas) {
          ctx.drawImage(qrCanvas, rightX + 12, qrTop + 12, 220, 220);
        } else if (qrImg && qrImg.src) {
          ctx.drawImage(qrImg, rightX + 12, qrTop + 12, 220, 220);
        }

        ctx.fillStyle = "#063529";
        ctx.font = "bold 14px Arial";
        ctx.textAlign = "center";
        ctx.fillText("Scan for instant details", rightX + boxW / 2, qrTop + 256);
        ctx.textAlign = "left";

        // Brass Gold Bottom Footer Strip
        ctx.fillStyle = brassGrad;
        ctx.fillRect(11, canvas.height - 32, canvas.width - 22, 21);
        ctx.fillStyle = "#063529";
        ctx.font = "bold 12px Arial";
        ctx.textAlign = "center";
        ctx.fillText("VERIFIED EMERGENCY IDENTIFICATION  •  RESQID", canvas.width / 2, canvas.height - 17);
        ctx.textAlign = "left";

        finalJpegUrl = canvas.toDataURL("image/jpeg", 0.94);
        document.getElementById("jpegPreview").src = finalJpegUrl;
        document.getElementById("resultBox").style.display = "block";
        document.getElementById("resultBox").scrollIntoView({ behavior: "smooth" });
      }, 150);
    }

    function saveJPEG() {
      if (!finalJpegUrl) return;
      const link = document.createElement("a");
      link.href = finalJpegUrl;
      link.download = "ResQid-emergency-card.jpg";
      link.click();
    }
  </script>

</body>
</html>

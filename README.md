<!DOCTYPE html>
<html lang="ta">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Cartoonify — App Preview v3</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Fraunces:ital,opsz,wght@0,9..144,500;0,9..144,700;1,9..144,600;1,9..144,700&family=Space+Grotesk:wght@400;500;600;700&display=swap');

  :root{
    --ink:#1c1a2b;
    --paper:#f6f3ef;
    --violet:#6c5ce7;
    --violet-deep:#4b3fb0;
    --coral:#ff6b6b;
    --gold:#f4c95d;
    --line:#e4dfd6;
  }

  *{box-sizing:border-box; margin:0; padding:0;}

  body{
    background:var(--paper);
    font-family:'Space Grotesk', sans-serif;
    color:var(--ink);
    padding:48px 20px;
    display:flex;
    flex-direction:column;
    align-items:center;
    gap:16px;
  }

  .eyebrow{
    font-size:13px; letter-spacing:0.14em; text-transform:uppercase;
    color:var(--violet-deep); font-weight:600;
  }

  h1{
    font-family:'Fraunces', serif; font-weight:700;
    font-size:clamp(30px,7vw,48px); text-align:center; line-height:1.08; max-width:720px;
  }
  h1 em{ font-style:italic; color:var(--violet); }

  .sub{ max-width:560px; text-align:center; color:#5c586e; font-size:15px; margin-bottom:20px; }

  .stage{ display:flex; flex-wrap:wrap; justify-content:center; gap:36px; margin-top:8px; }
  .phone-block{ display:flex; flex-direction:column; align-items:center; gap:14px; }
  .phone-label{
    font-size:12px; letter-spacing:0.08em; text-transform:uppercase;
    color:var(--violet-deep); font-weight:600; text-align:center;
  }
  .phone-label span{ display:block; font-weight:400; color:#a09a8c; text-transform:none; letter-spacing:0; margin-top:2px; }

  .phone{
    width:248px; height:518px; background:#0f0e17; border-radius:36px; padding:11px;
    box-shadow: 0 30px 60px -20px rgba(28,26,43,0.35), 0 0 0 1px rgba(28,26,43,0.06);
    position:relative; flex-shrink:0;
  }
  .notch{
    position:absolute; top:11px; left:50%; transform:translateX(-50%);
    width:76px; height:16px; background:#0f0e17; border-radius:0 0 12px 12px; z-index:5;
  }
  .screen{
    width:100%; height:100%; background:var(--paper); border-radius:26px; overflow:hidden;
    display:flex; flex-direction:column;
  }
  .statusbar{
    height:26px; display:flex; align-items:center; justify-content:space-between;
    padding:0 16px; font-size:10px; color:var(--ink); font-weight:600; flex-shrink:0;
  }
  .app-body{ flex:1; display:flex; flex-direction:column; align-items:center; padding:12px 14px; gap:9px; }
  .app-title{ font-family:'Fraunces', serif; font-size:14px; font-weight:600; text-align:center; line-height:1.3; }

  .photo-frame{ width:100%; aspect-ratio:1/1; border-radius:14px; overflow:hidden; position:relative; flex-shrink:0; }
  .ph-cartoon{ background: linear-gradient(160deg, var(--gold) 0%, var(--coral) 55%, var(--violet) 100%); }
  .silhouette{ position:absolute; bottom:0; left:0; right:0; height:70%; display:flex; justify-content:center; gap:6px; align-items:flex-end; }
  .sil{ width:34%; height:88%; border-radius:50% 50% 0 0 / 30% 30% 0 0; background: rgba(28,26,43,0.72); border:2px solid rgba(255,255,255,0.4); }
  .badge{ position:absolute; top:9px; left:9px; background:rgba(15,14,23,0.55); color:#fff; font-size:9px; letter-spacing:0.06em; text-transform:uppercase; padding:4px 8px; border-radius:20px; }

  /* Poem overlay on image */
  .poem-overlay{
    position:absolute; left:0; right:0; bottom:0;
    padding:14px 12px 12px;
    background: linear-gradient(0deg, rgba(15,14,23,0.85) 0%, rgba(15,14,23,0.35) 70%, transparent 100%);
    display:flex; flex-direction:column; gap:2px;
  }
  .poem-line{
    font-family:'Fraunces', serif; font-style:italic; font-weight:600;
    color:#fff; font-size:11.5px; line-height:1.4; text-shadow:0 2px 6px rgba(0,0,0,0.4);
  }

  .tab-row{
    display:flex; width:100%; background:#fff; border:1px solid var(--line);
    border-radius:14px; padding:4px; gap:4px;
  }
  .tab{ flex:1; text-align:center; padding:8px 4px; border-radius:10px; font-size:10.5px; font-weight:700; color:#9a94a8; }
  .tab.active{ background:var(--violet); color:#fff; }

  .textarea-box{
    width:100%; min-height:70px; background:#fff; border:1px solid var(--line);
    border-radius:12px; padding:10px; font-size:10.5px; color:#5c586e; line-height:1.5;
  }
  .textarea-box.filled{ color:var(--ink); font-family:'Fraunces', serif; font-style:italic; }

  .btn-row{ display:flex; gap:8px; width:100%; }
  .btn{ flex:1; background:#fff; border:1px solid var(--line); border-radius:10px; padding:8px 6px; font-size:10px; text-align:center; font-weight:600; color:var(--ink); }
  .btn-primary{
    width:100%; background:var(--violet); color:#fff; border-radius:22px; padding:11px;
    font-size:12px; font-weight:700; text-align:center; box-shadow: 0 10px 20px -8px rgba(108,92,231,0.6);
  }

  .voice-select{
    display:flex; gap:6px; width:100%; flex-wrap:wrap;
  }
  .voice-chip{
    flex:1; min-width:60px; background:#fff; border:1.5px solid var(--line); border-radius:12px;
    padding:8px 4px; text-align:center; font-size:9.5px; font-weight:600; color:var(--ink);
  }
  .voice-chip.active{ border-color:var(--violet); background:#efebfd; color:var(--violet-deep); }
  .voice-chip .emoji{ font-size:16px; display:block; margin-bottom:2px; }

  /* Player screen */
  .player-card{
    width:100%; flex:1; display:flex; flex-direction:column; gap:12px;
  }
  .waveform{
    display:flex; align-items:center; justify-content:center; gap:3px; height:44px;
    background:#fff; border-radius:12px; border:1px solid var(--line); padding:0 12px;
  }
  .wave-bar{ width:3px; background:var(--violet); border-radius:2px; opacity:0.85; }

  .play-btn-big{
    width:56px; height:56px; border-radius:50%; background:var(--violet); color:#fff;
    display:flex; align-items:center; justify-content:center; font-size:20px; align-self:center;
    box-shadow: 0 10px 20px -8px rgba(108,92,231,0.6);
  }

  .arrow-between{ display:flex; align-items:center; justify-content:center; color:var(--violet); font-size:24px; font-family:'Fraunces', serif; align-self:center; }

  footer{ margin-top:32px; text-align:center; max-width:660px; font-size:13px; color:#8b8697; line-height:1.65; }
  footer strong{ color:var(--ink); }

  @media (max-width: 900px){ .arrow-between{ display:none; } }
</style>
</head>
<body>

  <div class="eyebrow">App Preview — v3 (Poem + Voice)</div>
  <h1>கார்ட்டூன் மேல <em>கவிதை</em>, கார்ட்டூன் <em>குரல்ல</em> படிக்கும்</h1>
  <p class="sub">Cartoon ஆன பிறகு, கவிதை நீயே type பண்ணலாம் இல்ல "AI-யே எழுது" சொல்லலாம். அப்புறம் cute cartoon voice தேர்வு பண்ணி, அதுல படிச்சு கேட்கலாம்.</p>

  <div class="stage">

    <div class="phone-block">
      <div class="phone-label">4 — Add Poem<span>type பண்ணு அல்லது AI</span></div>
      <div class="phone">
        <div class="notch"></div>
        <div class="screen">
          <div class="statusbar"><span>9:41</span><span>●●●</span></div>
          <div class="app-body">
            <div class="app-title">உன் கார்ட்டூனுக்கு<br>கவிதை சேர்</div>
            <div class="photo-frame ph-cartoon">
              <div class="badge">AI ✨</div>
              <div class="silhouette"><div class="sil"></div><div class="sil"></div></div>
            </div>
            <div class="tab-row">
              <div class="tab active">✍️ நானே எழுதுறேன்</div>
              <div class="tab">✨ AI எழுது</div>
            </div>
            <div class="textarea-box filled">"மழை நனைத்த சாலையில்<br>உன் கை பிடித்து நடந்தேன்..."</div>
            <div class="btn-primary" style="margin-top:auto;">Add to Image →</div>
          </div>
        </div>
      </div>
    </div>

    <div class="arrow-between">→</div>

    <div class="phone-block">
      <div class="phone-label">5 — Pick Voice<span>cartoon voice தேர்வு</span></div>
      <div class="phone">
        <div class="notch"></div>
        <div class="screen">
          <div class="statusbar"><span>9:41</span><span>●●●</span></div>
          <div class="app-body">
            <div class="app-title">யாரோட குரல்ல<br>கவிதை கேட்கணும்?</div>
            <div class="photo-frame ph-cartoon">
              <div class="silhouette"><div class="sil"></div><div class="sil"></div></div>
              <div class="poem-overlay">
                <div class="poem-line">"மழை நனைத்த சாலையில்</div>
                <div class="poem-line">உன் கை பிடித்து நடந்தேன்..."</div>
              </div>
            </div>
            <div class="voice-select">
              <div class="voice-chip active"><span class="emoji">🎀</span>Cute Girl</div>
              <div class="voice-chip"><span class="emoji">🦸</span>Hero</div>
              <div class="voice-chip"><span class="emoji">🧙</span>Playful</div>
            </div>
            <div class="btn-primary" style="margin-top:auto;">Generate Voice 🔊</div>
          </div>
        </div>
      </div>
    </div>

    <div class="arrow-between">→</div>

    <div class="phone-block">
      <div class="phone-label">6 — Final Result<span>play + share</span></div>
      <div class="phone">
        <div class="notch"></div>
        <div class="screen">
          <div class="statusbar"><span>9:41</span><span>●●●</span></div>
          <div class="app-body">
            <div class="photo-frame ph-cartoon" style="flex-shrink:0;">
              <div class="silhouette"><div class="sil"></div><div class="sil"></div></div>
              <div class="poem-overlay">
                <div class="poem-line">"மழை நனைத்த சாலையில்</div>
                <div class="poem-line">உன் கை பிடித்து நடந்தேன்..."</div>
              </div>
            </div>
            <div class="player-card">
              <div class="waveform">
                <div class="wave-bar" style="height:14px;"></div>
                <div class="wave-bar" style="height:26px;"></div>
                <div class="wave-bar" style="height:18px;"></div>
                <div class="wave-bar" style="height:34px;"></div>
                <div class="wave-bar" style="height:20px;"></div>
                <div class="wave-bar" style="height:30px;"></div>
                <div class="wave-bar" style="height:16px;"></div>
                <div class="wave-bar" style="height:24px;"></div>
                <div class="wave-bar" style="height:12px;"></div>
                <div class="wave-bar" style="height:28px;"></div>
                <div class="wave-bar" style="height:18px;"></div>
                <div class="wave-bar" style="height:22px;"></div>
              </div>
              <div class="play-btn-big">▶</div>
            </div>
            <div class="btn-primary">Share 🎁</div>
          </div>
        </div>
      </div>
    </div>

  </div>

  <footer>
    <strong>புதுசு Flow:</strong> Cartoon image ready ஆனதும் → கவிதை (நீயே type பண்ணு / "AI எழுது" press பண்ணு) → image மேல கவிதை beautiful font-ல overlay ஆகும் → cartoon voice தேர்வு பண்ணு (Cute Girl / Hero / Playful போன்ற styles) → "Generate Voice" press பண்ணா, அந்த voice-ல கவிதையை படிச்சு audio உருவாகும் → Final screen-ல image + play button + share.
  </footer>

</body>
</html>

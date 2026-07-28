<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Brandon Thornton — IT Professional</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Mono:wght@400;500;600&family=IBM+Plex+Sans:wght@400;500;600;700&family=IBM+Plex+Sans+Condensed:wght@600;700&display=swap" rel="stylesheet">
<style>
  :root{
    --bg: #0e2338;
    --bg-deep: #0a1b2c;
    --panel: #123152;
    --panel-line: rgba(255,255,255,0.08);
    --grid-line: rgba(120,170,220,0.08);
    --ink: #e7eef6;
    --ink-dim: #9db2c9;
    --cyan: #6fe3d6;
    --amber: #f2a65a;
    --white: #ffffff;
    --radius: 2px;
  }

  *{ box-sizing:border-box; }
  html{ scroll-behavior:smooth; }

  body{
    margin:0;
    background:
      linear-gradient(var(--grid-line) 1px, transparent 1px) 0 0/40px 40px,
      linear-gradient(90deg, var(--grid-line) 1px, transparent 1px) 0 0/40px 40px,
      var(--bg);
    color:var(--ink);
    font-family:'IBM Plex Sans', sans-serif;
    line-height:1.6;
    -webkit-font-smoothing:antialiased;
  }

  .mono{ font-family:'IBM Plex Mono', monospace; }

  a{ color:inherit; }

  .wrap{
    max-width:1040px;
    margin:0 auto;
    padding:0 28px;
  }

  /* ===== Fixed annotation rail ===== */
  .coord{
    position:fixed;
    font-family:'IBM Plex Mono', monospace;
    font-size:10px;
    letter-spacing:0.15em;
    color:var(--ink-dim);
    opacity:0.5;
    z-index:5;
  }
  .coord.tl{ top:18px; left:18px; }
  .coord.tr{ top:18px; right:18px; }
  .coord.bl{ bottom:18px; left:18px; }
  .coord.br{ bottom:18px; right:18px; }
  @media (max-width:640px){ .coord{ display:none; } }

  /* ===== Corner bracket component ===== */
  .bracketed{
    position:relative;
    border:1px solid var(--panel-line);
  }
  .bracketed::before,
  .bracketed::after,
  .bracketed .bk-tr,
  .bracketed .bk-br{
    content:"";
    position:absolute;
    width:14px; height:14px;
    border:1.5px solid var(--cyan);
    opacity:0.85;
  }
  .bracketed::before{ top:-1px; left:-1px; border-right:none; border-bottom:none; }
  .bracketed::after{ bottom:-1px; right:-1px; border-left:none;

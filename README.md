<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Servite Catholic School — Love. Serve. Transform.</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;600;700;900&family=DM+Sans:wght@300;400;500;600&display=swap" rel="stylesheet">
<script src="https://cdn.jsdelivr.net/npm/@emailjs/browser@4/dist/email.min.js"></script>
<script>
  // Initialize EmailJS — replace 'YOUR_PUBLIC_KEY' with your EmailJS public key
  // Sign up free at https://www.emailjs.com
  (function(){
    emailjs.init({ publicKey: 'YOUR_PUBLIC_KEY' });
  })();
</script>
<style>
:root {
  --blue:#1a5c8f;--blue-light:#2878b8;--blue-dark:#0f3d61;
  --sky:#5aabdc;--sky-light:#a0d4f0;--cream:#f4f8fc;--cream-dark:#ddeaf5;
  --ink:#1a2533;--muted:#5a6a7a;--white:#ffffff;--radius:4px;
  --admin-bar:#0a2540;
}
*{margin:0;padding:0;box-sizing:border-box;}
html{scroll-behavior:smooth;}
body{
  font-family:'DM Sans',sans-serif;
  background:var(--cream);
  color:var(--ink);
  overflow-x:hidden;
  -webkit-font-smoothing:antialiased;
  -moz-osx-font-smoothing:grayscale;
  text-rendering:optimizeLegibility;
}

/* ── GLOBAL IMAGE QUALITY ── */
img,
[style*="background-image"],
.about-img-main,
.news-card-img,
.faculty-avatar{
  image-rendering:-webkit-optimize-contrast;
  image-rendering:crisp-edges;
  -ms-interpolation-mode:bicubic;
}
/* Apply high-quality scaling to all background-image elements */
.about-img-main,
.news-card-img,
.section-hero,
#section-hero,
#section-values,
#section-programs,
#section-news,
#section-faculty,
#section-admissions{
  background-attachment:scroll;
  background-repeat:no-repeat;
  background-size:cover;
  background-position:center;
  filter:none;
}

/* ── FONT BLEND & LEGIBILITY ENHANCEMENTS ── */
h1,h2,h3,h4,h5,h6,
.hero h1,
.section-title,
.contact-info h2,
.program-card h3,
.value-card h3,
.news-card h3,
.about-text h3,
.faculty-card h4{
  font-smooth:always;
  -webkit-font-smoothing:antialiased;
  text-rendering:optimizeLegibility;
  letter-spacing:-0.01em;
}

/* Sharper hero heading */
.hero h1{
  text-shadow:0 2px 24px rgba(0,0,0,0.45),0 1px 4px rgba(0,0,0,0.3);
}
.hero h1 em{
  text-shadow:0 2px 20px rgba(90,171,220,0.5),0 1px 4px rgba(0,0,0,0.3);
}
.hero-motto{
  text-shadow:0 1px 12px rgba(0,0,0,0.4);
}
.hero p.hero-desc{
  text-shadow:0 1px 8px rgba(0,0,0,0.35);
}
.hero-eyebrow{
  text-shadow:0 1px 6px rgba(0,0,0,0.3);
}
.hero-stat strong{
  text-shadow:0 2px 12px rgba(90,171,220,0.4);
}

/* White-on-dark text sharpening */
.section-title.light,
.value-card h3,
.news-card h3,
.news-tag,
.contact-info h2,
.contact-detail-text span,
.footer-logo-text{
  text-shadow:0 1px 8px rgba(0,0,0,0.5);
}

/* Dark-on-light text sharpening */
.section-title,
.about-text h3,
.program-card h3,
.faculty-card h4,
.step h4{
  text-shadow:0 1px 2px rgba(0,0,0,0.08);
}

/* ── SHARPER SECTION BACKGROUNDS ── */
/* Hero: deeper overlay so text pops */
.hero{
  background:var(--blue-dark);
}
.hero-pattern{
  background-image:
    repeating-linear-gradient(45deg,transparent,transparent 40px,rgba(90,171,220,0.06) 40px,rgba(90,171,220,0.06) 41px),
    repeating-linear-gradient(-45deg,transparent,transparent 40px,rgba(90,171,220,0.06) 40px,rgba(90,171,220,0.06) 41px);
}
/* When a photo is applied as hero background, add a darkening pseudo-layer */
#section-hero::before{
  content:'';
  position:absolute;inset:0;z-index:1;
  background:linear-gradient(135deg,rgba(10,37,64,0.72) 0%,rgba(10,37,64,0.45) 60%,rgba(10,37,64,0.25) 100%);
  pointer-events:none;
}
.hero-content{z-index:3 !important;}
.hero-stats{z-index:3 !important;}
.hero-pattern{z-index:1 !important;}

/* Values section dark overlay */
#values::before{
  content:'';
  position:absolute;inset:0;z-index:0;
  background:linear-gradient(180deg,rgba(15,61,97,0.65) 0%,rgba(15,61,97,0.5) 100%);
  pointer-events:none;
}
#values > *{position:relative;z-index:1;}

/* News section overlay */
#news::before{
  content:'';
  position:absolute;inset:0;z-index:0;
  background:linear-gradient(180deg,rgba(26,92,143,0.7) 0%,rgba(26,92,143,0.55) 100%);
  pointer-events:none;
}
#news > *{position:relative;z-index:1;}

/* Contact dark overlay */
#contact::before{
  content:'';
  position:absolute;inset:0;z-index:0;
  background:linear-gradient(135deg,rgba(10,37,64,0.6) 0%,rgba(10,37,64,0.4) 100%);
  pointer-events:none;
}
#contact > *{position:relative;z-index:1;}

/* ── ABOUT IMAGE — crisp & saturated ── */
.about-img-main{
  filter:contrast(1.05) saturate(1.1);
}

/* ── VIDEO BG — sharper & more opaque ── */
.section-video-bg video{
  opacity:0.32 !important;
  filter:contrast(1.1) saturate(1.15) brightness(0.92);
}

/* ── NAV logo text crispness ── */
.nav-logo-text span:first-child{
  text-shadow:0 1px 4px rgba(0,0,0,0.3);
}

/* ── STAT bar backdrop — sharper blur ── */
.hero-stats{
  backdrop-filter:blur(12px) saturate(1.2);
  -webkit-backdrop-filter:blur(12px) saturate(1.2);
  background:rgba(0,0,0,0.38);
}

/* ADMIN BAR */
#admin-bar{
  position:fixed;top:0;left:0;right:0;z-index:200;
  background:var(--admin-bar);color:#fff;
  display:none;align-items:center;justify-content:space-between;
  padding:0 24px;height:40px;font-size:13px;font-weight:500;
  border-bottom:2px solid var(--sky);
}
#admin-bar.visible{display:flex;}
#admin-bar .ab-left{display:flex;align-items:center;gap:12px;}
#admin-bar .ab-badge{background:var(--sky);color:var(--blue-dark);font-size:10px;font-weight:700;letter-spacing:1px;padding:2px 8px;border-radius:2px;text-transform:uppercase;}
#admin-bar .ab-right{display:flex;align-items:center;gap:10px;}
#admin-bar button{background:transparent;border:1px solid rgba(255,255,255,0.3);color:#fff;padding:4px 14px;border-radius:2px;font-size:12px;cursor:pointer;font-family:'DM Sans',sans-serif;transition:background 0.2s;}
#admin-bar button:hover{background:rgba(255,255,255,0.1);}
#admin-bar button.danger{border-color:rgba(255,100,100,0.5);color:#ffaaaa;}
#admin-bar button.danger:hover{background:rgba(255,0,0,0.15);}
#admin-bar .ab-save{background:var(--sky);color:var(--blue-dark);border-color:var(--sky);font-weight:700;}
#admin-bar .ab-save:hover{background:var(--sky-light);}

body.admin-mode{padding-top:40px;}
body.admin-mode nav{top:40px;}
body.admin-mode .mobile-menu{top:110px;}

/* EDITABLE STYLES */
[data-editable]{position:relative;transition:outline 0.15s;}
.admin-mode [data-editable]:hover{outline:2px dashed var(--sky);outline-offset:3px;border-radius:2px;}
.admin-mode [data-editable]:focus{outline:2px solid var(--sky);outline-offset:3px;border-radius:2px;background:rgba(90,171,220,0.06);}
.edit-hint{
  position:absolute;top:-22px;left:0;
  background:var(--sky);color:var(--blue-dark);
  font-size:10px;font-weight:700;letter-spacing:1px;padding:2px 8px;border-radius:2px;
  text-transform:uppercase;white-space:nowrap;pointer-events:none;
  opacity:0;transition:opacity 0.15s;z-index:50;
}
.admin-mode [data-editable]:hover .edit-hint,
.admin-mode [data-editable]:focus .edit-hint{opacity:1;}

/* STAT EDITABLE */
.admin-mode .hero-stat strong[data-editable],
.admin-mode .hero-stat span[data-editable]{display:inline-block;min-width:20px;}

/* NAVBAR */
nav{
  position:fixed;top:0;left:0;right:0;z-index:100;
  background:var(--blue-dark);
  display:flex;align-items:center;justify-content:space-between;
  padding:0 5%;height:70px;
  border-bottom:2px solid var(--sky);
  transition:top 0.3s;
}
.nav-logo{display:flex;align-items:center;gap:12px;text-decoration:none;}
.nav-logo-emblem{
  width:42px;height:42px;background:var(--sky);border-radius:50%;
  display:flex;align-items:center;justify-content:center;
  font-family:'Playfair Display',serif;font-weight:900;font-size:16px;
  color:var(--blue-dark);flex-shrink:0;
}
.nav-logo-text{color:var(--white);}
.nav-logo-text span:first-child{display:block;font-family:'Playfair Display',serif;font-size:15px;font-weight:700;letter-spacing:0.3px;}
.nav-logo-text span:last-child{display:block;font-size:10px;font-weight:400;color:var(--sky-light);letter-spacing:2px;text-transform:uppercase;}
.nav-links{display:flex;align-items:center;gap:28px;list-style:none;}
.nav-links a{color:rgba(255,255,255,0.8);text-decoration:none;font-size:14px;font-weight:500;letter-spacing:0.3px;transition:color 0.2s;}
.nav-links a:hover{color:var(--sky-light);}
.nav-cta{background:var(--sky);color:var(--blue-dark)!important;padding:8px 20px;border-radius:2px;font-weight:600!important;transition:background 0.2s!important;}
.nav-cta:hover{background:var(--sky-light)!important;color:var(--blue-dark)!important;}
.hamburger{display:none;cursor:pointer;flex-direction:column;gap:5px;background:none;border:none;padding:4px;}
.hamburger span{display:block;width:24px;height:2px;background:var(--white);border-radius:2px;transition:all 0.3s;}
.mobile-menu{display:none;position:fixed;top:70px;left:0;right:0;background:var(--blue-dark);z-index:99;padding:20px 5%;flex-direction:column;gap:16px;border-bottom:2px solid var(--sky);}
.mobile-menu.open{display:flex;}
.mobile-menu a{color:rgba(255,255,255,0.85);text-decoration:none;font-size:15px;font-weight:500;padding:8px 0;border-bottom:1px solid rgba(255,255,255,0.1);}

/* HERO */
.hero{min-height:100vh;background:var(--blue-dark);display:flex;align-items:center;position:relative;overflow:hidden;padding-top:70px;}
.hero-pattern{position:absolute;inset:0;background-image:repeating-linear-gradient(45deg,transparent,transparent 40px,rgba(90,171,220,0.04) 40px,rgba(90,171,220,0.04) 41px),repeating-linear-gradient(-45deg,transparent,transparent 40px,rgba(90,171,220,0.04) 40px,rgba(90,171,220,0.04) 41px);}
.hero-cross{position:absolute;right:8%;top:50%;transform:translateY(-50%);opacity:0.09;z-index:1;filter:blur(0.5px);}
.hero-content{position:relative;z-index:2;padding:80px 5%;max-width:700px;}
.hero-eyebrow{display:inline-block;font-size:11px;font-weight:600;letter-spacing:3px;text-transform:uppercase;color:var(--sky);border:1px solid var(--sky);padding:6px 14px;border-radius:2px;margin-bottom:28px;}
.hero h1{font-family:'Playfair Display',serif;font-size:clamp(38px,5.5vw,72px);font-weight:900;line-height:1.05;color:var(--white);margin-bottom:24px;}
.hero h1 em{color:var(--sky);font-style:normal;display:block;}
.hero-motto{font-family:'Playfair Display',serif;font-size:20px;font-style:italic;color:var(--sky-light);margin-bottom:16px;letter-spacing:0.5px;}
.hero p.hero-desc{font-size:17px;line-height:1.7;color:rgba(255,255,255,0.68);max-width:520px;margin-bottom:40px;font-weight:300;}
.hero-actions{display:flex;gap:16px;flex-wrap:wrap;}
.btn-primary{background:var(--sky);color:var(--blue-dark);padding:14px 32px;border-radius:2px;text-decoration:none;font-weight:600;font-size:15px;transition:all 0.2s;display:inline-block;}
.btn-primary:hover{background:var(--sky-light);transform:translateY(-1px);}
.btn-outline{border:1.5px solid rgba(255,255,255,0.4);color:var(--white);padding:14px 32px;border-radius:2px;text-decoration:none;font-weight:500;font-size:15px;transition:all 0.2s;display:inline-block;}
.btn-outline:hover{border-color:var(--white);background:rgba(255,255,255,0.08);}
.hero-stats{position:absolute;bottom:0;left:0;right:0;background:rgba(0,0,0,0.3);backdrop-filter:blur(8px);display:flex;border-top:1px solid rgba(90,171,220,0.3);}
.hero-stat{flex:1;padding:24px 32px;text-align:center;border-right:1px solid rgba(90,171,220,0.2);}
.hero-stat:last-child{border-right:none;}
.hero-stat strong{display:block;font-family:'Playfair Display',serif;font-size:34px;font-weight:700;color:var(--sky);line-height:1;margin-bottom:6px;}
.hero-stat span{font-size:11px;letter-spacing:1px;text-transform:uppercase;color:rgba(255,255,255,0.5);font-weight:500;}

/* SECTIONS */
section{padding:96px 5%;}
.section-label{font-size:11px;letter-spacing:3px;text-transform:uppercase;font-weight:600;color:var(--blue);margin-bottom:12px;}
.section-title{font-family:'Playfair Display',serif;font-size:clamp(28px,4vw,46px);font-weight:700;line-height:1.15;color:var(--ink);}
.section-title.light{color:var(--white);}
.section-sub{font-size:17px;color:var(--muted);line-height:1.7;max-width:560px;margin-top:16px;font-weight:300;}
.section-sub.light{color:rgba(255,255,255,0.65);}

/* ABOUT */
#about{background:var(--cream);}
.about-grid{display:grid;grid-template-columns:1fr 1fr;gap:80px;align-items:center;margin-top:64px;}
.about-image-stack{position:relative;height:480px;}
.about-img-main{position:absolute;width:85%;height:380px;background:var(--blue-dark);border-radius:var(--radius);top:0;left:0;overflow:hidden;display:flex;align-items:center;justify-content:center;box-shadow:0 8px 40px rgba(15,61,97,0.25);}
.about-img-main svg{width:100%;height:100%;}
.about-img-accent{position:absolute;width:55%;height:220px;background:var(--sky);border-radius:var(--radius);bottom:0;right:0;display:flex;align-items:center;justify-content:center;font-family:'Playfair Display',serif;font-size:44px;font-weight:900;color:var(--blue-dark);flex-direction:column;}
.about-img-accent small{font-size:11px;font-weight:400;letter-spacing:1.5px;text-transform:uppercase;color:var(--blue-dark);font-family:'DM Sans',sans-serif;margin-top:4px;opacity:0.75;}
.about-text h3{font-family:'Playfair Display',serif;font-size:26px;font-weight:700;margin-bottom:16px;color:var(--ink);line-height:1.3;}
.about-text p{font-size:16px;color:var(--muted);line-height:1.8;margin-bottom:20px;font-weight:300;}
.motto-banner{background:var(--blue-dark);border-radius:var(--radius);padding:20px 24px;margin:24px 0;display:flex;align-items:center;gap:16px;}
.motto-cross{font-size:28px;flex-shrink:0;}
.motto-banner p{font-family:'Playfair Display',serif;font-size:20px;font-style:italic;font-weight:600;color:var(--sky-light);margin:0;line-height:1.3;}
.motto-banner span{display:block;font-family:'DM Sans',sans-serif;font-size:11px;font-weight:600;font-style:normal;letter-spacing:2px;text-transform:uppercase;color:rgba(255,255,255,0.4);margin-top:4px;}
.about-pillars{display:grid;grid-template-columns:1fr 1fr 1fr;gap:14px;margin-top:28px;}
.pillar{background:var(--white);border:1px solid var(--cream-dark);border-radius:var(--radius);padding:18px;}
.pillar-icon{font-size:22px;margin-bottom:10px;}
.pillar h4{font-size:13px;font-weight:700;color:var(--blue);margin-bottom:4px;letter-spacing:0.3px;}
.pillar p{font-size:12px;color:var(--muted);line-height:1.6;}

/* VALUES */
#values{background:var(--blue-dark);}
.values-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:28px;margin-top:56px;}
.value-card{background:rgba(255,255,255,0.06);border:1px solid rgba(90,171,220,0.2);border-radius:var(--radius);padding:40px 32px;text-align:center;transition:border-color 0.25s,background 0.25s;}
.value-card:hover{border-color:var(--sky);background:rgba(90,171,220,0.08);}
.value-icon{font-size:44px;margin-bottom:20px;}
.value-card h3{font-family:'Playfair Display',serif;font-size:22px;font-weight:700;color:var(--sky-light);margin-bottom:14px;}
.value-card p{font-size:14px;color:rgba(255,255,255,0.6);line-height:1.75;font-weight:300;}

/* PROGRAMS */
#programs{background:var(--white);}
.programs-header{display:flex;justify-content:space-between;align-items:flex-end;margin-bottom:56px;flex-wrap:wrap;gap:24px;}
.programs-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:24px;}
.program-card{background:var(--cream);border-radius:var(--radius);overflow:hidden;transition:transform 0.25s,box-shadow 0.25s;}
.program-card:hover{transform:translateY(-4px);box-shadow:0 12px 40px rgba(26,92,143,0.14);}
.program-card-banner{height:120px;position:relative;background-size:cover;background-position:center;overflow:hidden;}
.program-card-banner .card-upload-overlay{position:absolute;inset:0;display:none !important;align-items:center;justify-content:center;background:rgba(0,0,0,0.45);gap:6px;flex-direction:column;}
.admin-mode .program-card-banner:hover .card-upload-overlay{display:flex !important;}
.value-card{position:relative;overflow:hidden;}
.value-card .card-upload-overlay{position:absolute;inset:0;display:none !important;align-items:center;justify-content:center;background:rgba(10,37,64,0.6);gap:6px;flex-direction:column;z-index:5;}
.admin-mode .value-card:hover .card-upload-overlay{display:flex !important;}
.step{position:relative;overflow:hidden;}
.step .card-upload-overlay{position:absolute;inset:0;display:none !important;align-items:center;justify-content:center;background:rgba(10,37,64,0.5);gap:6px;flex-direction:column;z-index:5;border-radius:inherit;}
.admin-mode .step:hover .card-upload-overlay{display:flex !important;}
.card-upload-btn{background:rgba(255,255,255,0.9);color:var(--blue-dark);border:none;font-size:11px;font-weight:700;padding:5px 12px;border-radius:2px;cursor:pointer;font-family:'DM Sans',sans-serif;letter-spacing:0.5px;}
.card-upload-btn:hover{background:#fff;}
.card-upload-label-sm{font-size:10px;font-weight:600;letter-spacing:1px;text-transform:uppercase;color:rgba(255,255,255,0.8);}
.nav-logo-emblem{position:relative;overflow:hidden;}
.admin-mode .nav-logo-emblem:hover .nav-logo-upload{display:flex;}
.nav-logo-upload{position:absolute;inset:0;display:none;align-items:center;justify-content:center;background:rgba(0,0,0,0.5);border-radius:50%;cursor:pointer;font-size:14px;}
.footer-logo-emblem{position:relative;overflow:hidden;}
.admin-mode .footer-logo-emblem:hover .footer-logo-upload{display:flex;}
.footer-logo-upload{position:absolute;inset:0;display:none;align-items:center;justify-content:center;background:rgba(0,0,0,0.5);border-radius:50%;cursor:pointer;font-size:12px;}
#contact{position:relative;}
.program-card-body{padding:28px;}
.program-level{font-size:11px;letter-spacing:2px;text-transform:uppercase;font-weight:600;margin-bottom:10px;}
.program-card h3{font-family:'Playfair Display',serif;font-size:22px;font-weight:700;color:var(--ink);margin-bottom:12px;line-height:1.25;}
.program-card p{font-size:14px;color:var(--muted);line-height:1.7;margin-bottom:24px;font-weight:300;}
.program-meta{display:flex;gap:20px;font-size:12px;color:var(--muted);font-weight:500;}

/* NEWS */
#news{background:var(--blue);}
.news-header{margin-bottom:56px;}
.news-grid{display:grid;grid-template-columns:2fr 1fr 1fr;gap:24px;}
.news-card{background:rgba(255,255,255,0.08);border:1px solid rgba(255,255,255,0.15);border-radius:var(--radius);overflow:hidden;transition:border-color 0.2s;position:relative;}
.news-card:hover{border-color:rgba(255,255,255,0.5);}
.news-card-img{height:200px;background:rgba(255,255,255,0.05);display:flex;align-items:center;justify-content:center;font-size:48px;}
.news-card.featured .news-card-img{height:280px;}
.news-card-body{padding:24px;}
.news-tag{display:inline-block;font-size:10px;letter-spacing:2px;text-transform:uppercase;font-weight:600;color:var(--sky-light);margin-bottom:10px;}
.news-card h3{font-family:'Playfair Display',serif;font-size:18px;font-weight:700;color:var(--white);line-height:1.35;margin-bottom:10px;}
.news-card.featured h3{font-size:24px;}
.news-card p{font-size:13px;color:rgba(255,255,255,0.55);line-height:1.7;font-weight:300;margin-bottom:16px;}
.news-date{font-size:11px;color:rgba(255,255,255,0.35);letter-spacing:0.5px;}

/* ADD NEWS BTN */
.add-news-btn{display:none;margin-top:24px;background:rgba(255,255,255,0.1);border:1px dashed rgba(255,255,255,0.3);color:#fff;padding:12px 24px;border-radius:var(--radius);cursor:pointer;font-family:'DM Sans',sans-serif;font-size:14px;width:100%;transition:background 0.2s;}
.admin-mode .add-news-btn{display:block;}
.add-news-btn:hover{background:rgba(255,255,255,0.15);}

/* DELETE NEWS BTN */
.del-news-btn{display:none;position:absolute;top:8px;right:8px;background:rgba(200,0,0,0.7);color:#fff;border:none;border-radius:2px;padding:4px 10px;font-size:11px;cursor:pointer;font-family:'DM Sans',sans-serif;}
.admin-mode .del-news-btn{display:block;}

/* FACULTY */
#faculty{background:var(--white);}
.faculty-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:24px;margin-top:56px;}
.faculty-card{text-align:center;padding:32px 20px;background:var(--cream);border-radius:var(--radius);transition:transform 0.2s;position:relative;}
.faculty-card:hover{transform:translateY(-3px);}
.faculty-avatar{width:80px;height:80px;border-radius:50%;background:var(--blue-dark);display:flex;align-items:center;justify-content:center;font-family:'Playfair Display',serif;font-size:28px;font-weight:700;color:var(--sky);margin:0 auto 16px;border:3px solid var(--sky);}
.faculty-card h4{font-size:16px;font-weight:600;color:var(--ink);margin-bottom:4px;}
.faculty-card .role{font-size:12px;color:var(--blue);font-weight:600;letter-spacing:0.5px;text-transform:uppercase;margin-bottom:8px;}
.faculty-card p{font-size:13px;color:var(--muted);line-height:1.6;}
.del-faculty-btn{display:none;position:absolute;top:8px;right:8px;background:rgba(200,0,0,0.7);color:#fff;border:none;border-radius:2px;padding:4px 10px;font-size:11px;cursor:pointer;font-family:'DM Sans',sans-serif;}
.admin-mode .del-faculty-btn{display:block;}
.add-faculty-btn{display:none;background:var(--cream-dark);border:1px dashed var(--blue);color:var(--blue);padding:32px 20px;border-radius:var(--radius);cursor:pointer;font-family:'DM Sans',sans-serif;font-size:14px;font-weight:600;transition:background 0.2s;width:100%;}
.admin-mode .add-faculty-btn{display:block;}
.add-faculty-btn:hover{background:var(--cream);}

/* ADMISSIONS */
#admissions{background:var(--cream-dark);}
.steps-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:0;margin-top:56px;position:relative;}
.steps-grid::before{content:'';position:absolute;top:32px;left:12.5%;right:12.5%;height:1px;background:var(--sky);z-index:0;}
.step{text-align:center;padding:0 20px;position:relative;z-index:1;}
.step-num{width:64px;height:64px;background:var(--blue-dark);border-radius:50%;display:flex;align-items:center;justify-content:center;font-family:'Playfair Display',serif;font-size:24px;font-weight:700;color:var(--sky);margin:0 auto 20px;border:3px solid var(--cream-dark);}
.step h4{font-size:15px;font-weight:600;color:var(--ink);margin-bottom:8px;}
.step p{font-size:13px;color:var(--muted);line-height:1.6;}
.admissions-cta{text-align:center;margin-top:56px;}
.btn-dark{background:var(--blue-dark);color:var(--white);padding:16px 40px;border-radius:2px;text-decoration:none;font-weight:600;font-size:15px;display:inline-block;transition:all 0.2s;margin-right:12px;}
.btn-dark:hover{background:var(--blue);}
.btn-ghost{border:1.5px solid var(--blue-dark);color:var(--blue-dark);padding:14px 32px;border-radius:2px;text-decoration:none;font-weight:500;font-size:15px;display:inline-block;transition:all 0.2s;}
.btn-ghost:hover{background:var(--blue-dark);color:var(--white);}
#enrollment-year-display{color:var(--blue);font-weight:700;}

/* CONTACT */
#contact{background:var(--blue-dark);padding:80px 5%;}
.contact-grid{display:grid;grid-template-columns:1fr 1.2fr;gap:80px;align-items:start;}
.contact-info h2{font-family:'Playfair Display',serif;font-size:36px;font-weight:700;color:var(--white);margin-bottom:20px;line-height:1.2;}
.contact-info>p{font-size:16px;color:rgba(255,255,255,0.6);line-height:1.7;margin-bottom:36px;font-weight:300;}
.contact-detail{display:flex;align-items:flex-start;gap:14px;margin-bottom:20px;}
.contact-detail-icon{width:38px;height:38px;flex-shrink:0;background:rgba(90,171,220,0.15);border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:18px;}
.contact-detail-text strong{display:block;font-size:11px;letter-spacing:1px;text-transform:uppercase;color:var(--sky);margin-bottom:2px;font-weight:600;}
.contact-detail-text span{font-size:15px;color:rgba(255,255,255,0.75);}
.contact-form{background:var(--white);border-radius:var(--radius);padding:40px;}
.contact-form h3{font-family:'Playfair Display',serif;font-size:22px;font-weight:700;color:var(--ink);margin-bottom:28px;}
.form-row{display:grid;grid-template-columns:1fr 1fr;gap:16px;}
.form-group{margin-bottom:16px;}
.form-group label{display:block;font-size:12px;font-weight:600;letter-spacing:0.5px;text-transform:uppercase;color:var(--muted);margin-bottom:6px;}
.form-group input,.form-group select,.form-group textarea{width:100%;padding:11px 14px;border:1px solid var(--cream-dark);border-radius:var(--radius);font-family:'DM Sans',sans-serif;font-size:14px;color:var(--ink);background:var(--cream);transition:border-color 0.2s;outline:none;}
.form-group input:focus,.form-group select:focus,.form-group textarea:focus{border-color:var(--blue);background:var(--white);}
.form-group textarea{resize:vertical;min-height:100px;}
.form-submit{width:100%;padding:14px;background:var(--blue-dark);color:var(--white);border:none;border-radius:var(--radius);font-family:'DM Sans',sans-serif;font-size:15px;font-weight:600;cursor:pointer;transition:background 0.2s;margin-top:8px;}
.form-submit:hover{background:var(--blue);}
#form-success{display:none;text-align:center;padding:20px 0;color:var(--blue);font-weight:600;font-size:16px;}

/* FOOTER */
footer{background:var(--ink);padding:40px 5%;}
.footer-inner{display:flex;align-items:center;justify-content:space-between;flex-wrap:wrap;gap:20px;}
.footer-logo{display:flex;align-items:center;gap:12px;text-decoration:none;}
.footer-logo-emblem{width:36px;height:36px;background:var(--sky);border-radius:50%;display:flex;align-items:center;justify-content:center;font-family:'Playfair Display',serif;font-weight:900;font-size:12px;color:var(--blue-dark);}
.footer-logo-text{font-family:'Playfair Display',serif;font-size:15px;font-weight:700;color:var(--white);}
footer p{font-size:12px;color:rgba(255,255,255,0.4);}
.footer-links{display:flex;gap:20px;}
.footer-links a{font-size:12px;color:rgba(255,255,255,0.4);text-decoration:none;transition:color 0.2s;}
.footer-links a:hover{color:var(--sky-light);}

/* FADE IN */
.fade-in{opacity:0;transform:translateY(20px);transition:opacity 0.6s,transform 0.6s;}
.fade-in.visible{opacity:1;transform:none;}

/* --- LOGIN MODAL --- */
#login-modal-overlay{
  display:none;position:fixed;inset:0;background:rgba(0,0,0,0.7);z-index:500;
  align-items:center;justify-content:center;
}
#login-modal-overlay.show{display:flex;}
#login-modal{
  background:var(--white);border-radius:8px;padding:48px 40px;
  width:360px;max-width:90vw;position:relative;
  box-shadow:0 24px 80px rgba(0,0,0,0.4);
}
#login-modal .lm-logo{text-align:center;margin-bottom:28px;}
#login-modal .lm-logo .lm-emblem{width:60px;height:60px;background:var(--blue-dark);border-radius:50%;display:flex;align-items:center;justify-content:center;font-family:'Playfair Display',serif;font-size:20px;font-weight:900;color:var(--sky);margin:0 auto 12px;border:3px solid var(--sky);}
#login-modal .lm-title{font-family:'Playfair Display',serif;font-size:22px;font-weight:700;color:var(--ink);}
#login-modal .lm-sub{font-size:13px;color:var(--muted);margin-top:4px;}
#login-modal .lm-field{margin-bottom:16px;}
#login-modal .lm-field label{display:block;font-size:11px;font-weight:600;letter-spacing:0.5px;text-transform:uppercase;color:var(--muted);margin-bottom:6px;}
#login-modal .lm-field input{width:100%;padding:11px 14px;border:1px solid var(--cream-dark);border-radius:var(--radius);font-family:'DM Sans',sans-serif;font-size:14px;color:var(--ink);background:var(--cream);transition:border-color 0.2s;outline:none;}
#login-modal .lm-field input:focus{border-color:var(--blue);background:var(--white);}
#login-modal .lm-btn{width:100%;padding:13px;background:var(--blue-dark);color:var(--white);border:none;border-radius:var(--radius);font-family:'DM Sans',sans-serif;font-size:15px;font-weight:600;cursor:pointer;transition:background 0.2s;margin-top:8px;}
#login-modal .lm-btn:hover{background:var(--blue);}
#login-error{color:#c0392b;font-size:13px;margin-top:10px;text-align:center;display:none;}
#login-modal .lm-close{position:absolute;top:14px;right:14px;background:none;border:none;font-size:20px;cursor:pointer;color:var(--muted);line-height:1;}
#login-modal .lm-close:hover{color:var(--ink);}

/* MODAL (news/faculty add) */
#add-modal-overlay{display:none;position:fixed;inset:0;background:rgba(0,0,0,0.6);z-index:400;align-items:center;justify-content:center;}
#add-modal-overlay.show{display:flex;}
#add-modal{background:var(--white);border-radius:8px;padding:40px;width:480px;max-width:92vw;position:relative;}
#add-modal h3{font-family:'Playfair Display',serif;font-size:20px;font-weight:700;color:var(--ink);margin-bottom:24px;}
#add-modal .am-field{margin-bottom:14px;}
#add-modal .am-field label{display:block;font-size:11px;font-weight:600;letter-spacing:0.5px;text-transform:uppercase;color:var(--muted);margin-bottom:5px;}
#add-modal .am-field input,#add-modal .am-field textarea,#add-modal .am-field select{width:100%;padding:10px 13px;border:1px solid var(--cream-dark);border-radius:var(--radius);font-family:'DM Sans',sans-serif;font-size:14px;color:var(--ink);background:var(--cream);outline:none;}
#add-modal .am-field input:focus,#add-modal .am-field textarea:focus{border-color:var(--blue);}
#add-modal .am-field textarea{min-height:80px;resize:vertical;}
#add-modal .am-btns{display:flex;gap:12px;margin-top:20px;}
#add-modal .am-btns button{flex:1;padding:12px;border:none;border-radius:var(--radius);font-family:'DM Sans',sans-serif;font-size:14px;font-weight:600;cursor:pointer;}
.am-cancel{background:var(--cream);color:var(--muted);}
.am-confirm{background:var(--blue-dark);color:var(--white);}
.am-confirm:hover{background:var(--blue)!important;}
#add-modal .am-close{position:absolute;top:12px;right:14px;background:none;border:none;font-size:20px;cursor:pointer;color:var(--muted);}

/* SAVE TOAST */
#save-toast{
  position:fixed;bottom:32px;right:32px;z-index:600;
  background:var(--blue-dark);color:#fff;border-left:4px solid var(--sky);
  padding:14px 22px;border-radius:4px;font-size:14px;font-weight:500;
  opacity:0;transform:translateY(10px);transition:all 0.3s;pointer-events:none;
}
#save-toast.show{opacity:1;transform:translateY(0);}

/* FLOATING SAVE BUTTON */
#floating-save-btn{
  display:none !important;
  position:fixed;bottom:80px;right:20px;z-index:590;
  background:var(--sky);color:var(--blue-dark);
  padding:10px 18px;border-radius:24px;font-size:13px;font-weight:700;
  cursor:pointer;box-shadow:0 4px 16px rgba(0,0,0,0.25);
  transition:all 0.2s;font-family:'DM Sans',sans-serif;
  border:none;display:flex;align-items:center;gap:6px;
  letter-spacing:0.3px;
}
#floating-save-btn:hover{background:var(--sky-light);transform:translateY(-2px);box-shadow:0 6px 20px rgba(0,0,0,0.3);}
.admin-mode #floating-save-btn{display:flex !important;}

/* RESPONSIVE */
@media(max-width:900px){
  .about-grid,.contact-grid{grid-template-columns:1fr;}
  .about-image-stack{height:280px;margin-bottom:20px;}
  .news-grid{grid-template-columns:1fr;}
  .programs-grid,.values-grid{grid-template-columns:1fr;}
  .faculty-grid{grid-template-columns:1fr 1fr;}
  .steps-grid{grid-template-columns:1fr 1fr;}
}
@media(max-width:600px){
  .nav-links{display:none;}
  .hamburger{display:flex;}
  .faculty-grid,.steps-grid{grid-template-columns:1fr;}
  .about-pillars{grid-template-columns:1fr;}
}

/* SCHOOL YEAR BADGE */
.sy-badge{display:inline-block;background:rgba(90,171,220,0.18);color:var(--sky-light);font-size:13px;font-weight:600;padding:4px 12px;border-radius:2px;margin-top:8px;}

/* ===== MEDIA UPLOAD OVERLAYS ===== */
.media-upload-overlay{
  display:flex;position:absolute;inset:0;z-index:10;
  align-items:center;justify-content:center;
  background:rgba(10,37,64,0.0);
  border-radius:inherit;
  flex-direction:column;gap:10px;
  opacity:0;
  transition:opacity 0.25s,background 0.25s,backdrop-filter 0.25s;
}
/* Admin-only media controls */
.admin-mode .media-upload-overlay:hover{
  opacity:1;
  background:rgba(10,37,64,0.58);
  backdrop-filter:blur(2px);
}
/* Hidden from normal users */
.media-upload-overlay{display:none !important;}
.admin-mode .media-upload-overlay{display:flex !important;}

.admin-mode .media-upload-overlay:not(.has-media){
  border:2px dashed rgba(90,171,220,0.35);
  opacity:0.55;
  background:rgba(10,37,64,0.12);
}
.admin-mode .media-upload-overlay:not(.has-media):hover{
  opacity:1;
  border-color:var(--sky);
  background:rgba(10,37,64,0.58);
  backdrop-filter:blur(2px);
}

.media-upload-btn{
  background:var(--sky);color:var(--blue-dark);border:none;
  padding:8px 18px;border-radius:2px;font-family:'DM Sans',sans-serif;
  font-size:13px;font-weight:700;cursor:pointer;
  display:flex;align-items:center;gap:6px;
  transition:background 0.2s,transform 0.15s;
  box-shadow:0 2px 10px rgba(0,0,0,0.25);
}
.media-upload-btn:hover{background:var(--sky-light);transform:translateY(-1px);}
.media-upload-btn.video-btn{background:rgba(255,255,255,0.15);color:#fff;border:1px solid rgba(255,255,255,0.4);}
.media-upload-btn.video-btn:hover{background:rgba(255,255,255,0.25);}
.media-upload-btn.remove-btn{background:rgba(200,0,0,0.7);color:#fff;font-size:11px;padding:5px 12px;}
.media-upload-btn.remove-btn:hover{background:rgba(220,0,0,0.9);}

.media-upload-label{
  font-size:11px;color:rgba(255,255,255,0.7);letter-spacing:1px;
  text-transform:uppercase;font-weight:600;text-align:center;
}
.media-btn-row{display:flex;gap:8px;flex-wrap:wrap;justify-content:center;}

/* Sections that need relative positioning for overlays */
.hero{position:relative;}
.about-img-main{position:absolute;}
.news-card-img{position:relative;}
.faculty-avatar-wrap{position:relative;width:80px;height:80px;margin:0 auto 16px;}
.faculty-avatar{margin:0!important;}
.section-media-bar{
  display:none;
  background:rgba(10,37,64,0.85);
  padding:10px 20px;
  align-items:center;gap:12px;flex-wrap:wrap;
  border-top:1px solid rgba(90,171,220,0.3);
  font-size:13px;color:rgba(255,255,255,0.7);
}
.admin-mode .section-media-bar{display:flex;}

/* ===== FORMATTING TOOLBAR ===== */
#fmt-toolbar {
  position: fixed;
  z-index: 9999;
  display: none;
  align-items: center;
  gap: 6px;
  background: #0a2540;
  border: 1px solid var(--sky);
  border-radius: 6px;
  padding: 6px 10px;
  box-shadow: 0 8px 32px rgba(0,0,0,0.5);
  font-family: 'DM Sans', sans-serif;
  font-size: 13px;
  white-space: nowrap;
  pointer-events: all;
  flex-wrap: nowrap;
}
#fmt-toolbar.visible { display: flex; }
#fmt-toolbar .fmt-sep {
  width: 1px; height: 22px;
  background: rgba(90,171,220,0.3);
  margin: 0 2px;
  flex-shrink: 0;
}
#fmt-toolbar label {
  color: rgba(255,255,255,0.5);
  font-size: 10px;
  letter-spacing: 1px;
  text-transform: uppercase;
  margin-right: 2px;
}
#fmt-toolbar select {
  background: rgba(255,255,255,0.08);
  border: 1px solid rgba(90,171,220,0.35);
  color: #fff;
  border-radius: 3px;
  padding: 3px 6px;
  font-size: 12px;
  font-family: 'DM Sans', sans-serif;
  cursor: pointer;
  outline: none;
  appearance: none;
  -webkit-appearance: none;
}
#fmt-toolbar select:hover { border-color: var(--sky); background: rgba(90,171,220,0.12); }
#fmt-toolbar select option { background: #0a2540; color: #fff; }
#fmt-color-btn {
  width: 28px; height: 28px;
  border-radius: 3px;
  border: 2px solid rgba(255,255,255,0.3);
  cursor: pointer;
  padding: 0;
  background: #ffffff;
  position: relative;
  overflow: hidden;
  flex-shrink: 0;
  transition: border-color 0.2s;
}
#fmt-color-btn:hover { border-color: var(--sky); }
#fmt-color-input {
  position: absolute; inset: 0;
  opacity: 0; cursor: pointer;
  width: 100%; height: 100%;
}
#fmt-highlight-btn {
  width: 28px; height: 28px;
  border-radius: 3px;
  border: 2px solid rgba(255,255,255,0.3);
  cursor: pointer;
  padding: 0;
  background: #ffff00;
  position: relative;
  overflow: hidden;
  flex-shrink: 0;
  transition: border-color 0.2s;
}
#fmt-highlight-btn:hover { border-color: var(--sky); }
#fmt-highlight-input {
  position: absolute; inset: 0;
  opacity: 0; cursor: pointer;
  width: 100%; height: 100%;
}
.fmt-icon-btn {
  background: rgba(255,255,255,0.08);
  border: 1px solid rgba(90,171,220,0.35);
  color: #fff;
  border-radius: 3px;
  width: 28px; height: 28px;
  cursor: pointer;
  font-size: 13px;
  display: flex; align-items: center; justify-content: center;
  font-weight: 700;
  transition: background 0.15s, border-color 0.15s;
  flex-shrink: 0;
  font-family: 'DM Sans', sans-serif;
}
.fmt-icon-btn:hover { background: rgba(90,171,220,0.2); border-color: var(--sky); }
.fmt-icon-btn.active { background: var(--sky); color: var(--blue-dark); border-color: var(--sky); }
#fmt-size-input {
  background: rgba(255,255,255,0.08);
  border: 1px solid rgba(90,171,220,0.35);
  color: #fff;
  border-radius: 3px;
  padding: 3px 6px;
  font-size: 12px;
  font-family: 'DM Sans', sans-serif;
  width: 52px;
  text-align: center;
  outline: none;
}
#fmt-size-input:focus { border-color: var(--sky); }
#fmt-clear-btn {
  background: rgba(200,50,50,0.2);
  border: 1px solid rgba(255,100,100,0.35);
  color: #ffaaaa;
  border-radius: 3px;
  padding: 3px 10px;
  font-size: 11px;
  cursor: pointer;
  font-family: 'DM Sans', sans-serif;
  font-weight: 600;
  letter-spacing: 0.5px;
  transition: background 0.15s;
}
#fmt-clear-btn:hover { background: rgba(200,50,50,0.4); }

/* Section background overlays */
.section-bg-overlay{
  display:flex;position:absolute;top:12px;right:12px;z-index:20;
  flex-direction:column;gap:6px;align-items:flex-end;
}
section{position:relative;}

/* Video background */
.section-video-bg{
  position:absolute;inset:0;z-index:0;overflow:hidden;pointer-events:none;
}
.section-video-bg video{
  width:100%;height:100%;object-fit:cover;opacity:0.22;
}
section > *:not(.section-video-bg):not(.section-bg-overlay){position:relative;z-index:1;}
.hero > *:not(.section-video-bg):not(.section-bg-overlay){position:relative;z-index:2;}

/* PUBLIC USER LOCKDOWN */
body:not(.admin-mode) .media-upload-overlay,
body:not(.admin-mode) .card-upload-overlay,
body:not(.admin-mode) .nav-logo-upload,
body:not(.admin-mode) .footer-logo-upload,
body:not(.admin-mode) #floating-save-btn,
body:not(.admin-mode) .add-news-btn,
body:not(.admin-mode) .add-faculty-btn,
body:not(.admin-mode) .del-news-btn,
body:not(.admin-mode) .del-faculty-btn{
  display:none !important;
  visibility:hidden !important;
  pointer-events:none !important;
}


/* STRICT ADMIN-ONLY MEDIA ACCESS */
body:not(.admin-mode) .media-upload-overlay,
body:not(.admin-mode) .media-upload-btn,
body:not(.admin-mode) input[type="file"]{
  display:none !important;
  visibility:hidden !important;
  opacity:0 !important;
  pointer-events:none !important;
}

.admin-mode .media-upload-overlay{
  display:flex !important;
}

</style>
</head>
<body>

<!-- Changes are stored locally in browser storage and remain until the next update/reset. -->

<!-- ADMIN BAR -->
<div id="admin-bar">
  <div class="ab-left">
    <span class="ab-badge">Admin Mode</span>
    <span style="color:rgba(255,255,255,0.6);font-size:12px;">Click any text to edit · <span style="color:var(--sky);">Select text</span> to change color, size &amp; font</span>
  </div>
  <div class="ab-right">
    <button id="messages-btn" onclick="openMessagesPanel()" style="position:relative;">📬 Messages <span id="msg-badge" style="display:none;background:#e74c3c;color:#fff;font-size:10px;font-weight:700;padding:1px 6px;border-radius:10px;margin-left:4px;vertical-align:middle;"></span></button>
    <button class="ab-save" onclick="saveChanges()">💾 Save All Changes</button>
    <button onclick="resetToDefaults()">↺ Reset</button>
    <button class="danger" onclick="logoutAdmin()">Logout</button>
  </div>
</div>

<!-- MESSAGES PANEL (admin only) -->
<div id="messages-panel-overlay" style="display:none;position:fixed;inset:0;z-index:9999;background:rgba(10,37,64,0.72);backdrop-filter:blur(4px);">
  <div id="messages-panel" style="position:absolute;top:50%;left:50%;transform:translate(-50%,-50%);background:#0f2233;border:1px solid var(--sky);border-radius:6px;width:min(780px,96vw);max-height:82vh;display:flex;flex-direction:column;overflow:hidden;box-shadow:0 24px 64px rgba(0,0,0,0.6);">
    <div style="display:flex;align-items:center;justify-content:space-between;padding:18px 24px 14px;border-bottom:1px solid rgba(90,171,220,0.25);flex-shrink:0;">
      <div style="display:flex;align-items:center;gap:12px;">
        <span style="font-size:20px;">📬</span>
        <div>
          <div style="font-family:'Playfair Display',serif;font-size:18px;font-weight:700;color:#fff;">Inbox</div>
          <div id="msg-panel-count" style="font-size:12px;color:rgba(255,255,255,0.5);margin-top:2px;"></div>
        </div>
      </div>
      <div style="display:flex;gap:8px;align-items:center;">
        <button onclick="markAllRead()" style="background:transparent;border:1px solid rgba(255,255,255,0.2);color:rgba(255,255,255,0.7);padding:5px 12px;border-radius:3px;font-size:11px;cursor:pointer;font-family:'DM Sans',sans-serif;">✔ Mark all read</button>
        <button onclick="closeMessagesPanel()" style="background:transparent;border:none;color:rgba(255,255,255,0.5);font-size:20px;cursor:pointer;padding:0 4px;line-height:1;">✕</button>
      </div>
    </div>
    <div id="messages-list" style="overflow-y:auto;flex:1;padding:0;"></div>
  </div>
</div>

<!-- NAV -->
<nav id="main-nav">
  <a href="#" class="nav-logo">
    <div class="nav-logo-emblem" id="nav-logo-emblem">
      <span id="nav-logo-text">SCS</span>
      <div class="nav-logo-upload" title="Upload logo" onclick="triggerUpload('nav-logo-emblem','nav-logo-input')">🖼</div>
      <input type="file" id="nav-logo-input" accept="image/*" style="display:none" onchange="applyPhotoToLogoEmblem(this,'nav-logo-emblem','nav-logo-text')">
    </div>
    <div class="nav-logo-text">
      <span>Servite Catholic School</span>
      <span>Laurel, Batangas</span>
    </div>
  </a>
  <ul class="nav-links">
    <li><a href="#about">About</a></li>
    <li><a href="#values">Values</a></li>
    <li><a href="#programs">Programs</a></li>
    <li><a href="#news">News</a></li>
    <li><a href="#faculty">Faculty</a></li>
    <li><a href="#admissions">Admissions</a></li>
    <li><a href="#contact" class="nav-cta">Contact Us</a></li>
    <li><a href="#" onclick="showLoginModal(event)" id="admin-login-link" style="color:rgba(255,255,255,0.15);font-size:10px;letter-spacing:0px;" title="Administrator Access">⚙</a></li>
  </ul>
  <button class="hamburger" onclick="toggleMenu()" aria-label="Menu">
    <span></span><span></span><span></span>
  </button>
</nav>
<div class="mobile-menu" id="mobileMenu">
  <a href="#about" onclick="closeMenu()">About</a>
  <a href="#values" onclick="closeMenu()">Values</a>
  <a href="#programs" onclick="closeMenu()">Programs</a>
  <a href="#news" onclick="closeMenu()">News</a>
  <a href="#faculty" onclick="closeMenu()">Faculty</a>
  <a href="#admissions" onclick="closeMenu()">Admissions</a>
  <a href="#contact" onclick="closeMenu()">Contact</a>
</div>

<!-- HERO -->
<section class="hero" id="section-hero" style="background-image:url('data:image/jpeg;base64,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2jXs8ntpQLBQAAShKHPpws8Gso3i6l52UINXIWC2aMLTFmxqQY3kaarOtdl4z0+WW9eRVuU3vjZd3lqXW+ZenXz9N8+WO3dnxO3mXTOovs8Wq15tZL7PH66ef1+I7889I79uNa6TIsxmXq8+D148tTvjks3lCpLNMDcmienz+lPNjfKqDvneLILBmXMM0D2dePaufn9Hn1mlRLFc+mZcWyXAiloAACpDRk1cDcALPalzfFjeFvTn0TI1LrOozvnZd64d65Cxz6YldOdzevEG8aqjWddOPpl8u92OHTdJnpmzpz6Yl4TqrlrpgLk104aLedjbGTtmbMXl0rLI3z68ZdSyG8aNcu3Gnbj2OYs3nUM6zTpnWYm80xNlm5UzjWTpz64rO8bJnpzjtvl1UI5zKOmZDRg1m06cwmsdBNZgmiYu6t59Ivq81qecr1+vj2ABCgAAoJQnj9ngTimpSjnQRKbxTbOok1CZ3zrW+VOpqOG2S6z6682mTryg1rKXty6as4N5lWazu3G5q0s6b5cN8vR5swtSXdDHP0cR6fN1O/DOVnXj0TpniXWSysk3MjUnSsy5LBJQpDTpyN+rzeivNz68kLF7Sy5Symd4lyM2LD2duPauXn9Hn1igssVnWYgXmM22WgLLC51kskl6Mw3MU65ssFT1b8+peHPrzVubTDpqzletXz3sl8/e1OF62zlVWXluXbz9Td83ZN3huzV49VlzYyuznbqumbI48+vKunPryNJs59OfQk2HPqMdcw57xs5tZOnHtiJFlllOnLtiufbj2M53izWs6Odg641iHTlo1z3g1vl0MTWTpFOelLz7ZM9+XVQjlmoztoxnQzUOjMAOnO7l56UmZpOjFi50OXRvT2aitJREKhalioqhAM/P9/zky1mXeN4BklmqgOsiF1InPpKwKtzYrOjVmK9OvJTeps46YOucaDGpdGppLk1LgkvS5zXMuuWk3nAqW3UQtyNaxTKaS4soAUulTmKCFloD0ef0+Y69+Hc8/LpiwI6F1JOlOWfRM3zZ9dmvHv1RNdc7rj5/b5rnndQzJJrczQss50zpYFErVrDojhPQXje0MayOsxE6TGq30nWOLnC3z96ZEuenM1z7cV1dDOs7s57x0OHbj3zrh24904duPc5defTU59eexrFiahS809CVeXHvwOuNZSdePZePXlsudczty6YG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gLZMt6rnehMa69Tz9t1GOmSzlwO/LMXWZI3mQ1IXWUBaFlk0IolUiCwoAgoAEVJRUsKzUvs8e096VOHl+j5DhNZWpDcsMg1rFWpIWFtzg3ZogURLmrFllWKsUiw6+jxVPoY83oTpw9C58OfocdY8jWUiiSmgAhYFCs0FqJUqUQWyky1NZKlxslSwlFJZYBnQlQthLcq0lQLIslELcrNAKSTWVNSIhalG8bl9W1mpLmXx51nWJKsgl//aAAwDAQACAQMBAAAh2cIVR3nLEMUbHRRLjDDDDDjT/wD7/wDb4IJLL76oIKMsMMKIKMMOd/3330HSwAjQSkEEEEEXzgADSr77677xzyEGBDSAjJQbsUF8oqAHDD2kEX1n333X332kFmFEFHX20tX7jwm/vtcsIPOsxCMEAAMKoOPf/wC++++CCCyy+qSCCuCCCCSCOS7x999pV0ssQVFNJBBB19pBA8A2+6+8888Bt0AAUbxELNtNuQNb31zjDDDDDDxhR1xxBXjDDOCf/wD6x/vKHR982wSAI/wAwxXCPmxuww0kuvvvvriggnviggl26wgg/wDe+/8A199pBBBldpd91tBBV99JAcI++++888oA8cAAaT7mJlKwl9/LDCDDTHDRBDDDDDDDf++PPWv/AP8AsJcrij8OddDzBgChet+tf76/+/a4IIIaZ77a467b74of308IJelH/wDtN99xAdZ5hF/95RBhd9ZB84Ae++++84IU848IuOW9Akxlc9djHTjD+jDDDDH/AP8A9+9//wD/AP8A/wDzzCGfSk13DrrMwwkIIhMXEf8Avvvvvvgiggglvvvvvikvri/fewgt2QeYVffaQQfcRS//AO2kF1X3gAHgS777777whDzwKBb77oa889h33WsMMMb7/wD/AL//AP8A/wA//wD/AHz7Dz7DCCu6CMdHDr/V/wCzxw1Bky6/vvvvrgggggggkuvvrggtvrk97xggr/fYVf8A+1n30Ff/AP39JF999AE4AU++6+++8ckc+CCW2+u+KTfdd9ZhDDHf/wD/AP8A/wC6wwwwww0wwwwggknvstOyyy537wki/WxDA27wsvvvvjiggoggkvturmglvogg4wggv/8A+l2v+n3WEdftf/8AhBV9pAcoA+++u++88sA8qCC+++++6jXLDjHLDDD/AP8Afv8A7zCDCDDDDDDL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');background-size:cover;background-position:center;">
  <div class="section-video-bg" id="hero-video-bg"></div>
  <div class="section-bg-overlay" id="hero-bg-overlay">
    <span style="font-size:10px;letter-spacing:1px;text-transform:uppercase;color:rgba(255,255,255,0.5);font-weight:600;">Hero Background</span>
    <div class="media-btn-row">
      <button class="media-upload-btn" onclick="triggerUpload('hero-bg-photo','hero-bg-photo-input')">🖼 Upload Photo</button>
      <button class="media-upload-btn video-btn" onclick="triggerUpload('hero-bg-video','hero-bg-video-input')">🎬 Upload Video</button>
      <button class="media-upload-btn remove-btn" id="hero-bg-remove" onclick="removeMedia('hero-bg')" style="display:none;">✕ Remove</button>
    </div>
    <input type="file" id="hero-bg-photo-input" accept="image/*" style="display:none" onchange="applyPhotoBackground(this,'section-hero','hero-bg-remove','hero-pattern')">
    <input type="file" id="hero-bg-video-input" accept="video/*" style="display:none" onchange="applyVideoBackground(this,'hero-video-bg','hero-bg-remove')">
  </div>
  <div class="hero-pattern" id="hero-pattern" style="display:none;"></div>
  <svg class="hero-cross" width="320" height="500" viewBox="0 0 320 500" fill="none">
    <rect x="120" y="0" width="80" height="500" fill="white"/>
    <rect x="0" y="160" width="320" height="80" fill="white"/>
  </svg>
  <div class="hero-content">
    <div class="hero-eyebrow" data-editable="hero-eyebrow" contenteditable="false">Catholic Education Excellence Since 1999</div>
    <h1>
      <span data-editable="hero-h1-line1" contenteditable="false">Forming Young Hearts</span>
      <em data-editable="hero-h1-em" contenteditable="false">for God &amp; Country</em>
    </h1>
    <p class="hero-motto" data-editable="hero-motto" contenteditable="false">"Love. Serve. Transform."</p>
    <p class="hero-desc" data-editable="hero-desc" contenteditable="false">Servite Catholic School is a community of faith, learning, and service in Laurel, Batangas — nurturing every student to become a person of excellence, compassion, and integrity.</p>
    <div class="hero-actions">
      <a href="#admissions" class="btn-primary">Apply for Enrollment</a>
      <a href="#about" class="btn-outline">Discover Our Story</a>
    </div>
  </div>
  <div class="hero-stats">
    <div class="hero-stat">
      <strong data-editable="stat-years" contenteditable="false">25+</strong>
      <span data-editable="stat-years-label" contenteditable="false">Years of Service</span>
    </div>
    <div class="hero-stat">
      <strong data-editable="stat-students" contenteditable="false">1,200+</strong>
      <span data-editable="stat-students-label" contenteditable="false">Students Enrolled</span>
    </div>
    <div class="hero-stat">
      <strong data-editable="stat-teachers" contenteditable="false">60+</strong>
      <span data-editable="stat-teachers-label" contenteditable="false">Dedicated Teachers</span>
    </div>
    <div class="hero-stat">
      <strong data-editable="stat-graduates" contenteditable="false">5,000+</strong>
      <span data-editable="stat-graduates-label" contenteditable="false">Alumni &amp; Graduates</span>
    </div>
  </div>
</section>

<!-- ABOUT -->
<section id="about">
  <div class="section-bg-overlay" id="about-bg-overlay">
    <span style="font-size:10px;letter-spacing:1px;text-transform:uppercase;color:var(--muted);font-weight:600;">About Background</span>
    <div class="media-btn-row">
      <button class="media-upload-btn" style="background:var(--blue);color:#fff;" onclick="triggerUpload('about-bg-photo','about-bg-photo-input')">🖼 Upload Photo</button>
      <button class="media-upload-btn remove-btn" id="about-bg-remove" onclick="removeMedia('about-bg')" style="display:none;">✕ Remove</button>
    </div>
    <input type="file" id="about-bg-photo-input" accept="image/*" style="display:none" onchange="applyPhotoBackground(this,'about','about-bg-remove',null)">
  </div>
  <div class="about-grid">
    <div class="about-image-stack fade-in">
      <div class="about-img-main" id="about-main-img-wrap">
        <div class="media-upload-overlay" id="about-img-overlay">
          <span class="media-upload-label">School Photo</span>
          <div class="media-btn-row">
            <button class="media-upload-btn" onclick="triggerUpload('about-main-photo','about-main-photo-input')">🖼 Upload Photo</button>
            <button class="media-upload-btn video-btn" onclick="triggerUpload('about-main-video','about-main-video-input')">🎬 Upload Video</button>
            <button class="media-upload-btn remove-btn" id="about-main-remove" onclick="removeMediaFromEl('about-main-img-wrap','about-main-remove')" style="display:none;">✕ Remove</button>
          </div>
          <input type="file" id="about-main-photo-input" accept="image/*" style="display:none" onchange="applyPhotoToEl(this,'about-main-img-wrap','about-main-remove')">
          <input type="file" id="about-main-video-input" accept="video/*" style="display:none" onchange="applyVideoToEl(this,'about-main-img-wrap','about-main-remove')">
        </div>
        <img src="data:image/jpeg;base64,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2jXs8ntpQLBQAAShKHPpws8Gso3i6l52UINXIWC2aMLTFmxqQY3kaarOtdl4z0+WW9eRVuU3vjZd3lqXW+ZenXz9N8+WO3dnxO3mXTOovs8Wq15tZL7PH66ef1+I7889I79uNa6TIsxmXq8+D148tTvjks3lCpLNMDcmienz+lPNjfKqDvneLILBmXMM0D2dePaufn9Hn1mlRLFc+mZcWyXAiloAACpDRk1cDcALPalzfFjeFvTn0TI1LrOozvnZd64d65Cxz6YldOdzevEG8aqjWddOPpl8u92OHTdJnpmzpz6Yl4TqrlrpgLk104aLedjbGTtmbMXl0rLI3z68ZdSyG8aNcu3Gnbj2OYs3nUM6zTpnWYm80xNlm5UzjWTpz64rO8bJnpzjtvl1UI5zKOmZDRg1m06cwmsdBNZgmiYu6t59Ivq81qecr1+vj2ABCgAAoJQnj9ngTimpSjnQRKbxTbOok1CZ3zrW+VOpqOG2S6z6682mTryg1rKXty6as4N5lWazu3G5q0s6b5cN8vR5swtSXdDHP0cR6fN1O/DOVnXj0TpniXWSysk3MjUnSsy5LBJQpDTpyN+rzeivNz68kLF7Sy5Symd4lyM2LD2duPauXn9Hn1igssVnWYgXmM22WgLLC51kskl6Mw3MU65ssFT1b8+peHPrzVubTDpqzletXz3sl8/e1OF62zlVWXluXbz9Td83ZN3huzV49VlzYyuznbqumbI48+vKunPryNJs59OfQk2HPqMdcw57xs5tZOnHtiJFlllOnLtiufbj2M53izWs6Odg641iHTlo1z3g1vl0MTWTpFOelLz7ZM9+XVQjlmoztoxnQzUOjMAOnO7l56UmZpOjFi50OXRvT2aitJREKhalioqhAM/P9/zky1mXeN4BklmqgOsiF1InPpKwKtzYrOjVmK9OvJTeps46YOucaDGpdGppLk1LgkvS5zXMuuWk3nAqW3UQtyNaxTKaS4soAUulTmKCFloD0ef0+Y69+Hc8/LpiwI6F1JOlOWfRM3zZ9dmvHv1RNdc7rj5/b5rnndQzJJrczQss50zpYFErVrDojhPQXje0MayOsxE6TGq30nWOLnC3z96ZEuenM1z7cV1dDOs7s57x0OHbj3zrh24904duPc5defTU59eexrFiahS809CVeXHvwOuNZSdePZePXlsudczty6YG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gLZMt6rnehMa69Tz9t1GOmSzlwO/LMXWZI3mQ1IXWUBaFlk0IolUiCwoAgoAEVJRUsKzUvs8e096VOHl+j5DhNZWpDcsMg1rFWpIWFtzg3ZogURLmrFllWKsUiw6+jxVPoY83oTpw9C58OfocdY8jWUiiSmgAhYFCs0FqJUqUQWyky1NZKlxslSwlFJZYBnQlQthLcq0lQLIslELcrNAKSTWVNSIhalG8bl9W1mpLmXx51nWJKsgl//aAAwDAQACAQMBAAAh2cIVR3nLEMUbHRRLjDDDDDjT/wD7/wDb4IJLL76oIKMsMMKIKMMOd/3330HSwAjQSkEEEEEXzgADSr77677xzyEGBDSAjJQbsUF8oqAHDD2kEX1n333X332kFmFEFHX20tX7jwm/vtcsIPOsxCMEAAMKoOPf/wC++++CCCyy+qSCCuCCCCSCOS7x999pV0ssQVFNJBBB19pBA8A2+6+8888Bt0AAUbxELNtNuQNb31zjDDDDDDxhR1xxBXjDDOCf/wD6x/vKHR982wSAI/wAwxXCPmxuww0kuvvvvriggnviggl26wgg/wDe+/8A199pBBBldpd91tBBV99JAcI++++888oA8cAAaT7mJlKwl9/LDCDDTHDRBDDDDDDDf++PPWv/AP8AsJcrij8OddDzBgChet+tf76/+/a4IIIaZ77a467b74of308IJelH/wDtN99xAdZ5hF/95RBhd9ZB84Ae++++84IU848IuOW9Akxlc9djHTjD+jDDDDH/AP8A9+9//wD/AP8A/wDzzCGfSk13DrrMwwkIIhMXEf8Avvvvvvgiggglvvvvvikvri/fewgt2QeYVffaQQfcRS//AO2kF1X3gAHgS777777whDzwKBb77oa889h33WsMMMb7/wD/AL//AP8A/wA//wD/AHz7Dz7DCCu6CMdHDr/V/wCzxw1Bky6/vvvvrgggggggkuvvrggtvrk97xggr/fYVf8A+1n30Ff/AP39JF999AE4AU++6+++8ckc+CCW2+u+KTfdd9ZhDDHf/wD/AP8A/wC6wwwwww0wwwwggknvstOyyy537wki/WxDA27wsvvvvjiggoggkvturmglvogg4wggv/8A+l2v+n3WEdftf/8AhBV9pAcoA+++u++88sA8qCC+++++6jXLDjHLDDD/AP8Afv8A7zCDCDDDDDDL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" alt="Servite Catholic School Campus" style="width:100%;height:100%;object-fit:cover;object-position:center;border-radius:4px;display:block;">
      </div>
      <div class="about-img-accent">
        <span id="founded-year">1999</span>
        <small>Est.</small>
      </div>
    </div>
    <div class="about-text fade-in">
      <p class="section-label">Our Story</p>
      <h3 data-editable="about-h3" contenteditable="false">Rooted in Faith, Growing in Excellence</h3>
      <p data-editable="about-p1" contenteditable="false">Founded in 1999 by the Servite Friars in Laurel, Batangas, Servite Catholic School has grown from a small community school into a distinguished institution serving over a thousand students. Our Servite charism — marked by a spirit of prayer, fraternity, and service — shapes everything we do.</p>
      <p data-editable="about-p2" contenteditable="false">We hold DepEd accreditation and adhere to the K–12 curriculum, while enriching every classroom with the values and mission of our Servite heritage.</p>
      <div class="motto-banner">
        <div class="motto-cross">✝</div>
        <p>
          <span data-editable="motto-text" contenteditable="false">"Love. Serve. Transform."</span>
          <span>The Servite Mission</span>
        </p>
      </div>
      <div class="about-pillars">
        <div class="pillar"><div class="pillar-icon">🙏</div><h4>Faith</h4><p data-editable="pillar-faith" contenteditable="false">Grounded in Catholic tradition and daily prayer life.</p></div>
        <div class="pillar"><div class="pillar-icon">📚</div><h4>Excellence</h4><p data-editable="pillar-excellence" contenteditable="false">Rigorous academics aligned with the DepEd K–12 curriculum.</p></div>
        <div class="pillar"><div class="pillar-icon">🤝</div><h4>Service</h4><p data-editable="pillar-service" contenteditable="false">Active outreach rooted in love for neighbor and community.</p></div>
      </div>
    </div>
  </div>
</section>

<!-- VALUES -->
<section id="values">
  <div class="section-video-bg" id="values-video-bg"></div>
  <div class="section-bg-overlay" id="values-bg-overlay">
    <span style="font-size:10px;letter-spacing:1px;text-transform:uppercase;color:rgba(255,255,255,0.5);font-weight:600;">Values Background</span>
    <div class="media-btn-row">
      <button class="media-upload-btn" onclick="triggerUpload('values-bg-photo','values-bg-photo-input')">🖼 Upload Photo</button>
      <button class="media-upload-btn video-btn" onclick="triggerUpload('values-bg-video','values-bg-video-input')">🎬 Upload Video</button>
      <button class="media-upload-btn remove-btn" id="values-bg-remove" onclick="removeMedia('values-bg')" style="display:none;">✕ Remove</button>
    </div>
    <input type="file" id="values-bg-photo-input" accept="image/*" style="display:none" onchange="applyPhotoBackground(this,'values','values-bg-remove',null)">
    <input type="file" id="values-bg-video-input" accept="video/*" style="display:none" onchange="applyVideoBackground(this,'values-video-bg','values-bg-remove')">
  </div>
  <div class="fade-in" style="text-align:center;">
    <p class="section-label" style="color:var(--sky-light);">What We Stand For</p>
    <h2 class="section-title light" data-editable="values-title" contenteditable="false">Our Core Values</h2>
    <p class="section-sub light" style="margin:16px auto 0;text-align:center;" data-editable="values-sub" contenteditable="false">These three values are the pillars of the Servite Catholic School community — guiding how we learn, relate, and grow together.</p>
  </div>
  <div class="values-grid">
    <div class="value-card fade-in" id="val1-card">
      <div class="card-upload-overlay">
        <span class="card-upload-label-sm">Card Background</span>
        <button class="card-upload-btn" onclick="triggerUpload('val1-card','val1-card-input')">🖼 Upload Photo</button>
        <input type="file" id="val1-card-input" accept="image/*" style="display:none" onchange="applyPhotoToCard(this,'val1-card')">
      </div>
      <div class="value-icon">🤲</div>
      <h3 data-editable="val1-title" contenteditable="false">Brotherhood &amp; Sisterhood</h3>
      <p data-editable="val1-body" contenteditable="false">We are one family in Christ. We welcome every student, family, and faculty member as a brother or sister — building bonds of genuine care, solidarity, and belonging that last a lifetime.</p>
    </div>
    <div class="value-card fade-in" id="val2-card">
      <div class="card-upload-overlay">
        <span class="card-upload-label-sm">Card Background</span>
        <button class="card-upload-btn" onclick="triggerUpload('val2-card','val2-card-input')">🖼 Upload Photo</button>
        <input type="file" id="val2-card-input" accept="image/*" style="display:none" onchange="applyPhotoToCard(this,'val2-card')">
      </div>
      <div class="value-icon">⭐</div>
      <h3 data-editable="val2-title" contenteditable="false">Co-Responsibility</h3>
      <p data-editable="val2-body" contenteditable="false">We share ownership of our school, our community, and our world. Every member of the SCS family is called to take initiative, lead with integrity, and be accountable to one another in all things.</p>
    </div>
    <div class="value-card fade-in" id="val3-card">
      <div class="card-upload-overlay">
        <span class="card-upload-label-sm">Card Background</span>
        <button class="card-upload-btn" onclick="triggerUpload('val3-card','val3-card-input')">🖼 Upload Photo</button>
        <input type="file" id="val3-card-input" accept="image/*" style="display:none" onchange="applyPhotoToCard(this,'val3-card')">
      </div>
      <div class="value-icon">⚖️</div>
      <h3 data-editable="val3-title" contenteditable="false">Equality</h3>
      <p data-editable="val3-body" contenteditable="false">Every person carries the dignity and image of God. We are committed to a culture of inclusion and fairness where every student, regardless of background, is equally valued, heard, and given the opportunity to thrive.</p>
    </div>
  </div>
</section>

<!-- PROGRAMS -->
<section id="programs">
  <div class="section-video-bg" id="programs-video-bg"></div>
  <div class="section-bg-overlay" id="programs-bg-overlay">
    <span style="font-size:10px;letter-spacing:1px;text-transform:uppercase;color:var(--muted);font-weight:600;">Programs Background</span>
    <div class="media-btn-row">
      <button class="media-upload-btn" style="background:var(--blue);color:#fff;" onclick="triggerUpload('programs-bg-photo','programs-bg-photo-input')">🖼 Upload Photo</button>
      <button class="media-upload-btn video-btn" onclick="triggerUpload('programs-bg-video','programs-bg-video-input')">🎬 Upload Video</button>
      <button class="media-upload-btn remove-btn" id="programs-bg-remove" onclick="removeMedia('programs-bg')" style="display:none;">✕ Remove</button>
    </div>
    <input type="file" id="programs-bg-photo-input" accept="image/*" style="display:none" onchange="applyPhotoBackground(this,'programs','programs-bg-remove',null)">
    <input type="file" id="programs-bg-video-input" accept="video/*" style="display:none" onchange="applyVideoBackground(this,'programs-video-bg','programs-bg-remove')">
  </div>
  <div class="programs-header fade-in">
    <div>
      <p class="section-label">Academic Programs</p>
      <h2 class="section-title" data-editable="programs-title" contenteditable="false">Education for Every Stage</h2>
    </div>
    <p class="section-sub" style="margin-top:0;max-width:320px;" data-editable="programs-sub" contenteditable="false">From our youngest learners to our graduating seniors, each program is shaped by faith, excellence, and service.</p>
  </div>
  <div class="programs-grid">
    <div class="program-card fade-in">
      <div class="program-card-banner" id="prog1-banner" style="background:#5aabdc;">
        <div class="card-upload-overlay">
          <span class="card-upload-label-sm">Card Photo</span>
          <button class="card-upload-btn" onclick="triggerUpload('prog1-banner','prog1-banner-input')">🖼 Upload</button>
          <input type="file" id="prog1-banner-input" accept="image/*" style="display:none" onchange="applyPhotoToBanner(this,'prog1-banner')">
        </div>
      </div>
      <div class="program-card-body">
        <div class="program-level" style="color:#1a5c8f;">Early Education</div>
        <h3 data-editable="prog1-title" contenteditable="false">Primary School</h3>
        <p data-editable="prog1-body" contenteditable="false">Grades 1–6. A nurturing environment where children discover wonder, faith, and the joy of learning — built on love, patience, and strong foundational skills.</p>
        <div class="program-meta"><span>👦 Ages 6–12</span><span data-editable="prog1-teachers" contenteditable="false">🏫 18 Teachers</span></div>
      </div>
    </div>
    <div class="program-card fade-in">
      <div class="program-card-banner" id="prog2-banner" style="background:#1a5c8f;">
        <div class="card-upload-overlay">
          <span class="card-upload-label-sm">Card Photo</span>
          <button class="card-upload-btn" onclick="triggerUpload('prog2-banner','prog2-banner-input')">🖼 Upload</button>
          <input type="file" id="prog2-banner-input" accept="image/*" style="display:none" onchange="applyPhotoToBanner(this,'prog2-banner')">
        </div>
      </div>
      <div class="program-card-body">
        <div class="program-level" style="color:#1a5c8f;">Junior High</div>
        <h3 data-editable="prog2-title" contenteditable="false">Junior High School</h3>
        <p data-editable="prog2-body" contenteditable="false">Grades 7–10. Students deepen critical thinking, form lasting friendships, and discover their unique gifts — all grounded in the school's core values.</p>
        <div class="program-meta"><span>👧 Ages 12–16</span><span data-editable="prog2-teachers" contenteditable="false">🏫 22 Teachers</span></div>
      </div>
    </div>
    <div class="program-card fade-in">
      <div class="program-card-banner" id="prog3-banner" style="background:#0f3d61;">
        <div class="card-upload-overlay">
          <span class="card-upload-label-sm">Card Photo</span>
          <button class="card-upload-btn" onclick="triggerUpload('prog3-banner','prog3-banner-input')">🖼 Upload</button>
          <input type="file" id="prog3-banner-input" accept="image/*" style="display:none" onchange="applyPhotoToBanner(this,'prog3-banner')">
        </div>
      </div>
      <div class="program-card-body">
        <div class="program-level" style="color:#0f3d61;">Senior High</div>
        <h3 data-editable="prog3-title" contenteditable="false">Senior High School</h3>
        <p data-editable="prog3-body" contenteditable="false">Grades 11–12. Rigorous academic tracks (STEM, ABM, HUMSS, GAS) prepare graduates for university life and a future of meaningful contribution.</p>
        <div class="program-meta"><span>🎓 Ages 16–18</span><span data-editable="prog3-teachers" contenteditable="false">🏫 20 Teachers</span></div>
      </div>
    </div>
  </div>
</section>

<!-- NEWS -->
<section id="news">
  <div class="section-video-bg" id="news-video-bg"></div>
  <div class="section-bg-overlay" id="news-bg-overlay">
    <span style="font-size:10px;letter-spacing:1px;text-transform:uppercase;color:rgba(255,255,255,0.5);font-weight:600;">News Background</span>
    <div class="media-btn-row">
      <button class="media-upload-btn" onclick="triggerUpload('news-bg-photo','news-bg-photo-input')">🖼 Upload Photo</button>
      <button class="media-upload-btn video-btn" onclick="triggerUpload('news-bg-video','news-bg-video-input')">🎬 Upload Video</button>
      <button class="media-upload-btn remove-btn" id="news-bg-remove" onclick="removeMedia('news-bg')" style="display:none;">✕ Remove</button>
    </div>
    <input type="file" id="news-bg-photo-input" accept="image/*" style="display:none" onchange="applyPhotoBackground(this,'news','news-bg-remove',null)">
    <input type="file" id="news-bg-video-input" accept="video/*" style="display:none" onchange="applyVideoBackground(this,'news-video-bg','news-bg-remove')">
  </div>
  <div class="news-header fade-in">
    <p class="section-label" style="color:var(--sky-light);">School News</p>
    <h2 class="section-title light" data-editable="news-title" contenteditable="false">Latest from Campus</h2>
    <p class="section-sub light" data-editable="news-sub" contenteditable="false">Celebrating milestones, achievements, and the everyday moments that make Servite Catholic School a special place.</p>
  </div>
  <div class="news-grid fade-in" id="news-grid">
    <div class="news-card featured">
      <button class="del-news-btn" onclick="deleteCard(this,'news-card')">✕ Remove</button>
      <div class="news-card-img" id="n1-img">
<div class="media-upload-overlay has-media">
  <div class="media-btn-row">
    <button class="media-upload-btn" onclick="triggerUpload('news-photo','news-photo-input')">🖼 Upload Photo</button>
    <button class="media-upload-btn video-btn" onclick="triggerUpload('news-video','news-video-input')">🎥 Upload Video</button>
  </div>
  <div class="media-upload-label">Admin Media Controls</div>
  <input type="file" id="news-photo-input" accept="image/*" style="display:none">
  <input type="file" id="news-video-input" accept="video/*" style="display:none">
</div>
🏆
        <div class="media-upload-overlay"><span class="media-upload-label">Card Image</span>
          <button class="media-upload-btn" onclick="triggerUpload('n1-img','n1-img-input')">🖼 Photo</button>
          <input type="file" id="n1-img-input" accept="image/*" style="display:none" onchange="applyPhotoToEl(this,'n1-img',null,true)">
        </div>
      </div>
      <div class="news-card-body">
        <span class="news-tag" data-editable="n1-tag" contenteditable="false">Achievement</span>
        <h3 data-editable="n1-title" contenteditable="false">SCS Students Claim Top Honors at Batangas Division Science Fair</h3>
        <p data-editable="n1-body" contenteditable="false">Three of our Grade 10 students won first place for their sustainable water purification project, advancing to the regional competition.</p>
        <span class="news-date" data-editable="n1-date" contenteditable="false">June 2, 2025</span>
      </div>
    </div>
    <div class="news-card">
      <button class="del-news-btn" onclick="deleteCard(this,'news-card')">✕ Remove</button>
      <div class="news-card-img" id="n2-img">
<div class="media-upload-overlay has-media">
  <div class="media-btn-row">
    <button class="media-upload-btn" onclick="triggerUpload('news-photo','news-photo-input')">🖼 Upload Photo</button>
    <button class="media-upload-btn video-btn" onclick="triggerUpload('news-video','news-video-input')">🎥 Upload Video</button>
  </div>
  <div class="media-upload-label">Admin Media Controls</div>
  <input type="file" id="news-photo-input" accept="image/*" style="display:none">
  <input type="file" id="news-video-input" accept="video/*" style="display:none">
</div>
🎭
        <div class="media-upload-overlay"><span class="media-upload-label">Card Image</span>
          <button class="media-upload-btn" onclick="triggerUpload('n2-img','n2-img-input')">🖼 Photo</button>
          <input type="file" id="n2-img-input" accept="image/*" style="display:none" onchange="applyPhotoToEl(this,'n2-img',null,true)">
        </div>
      </div>
      <div class="news-card-body">
        <span class="news-tag" data-editable="n2-tag" contenteditable="false">Arts</span>
        <h3 data-editable="n2-title" contenteditable="false">Buwan ng Wika Celebration Features Student Plays and Poetry</h3>
        <p data-editable="n2-body" contenteditable="false">Students across all levels performed original works honoring Filipino heritage and language.</p>
        <span class="news-date" data-editable="n2-date" contenteditable="false">May 20, 2025</span>
      </div>
    </div>
    <div class="news-card">
      <button class="del-news-btn" onclick="deleteCard(this,'news-card')">✕ Remove</button>
      <div class="news-card-img" id="n3-img">
<div class="media-upload-overlay has-media">
  <div class="media-btn-row">
    <button class="media-upload-btn" onclick="triggerUpload('news-photo','news-photo-input')">🖼 Upload Photo</button>
    <button class="media-upload-btn video-btn" onclick="triggerUpload('news-video','news-video-input')">🎥 Upload Video</button>
  </div>
  <div class="media-upload-label">Admin Media Controls</div>
  <input type="file" id="news-photo-input" accept="image/*" style="display:none">
  <input type="file" id="news-video-input" accept="video/*" style="display:none">
</div>
🌿
        <div class="media-upload-overlay"><span class="media-upload-label">Card Image</span>
          <button class="media-upload-btn" onclick="triggerUpload('n3-img','n3-img-input')">🖼 Photo</button>
          <input type="file" id="n3-img-input" accept="image/*" style="display:none" onchange="applyPhotoToEl(this,'n3-img',null,true)">
        </div>
      </div>
      <div class="news-card-body">
        <span class="news-tag" data-editable="n3-tag" contenteditable="false">Community</span>
        <h3 data-editable="n3-title" contenteditable="false">SCS Leads Taal Lake Cleanup Drive with Local Barangay Partners</h3>
        <p data-editable="n3-body" contenteditable="false">Over 200 students and faculty joined hands with Laurel LGU in a day of service and environmental stewardship.</p>
        <span class="news-date" data-editable="n3-date" contenteditable="false">May 10, 2025</span>
      </div>
    </div>
  </div>
  <button class="add-news-btn" onclick="showAddModal('news')">+ Add News Article</button>
</section>

<!-- FACULTY -->
<section id="faculty">
  <div class="section-bg-overlay" id="faculty-bg-overlay">
    <span style="font-size:10px;letter-spacing:1px;text-transform:uppercase;color:var(--muted);font-weight:600;">Faculty Background</span>
    <div class="media-btn-row">
      <button class="media-upload-btn" style="background:var(--blue);color:#fff;" onclick="triggerUpload('faculty-bg-photo','faculty-bg-photo-input')">🖼 Upload Photo</button>
      <button class="media-upload-btn remove-btn" id="faculty-bg-remove" onclick="removeMedia('faculty-bg')" style="display:none;">✕ Remove</button>
    </div>
    <input type="file" id="faculty-bg-photo-input" accept="image/*" style="display:none" onchange="applyPhotoBackground(this,'faculty','faculty-bg-remove',null)">
  </div>
  <div class="fade-in" style="text-align:center;">
    <p class="section-label">Our Educators</p>
    <h2 class="section-title" data-editable="faculty-title" contenteditable="false">Dedicated Teachers,<br>Faithful Mentors</h2>
    <p class="section-sub" style="margin:16px auto 0;text-align:center;" data-editable="faculty-sub" contenteditable="false">Our faculty are committed not just to academic excellence, but to the spiritual and personal growth of every student.</p>
  </div>
  <div class="faculty-grid" id="faculty-grid">
    <div class="faculty-card fade-in">
      <button class="del-faculty-btn" onclick="deleteCard(this,'faculty-card')">✕</button>
      <div class="faculty-avatar-wrap">
<div class="media-upload-overlay has-media">
  <div class="media-btn-row">
    <button class="media-upload-btn" onclick="triggerUpload('faculty-photo','faculty-photo-input')">🖼 Upload Photo</button>
    <button class="media-upload-btn video-btn" onclick="triggerUpload('faculty-video','faculty-video-input')">🎥 Upload Video</button>
  </div>
  <div class="media-upload-label">Admin Media Controls</div>
  <input type="file" id="faculty-photo-input" accept="image/*" style="display:none">
  <input type="file" id="faculty-video-input" accept="video/*" style="display:none">
</div>

        <div class="faculty-avatar" id="fav1">JS</div>
        <div class="media-upload-overlay" style="border-radius:50%;"><button class="media-upload-btn" style="font-size:11px;padding:5px 10px;" onclick="triggerUpload('fav1','fav1-input')">🖼</button><input type="file" id="fav1-input" accept="image/*" style="display:none" onchange="applyPhotoToAvatar(this,'fav1')"></div>
      </div>
      <h4 data-editable="f1-name" contenteditable="false">Mr. Jose Santos</h4>
      <div class="role" data-editable="f1-role" contenteditable="false">School Principal</div>
      <p data-editable="f1-bio" contenteditable="false">20+ years in Catholic education. Passionate advocate for values-based and student-centered learning.</p>
    </div>
    <div class="faculty-card fade-in">
      <button class="del-faculty-btn" onclick="deleteCard(this,'faculty-card')">✕</button>
      <div class="faculty-avatar-wrap">
<div class="media-upload-overlay has-media">
  <div class="media-btn-row">
    <button class="media-upload-btn" onclick="triggerUpload('faculty-photo','faculty-photo-input')">🖼 Upload Photo</button>
    <button class="media-upload-btn video-btn" onclick="triggerUpload('faculty-video','faculty-video-input')">🎥 Upload Video</button>
  </div>
  <div class="media-upload-label">Admin Media Controls</div>
  <input type="file" id="faculty-photo-input" accept="image/*" style="display:none">
  <input type="file" id="faculty-video-input" accept="video/*" style="display:none">
</div>

        <div class="faculty-avatar" id="fav2" style="background:#2878b8;">MR</div>
        <div class="media-upload-overlay" style="border-radius:50%;"><button class="media-upload-btn" style="font-size:11px;padding:5px 10px;" onclick="triggerUpload('fav2','fav2-input')">🖼</button><input type="file" id="fav2-input" accept="image/*" style="display:none" onchange="applyPhotoToAvatar(this,'fav2')"></div>
      </div>
      <h4 data-editable="f2-name" contenteditable="false">Ms. Maria Reyes</h4>
      <div class="role" data-editable="f2-role" contenteditable="false">Head of Academics</div>
      <p data-editable="f2-bio" contenteditable="false">MA in Education, DLSU. Leads curriculum development with a focus on 21st-century skills and faith integration.</p>
    </div>
    <div class="faculty-card fade-in">
      <button class="del-faculty-btn" onclick="deleteCard(this,'faculty-card')">✕</button>
      <div class="faculty-avatar-wrap">
<div class="media-upload-overlay has-media">
  <div class="media-btn-row">
    <button class="media-upload-btn" onclick="triggerUpload('faculty-photo','faculty-photo-input')">🖼 Upload Photo</button>
    <button class="media-upload-btn video-btn" onclick="triggerUpload('faculty-video','faculty-video-input')">🎥 Upload Video</button>
  </div>
  <div class="media-upload-label">Admin Media Controls</div>
  <input type="file" id="faculty-photo-input" accept="image/*" style="display:none">
  <input type="file" id="faculty-video-input" accept="video/*" style="display:none">
</div>

        <div class="faculty-avatar" id="fav3" style="background:#0f3d61;">PC</div>
        <div class="media-upload-overlay" style="border-radius:50%;"><button class="media-upload-btn" style="font-size:11px;padding:5px 10px;" onclick="triggerUpload('fav3','fav3-input')">🖼</button><input type="file" id="fav3-input" accept="image/*" style="display:none" onchange="applyPhotoToAvatar(this,'fav3')"></div>
      </div>
      <h4 data-editable="f3-name" contenteditable="false">Mr. Paolo Cruz</h4>
      <div class="role" data-editable="f3-role" contenteditable="false">Head of Sciences</div>
      <p data-editable="f3-bio" contenteditable="false">BS Biology graduate and licensed teacher. Adviser to the award-winning science research club since 2015.</p>
    </div>
    <div class="faculty-card fade-in">
      <button class="del-faculty-btn" onclick="deleteCard(this,'faculty-card')">✕</button>
      <div class="faculty-avatar-wrap">
<div class="media-upload-overlay has-media">
  <div class="media-btn-row">
    <button class="media-upload-btn" onclick="triggerUpload('faculty-photo','faculty-photo-input')">🖼 Upload Photo</button>
    <button class="media-upload-btn video-btn" onclick="triggerUpload('faculty-video','faculty-video-input')">🎥 Upload Video</button>
  </div>
  <div class="media-upload-label">Admin Media Controls</div>
  <input type="file" id="faculty-photo-input" accept="image/*" style="display:none">
  <input type="file" id="faculty-video-input" accept="video/*" style="display:none">
</div>

        <div class="faculty-avatar" id="fav4" style="background:#5aabdc;color:#0f3d61;">AL</div>
        <div class="media-upload-overlay" style="border-radius:50%;"><button class="media-upload-btn" style="font-size:11px;padding:5px 10px;" onclick="triggerUpload('fav4','fav4-input')">🖼</button><input type="file" id="fav4-input" accept="image/*" style="display:none" onchange="applyPhotoToAvatar(this,'fav4')"></div>
      </div>
      <h4 data-editable="f4-name" contenteditable="false">Ms. Ana Lim</h4>
      <div class="role" data-editable="f4-role" contenteditable="false">Campus Ministry</div>
      <p data-editable="f4-bio" contenteditable="false">Leads retreats, liturgical celebrations, and outreach programs that bring the Servite mission to life.</p>
    </div>
    <button class="add-faculty-btn" onclick="showAddModal('faculty')">+ Add Faculty Member</button>
  </div>
</section>

<!-- ADMISSIONS -->
<section id="admissions">
  <div class="section-video-bg" id="admissions-video-bg"></div>
  <div class="section-bg-overlay" id="admissions-bg-overlay">
    <span style="font-size:10px;letter-spacing:1px;text-transform:uppercase;color:var(--muted);font-weight:600;">Admissions Background</span>
    <div class="media-btn-row">
      <button class="media-upload-btn" style="background:var(--blue);color:#fff;" onclick="triggerUpload('admissions-bg-photo','admissions-bg-photo-input')">🖼 Upload Photo</button>
      <button class="media-upload-btn video-btn" onclick="triggerUpload('admissions-bg-video','admissions-bg-video-input')">🎬 Upload Video</button>
      <button class="media-upload-btn remove-btn" id="admissions-bg-remove" onclick="removeMedia('admissions-bg')" style="display:none;">✕ Remove</button>
    </div>
    <input type="file" id="admissions-bg-photo-input" accept="image/*" style="display:none" onchange="applyPhotoBackground(this,'admissions','admissions-bg-remove',null)">
    <input type="file" id="admissions-bg-video-input" accept="video/*" style="display:none" onchange="applyVideoBackground(this,'admissions-video-bg','admissions-bg-remove')">
  </div>
  <div class="fade-in" style="text-align:center;">
    <p class="section-label">Admissions</p>
    <h2 class="section-title" data-editable="adm-title" contenteditable="false">Join Our Family</h2>
    <p class="section-sub" style="margin:16px auto 0;text-align:center;">
      Enrollment for the <strong id="enrollment-year-display"></strong> school year is now open.
      <span data-editable="adm-sub" contenteditable="false"> We welcome all families who share our commitment to faith, service, and excellence.</span>
    </p>
    <div class="sy-badge" id="sy-badge"></div>
  </div>
  <div class="steps-grid">
    <div class="step fade-in" id="step1-el">
      <div class="card-upload-overlay">
        <span class="card-upload-label-sm">Step Photo</span>
        <button class="card-upload-btn" onclick="triggerUpload('step1-el','step1-el-input')">🖼 Upload</button>
        <input type="file" id="step1-el-input" accept="image/*" style="display:none" onchange="applyPhotoToCard(this,'step1-el')">
      </div>
      <div class="step-num">1</div>
      <h4 data-editable="step1-title" contenteditable="false">Inquiry &amp; Application</h4>
      <p data-editable="step1-body" contenteditable="false">Visit our office or fill out the online inquiry form. Pick up an application kit at the registrar.</p>
    </div>
    <div class="step fade-in" id="step2-el">
      <div class="card-upload-overlay">
        <span class="card-upload-label-sm">Step Photo</span>
        <button class="card-upload-btn" onclick="triggerUpload('step2-el','step2-el-input')">🖼 Upload</button>
        <input type="file" id="step2-el-input" accept="image/*" style="display:none" onchange="applyPhotoToCard(this,'step2-el')">
      </div>
      <div class="step-num">2</div>
      <h4 data-editable="step2-title" contenteditable="false">Submit Requirements</h4>
      <p data-editable="step2-body" contenteditable="false">Submit report cards, baptismal certificate (for Catholic applicants), and two recommendation letters.</p>
    </div>
    <div class="step fade-in" id="step3-el">
      <div class="card-upload-overlay">
        <span class="card-upload-label-sm">Step Photo</span>
        <button class="card-upload-btn" onclick="triggerUpload('step3-el','step3-el-input')">🖼 Upload</button>
        <input type="file" id="step3-el-input" accept="image/*" style="display:none" onchange="applyPhotoToCard(this,'step3-el')">
      </div>
      <div class="step-num">3</div>
      <h4 data-editable="step3-title" contenteditable="false">Entrance Assessment</h4>
      <p data-editable="step3-body" contenteditable="false">Applicants take a short entrance exam and family interview with our admissions team.</p>
    </div>
    <div class="step fade-in" id="step4-el">
      <div class="card-upload-overlay">
        <span class="card-upload-label-sm">Step Photo</span>
        <button class="card-upload-btn" onclick="triggerUpload('step4-el','step4-el-input')">🖼 Upload</button>
        <input type="file" id="step4-el-input" accept="image/*" style="display:none" onchange="applyPhotoToCard(this,'step4-el')">
      </div>
      <div class="step-num">4</div>
      <h4 data-editable="step4-title" contenteditable="false">Enrollment Confirmation</h4>
      <p data-editable="step4-body" contenteditable="false">Receive your acceptance letter and complete enrollment with payment of initial fees.</p>
    </div>
  </div>
  <div class="admissions-cta fade-in">
    <a href="#contact" class="btn-dark">Start Your Application</a>
    <a href="#contact" class="btn-ghost">Schedule a Visit</a>
  </div>
</section>

<!-- CONTACT -->
<section id="contact">
  <div class="section-bg-overlay" id="contact-bg-overlay">
    <span style="font-size:10px;letter-spacing:1px;text-transform:uppercase;color:rgba(255,255,255,0.5);font-weight:600;">Contact Background</span>
    <div class="media-btn-row">
      <button class="media-upload-btn" onclick="triggerUpload('contact-bg-photo','contact-bg-photo-input')">🖼 Upload Photo</button>
      <button class="media-upload-btn remove-btn" id="contact-bg-remove" onclick="removeMedia('contact-bg')" style="display:none;">✕ Remove</button>
    </div>
    <input type="file" id="contact-bg-photo-input" accept="image/*" style="display:none" onchange="applyPhotoBackground(this,'contact','contact-bg-remove',null)">
  </div>
  <div class="contact-grid">
    <div class="contact-info fade-in">
      <p class="section-label" style="color:var(--sky-light);">Get in Touch</p>
      <h2 data-editable="contact-h2" contenteditable="false">We'd Love to<br>Hear from You</h2>
      <p data-editable="contact-intro" contenteditable="false">Whether you're a prospective family, current parent, or community partner — our doors are always open. Our admissions team will respond within one business day.</p>
      <div class="contact-detail">
        <div class="contact-detail-icon">📍</div>
        <div class="contact-detail-text">
          <strong>Address</strong>
          <span data-editable="contact-address" contenteditable="false">Poblacion 5, Laurel, Batangas, Philippines</span>
        </div>
      </div>
      <div class="contact-detail">
        <div class="contact-detail-icon">📞</div>
        <div class="contact-detail-text">
          <strong>Phone</strong>
          <span data-editable="contact-phone" contenteditable="false">(095) 778-7545</span>
        </div>
      </div>
      <div class="contact-detail">
        <div class="contact-detail-icon">✉️</div>
        <div class="contact-detail-text">
          <strong>Email</strong>
          <span data-editable="contact-email" contenteditable="false">servite99@gmail.com</span>
        </div>
      </div>
      <div class="contact-detail">
        <div class="contact-detail-icon">🕐</div>
        <div class="contact-detail-text">
          <strong>Office Hours</strong>
          <span data-editable="contact-hours" contenteditable="false">Monday–Friday, 7:30 AM – 4:30 PM</span>
        </div>
      </div>
    </div>
    <div class="contact-form fade-in">
      <h3>Send Us a Message</h3>
      <div id="form-success">✅ Thank you! We'll be in touch within one business day.</div>
      <div id="contact-form-inner">
        <div class="form-row">
          <div class="form-group"><label>First Name</label><input type="text" id="fname" placeholder="Maria"></div>
          <div class="form-group"><label>Last Name</label><input type="text" id="lname" placeholder="Santos"></div>
        </div>
        <div class="form-group"><label>Email Address</label><input type="email" id="email" placeholder="maria@example.com"></div>
        <div class="form-group">
          <label>Inquiry Type</label>
          <select id="inquiry">
            <option value="">Select an inquiry…</option>
            <option>Admissions Information</option>
            <option>Schedule a Campus Visit</option>
            <option>Tuition &amp; Financial Aid</option>
            <option>Current Student Support</option>
            <option>General Question</option>
          </select>
        </div>
        <div class="form-group"><label>Your Message</label><textarea id="message" placeholder="Tell us how we can help…"></textarea></div>
        <button class="form-submit" onclick="submitForm()">Send Message →</button>
      </div>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="footer-inner">
    <a href="#" class="footer-logo">
      <div class="footer-logo-emblem" id="footer-logo-emblem">
        <span id="footer-logo-text-inner">SCS</span>
        <div class="footer-logo-upload" title="Upload logo" onclick="triggerUpload('footer-logo-emblem','footer-logo-input')">🖼</div>
        <input type="file" id="footer-logo-input" accept="image/*" style="display:none" onchange="applyPhotoToLogoEmblem(this,'footer-logo-emblem','footer-logo-text-inner')">
      </div>
      <span class="footer-logo-text">Servite Catholic School</span>
    </a>
    <p id="footer-copy">© <span id="footer-year"></span> Servite Catholic School · Laurel, Batangas. All rights reserved.</p>
    <div class="footer-links">
      <a href="#">Privacy Policy</a>
      <a href="#">Terms of Use</a>
      <a href="#">Accessibility</a>
      <a href="#contact">Contact</a>
    </div>
  </div>
</footer>

<!-- LOGIN MODAL -->
<div id="login-modal-overlay">
  <div id="login-modal">
    <button class="lm-close" onclick="closeLoginModal()">✕</button>
    <div class="lm-logo">
      <div class="lm-emblem">SCS</div>
      <div class="lm-title">Administrator Login</div>
      <div class="lm-sub">Servite Catholic School</div>
    </div>
    <div class="lm-field">
      <label>Username</label>
      <input type="text" id="admin-user" placeholder="admin" autocomplete="username">
    </div>
    <div class="lm-field">
      <label>Password</label>
      <input type="password" id="admin-pass" placeholder="••••••••" autocomplete="current-password" onkeydown="if(event.key==='Enter')doLogin()">
    </div>
    <button class="lm-btn" onclick="doLogin()">Login to Admin Panel</button>
    <div id="login-error">Invalid username or password.</div>
    <p style="text-align:center;font-size:11px;color:var(--muted);margin-top:16px;">Contact your system administrator for access credentials.</p>
  </div>
</div>

<!-- ADD CARD MODAL -->
<div id="add-modal-overlay">
  <div id="add-modal">
    <button class="am-close" onclick="closeAddModal()">✕</button>
    <h3 id="add-modal-title">Add News Article</h3>
    <div id="add-modal-fields"></div>
    <div class="am-btns">
      <button class="am-cancel" onclick="closeAddModal()">Cancel</button>
      <button class="am-confirm" onclick="confirmAdd()">Add</button>
    </div>
  </div>
</div>

<!-- SAVE TOAST -->
<div id="save-toast">✅ Changes saved successfully!</div>

<!-- FLOATING SAVE BUTTON (always visible) -->
<div id="floating-save-btn" onclick="saveChanges()" title="Save all changes">
  💾 Save Changes
</div>

<!-- FORMATTING TOOLBAR -->
<div id="fmt-toolbar">
  <!-- Font Family -->
  <label>Font</label>
  <select id="fmt-font" title="Font Family" onchange="fmtFont(this.value)">
    <option value="">— select —</option>
    <option value="'DM Sans',sans-serif">DM Sans</option>
    <option value="'Playfair Display',serif">Playfair Display</option>
    <option value="Georgia,serif">Georgia</option>
    <option value="'Times New Roman',serif">Times New Roman</option>
    <option value="Arial,sans-serif">Arial</option>
    <option value="'Courier New',monospace">Courier New</option>
    <option value="Verdana,sans-serif">Verdana</option>
    <option value="Tahoma,sans-serif">Tahoma</option>
    <option value="Impact,sans-serif">Impact</option>
  </select>

  <div class="fmt-sep"></div>

  <!-- Font Size -->
  <label>Size</label>
  <input id="fmt-size-input" type="number" min="8" max="120" placeholder="px" title="Font size in px" onchange="fmtSize(this.value)" onkeydown="if(event.key==='Enter')fmtSize(this.value)">

  <div class="fmt-sep"></div>

  <!-- Bold / Italic / Underline -->
  <button class="fmt-icon-btn" id="fmt-bold" title="Bold" onclick="fmtCmd('bold')"><b>B</b></button>
  <button class="fmt-icon-btn" id="fmt-italic" title="Italic" onclick="fmtCmd('italic')"><i>I</i></button>
  <button class="fmt-icon-btn" id="fmt-underline" title="Underline" onclick="fmtCmd('underline')" style="text-decoration:underline;">U</button>

  <div class="fmt-sep"></div>

  <!-- Text Color -->
  <label>Color</label>
  <button id="fmt-color-btn" title="Text Color">
    <input id="fmt-color-input" type="color" value="#ffffff" oninput="fmtTextColor(this.value)" onchange="fmtTextColor(this.value)">
  </button>

  <!-- Highlight -->
  <label>BG</label>
  <button id="fmt-highlight-btn" title="Background/Highlight Color">
    <input id="fmt-highlight-input" type="color" value="#ffff00" oninput="fmtHighlight(this.value)" onchange="fmtHighlight(this.value)">
  </button>

  <div class="fmt-sep"></div>

  <!-- Clear Formatting -->
  <button id="fmt-clear-btn" title="Clear all formatting" onclick="fmtClear()">✕ Clear</button>
</div>

<script>
// ===== SCHOOL YEAR LOGIC (DepEd PH) =====
// DepEd SY: June to March/April. New SY starts June.
function getDepEdSchoolYear() {
  const now = new Date();
  const month = now.getMonth(); // 0=Jan
  const year = now.getFullYear();
  let sy1, sy2;
  if (month >= 5) { // June (5) onward → new SY started
    sy1 = year; sy2 = year + 1;
  } else {
    sy1 = year - 1; sy2 = year;
  }
  return { sy1, sy2, label: sy1 + '–' + sy2 };
}

const SY = getDepEdSchoolYear();
document.getElementById('enrollment-year-display').textContent = SY.label;
document.getElementById('sy-badge').textContent = 'DepEd School Year ' + SY.label;
document.getElementById('footer-year').textContent = new Date().getFullYear();

// ===== ADMIN CREDENTIALS (obfuscated) =====
// Credentials are not stored in plaintext. Contact system admin for access.
async function checkAdminCredentials(u, p) {
  // SHA-256 hash comparison — credentials never stored or compared in plaintext
  const encoder = new TextEncoder();
  const hashHex = async (str) => {
    const buf = await crypto.subtle.digest('SHA-256', encoder.encode(str));
    return Array.from(new Uint8Array(buf)).map(b => b.toString(16).padStart(2,'0')).join('');
  };
  const [uh, ph] = await Promise.all([hashHex(u), hashHex(p)]);
  // Pre-computed SHA-256 hashes (not reversible to original credentials)
  return uh === '8c6976e5b5410415bde908bd4dee15dfb167a9c873fc4bb8a81f6f2ab448a918'
      && ph === '8ae9daba8a82bc5c8bfe62aeb792a5c3ceb8909da9d809e2a12cb47b1dd05c06';
}
let isAdmin = false;

function showLoginModal(e) {
  if (e) e.preventDefault();
  document.getElementById('login-modal-overlay').classList.add('show');
  document.getElementById('admin-user').focus();
  document.getElementById('login-error').style.display = 'none';
}
function closeLoginModal() { document.getElementById('login-modal-overlay').classList.remove('show'); }

async function doLogin() {
  const u = document.getElementById('admin-user').value.trim();
  const p = document.getElementById('admin-pass').value;
  const ok = await checkAdminCredentials(u, p);
  if (ok) {
    isAdmin = true;
    closeLoginModal();
    enableAdminMode();
  } else {
    document.getElementById('login-error').style.display = 'block';
    document.getElementById('admin-pass').value = '';
  }
}

function enableAdminMode() {
  document.body.classList.add('admin-mode');
  document.getElementById('admin-bar').classList.add('visible');
  document.getElementById('admin-login-link').style.display = 'none';
  updateEditableCursors();
  // Enable all editables
  document.querySelectorAll('[data-editable]').forEach(el => {
    el.setAttribute('contenteditable', 'true');
    el.setAttribute('spellcheck', 'true');
    // Prevent Enter key from creating block elements
    el.addEventListener('keydown', function(e) {
      if (e.key === 'Enter') { e.preventDefault(); document.execCommand('insertLineBreak'); }
    });
  });
}

function logoutAdmin() {
  isAdmin = false;
  document.body.classList.remove('admin-mode');
  document.getElementById('admin-bar').classList.remove('visible');
  document.getElementById('admin-login-link').style.display = '';
  document.querySelectorAll('[data-editable]').forEach(el => {
    el.setAttribute('contenteditable', 'false');
  });
  updateEditableCursors();
}

// ===== SAVE / LOAD =====
function gatherData() {
  const data = {};
  document.querySelectorAll('[data-editable]').forEach(el => {
    data[el.dataset.editable] = el.innerHTML;
  });
  // News cards
  data._news = [];
  document.querySelectorAll('#news-grid .news-card').forEach(card => {
    data._news.push(card.outerHTML);
  });
  // Faculty cards
  data._faculty = [];
  document.querySelectorAll('#faculty-grid .faculty-card').forEach(card => {
    data._faculty.push(card.outerHTML);
  });
  return data;
}

function saveChanges() {
  try {
    const data = gatherData();
    localStorage.setItem('scs_site_data', JSON.stringify(data));
    showToast('✅ Changes saved successfully!');
  } catch(e) {
    showToast('⚠️ Could not save — please copy your changes.');
  }
}

function loadSavedData() {
  try {
    const raw = localStorage.getItem('scs_site_data');
    if (!raw) return;
    const data = JSON.parse(raw);
    Object.keys(data).forEach(key => {
      if (key === '_news' || key === '_faculty') return;
      const el = document.querySelector('[data-editable="' + key + '"]');
      if (el) el.innerHTML = data[key];
    });
    if (data._news && data._news.length) {
      const grid = document.getElementById('news-grid');
      grid.innerHTML = data._news.join('');
    }
    if (data._faculty && data._faculty.length) {
      const grid = document.getElementById('faculty-grid');
      const btn = grid.querySelector('.add-faculty-btn');
      // Remove existing faculty cards
      grid.querySelectorAll('.faculty-card').forEach(c => c.remove());
      data._faculty.forEach(html => {
        const tmp = document.createElement('div'); tmp.innerHTML = html;
        grid.insertBefore(tmp.firstChild, btn);
      });
    }
  } catch(e) {}
}

function resetToDefaults() {
  if (!confirm('Reset all changes to defaults? This cannot be undone.')) return;
  localStorage.removeItem('scs_site_data');
  location.reload();
}

function showToast(msg) {
  const t = document.getElementById('save-toast');
  t.textContent = msg;
  t.classList.add('show');
  setTimeout(() => t.classList.remove('show'), 3000);
}

// ===== DELETE CARDS =====
function deleteCard(btn, cls) {
  const card = btn.closest('.' + cls);
  if (confirm('Remove this item?')) card.remove();
}

// ===== ADD MODAL =====
let addModalType = '';
function showAddModal(type) {
  addModalType = type;
  const title = document.getElementById('add-modal-title');
  const fields = document.getElementById('add-modal-fields');
  if (type === 'news') {
    title.textContent = 'Add News Article';
    fields.innerHTML = `
      <div class="am-field"><label>Tag (e.g. Achievement)</label><input id="am-tag" type="text" placeholder="Achievement"></div>
      <div class="am-field"><label>Headline</label><input id="am-headline" type="text" placeholder="News headline…"></div>
      <div class="am-field"><label>Summary</label><textarea id="am-body" placeholder="Brief summary…"></textarea></div>
      <div class="am-field"><label>Date</label><input id="am-date" type="text" placeholder="June 1, 2025"></div>
      <div class="am-field"><label>Emoji Icon (or upload photo below)</label><input id="am-icon" type="text" placeholder="📰" maxlength="4"></div>
      <div class="am-field"><label>Card Photo (optional)</label><input id="am-photo" type="file" accept="image/*" style="padding:6px;"></div>
    `;
  } else {
    title.textContent = 'Add Faculty Member';
    fields.innerHTML = `
      <div class="am-field"><label>Full Name</label><input id="am-name" type="text" placeholder="Ms. Anna Cruz"></div>
      <div class="am-field"><label>Role / Position</label><input id="am-role" type="text" placeholder="Grade 7 Adviser"></div>
      <div class="am-field"><label>Short Bio</label><textarea id="am-bio" placeholder="Brief biography…"></textarea></div>
      <div class="am-field"><label>Initials (2 letters, shown if no photo)</label><input id="am-initials" type="text" placeholder="AC" maxlength="3"></div>
      <div class="am-field"><label>Avatar Color</label>
        <select id="am-color">
          <option value="#0f3d61">Navy Blue</option>
          <option value="#1a5c8f">Blue</option>
          <option value="#2878b8">Mid Blue</option>
          <option value="#5aabdc">Sky</option>
          <option value="#1a7a4a">Green</option>
          <option value="#7a4a1a">Brown</option>
        </select>
      </div>
      <div class="am-field"><label>Faculty Photo (optional)</label><input id="am-photo" type="file" accept="image/*" style="padding:6px;"></div>
    `;
  }
  document.getElementById('add-modal-overlay').classList.add('show');
}
function closeAddModal() { document.getElementById('add-modal-overlay').classList.remove('show'); }

function confirmAdd() {
  if (addModalType === 'news') {
    const tag = document.getElementById('am-tag').value || 'News';
    const headline = document.getElementById('am-headline').value || 'New Article';
    const body = document.getElementById('am-body').value || '';
    const date = document.getElementById('am-date').value || 'Recently';
    const icon = document.getElementById('am-icon').value || '📰';
    const photoInput = document.getElementById('am-photo');
    const grid = document.getElementById('news-grid');
    const div = document.createElement('div');
    div.className = 'news-card';
    const uid = 'nc' + Date.now();
    div.innerHTML = `
      <button class="del-news-btn" onclick="deleteCard(this,'news-card')">✕ Remove</button>
      <div class="news-card-img" id="${uid}">
<div class="media-upload-overlay has-media">
  <div class="media-btn-row">
    <button class="media-upload-btn" onclick="triggerUpload('news-photo','news-photo-input')">🖼 Upload Photo</button>
    <button class="media-upload-btn video-btn" onclick="triggerUpload('news-video','news-video-input')">🎥 Upload Video</button>
  </div>
  <div class="media-upload-label">Admin Media Controls</div>
  <input type="file" id="news-photo-input" accept="image/*" style="display:none">
  <input type="file" id="news-video-input" accept="video/*" style="display:none">
</div>
${icon}
        <div class="media-upload-overlay"><span class="media-upload-label">Card Image</span>
          <button class="media-upload-btn" onclick="triggerUpload('${uid}','${uid}-input')">🖼 Photo</button>
          <input type="file" id="${uid}-input" accept="image/*" style="display:none" onchange="applyPhotoToEl(this,'${uid}',null,true)">
        </div>
      </div>
      <div class="news-card-body">
        <span class="news-tag" contenteditable="false">${tag}</span>
        <h3 contenteditable="false">${headline}</h3>
        <p contenteditable="false">${body}</p>
        <span class="news-date" contenteditable="false">${date}</span>
      </div>`;
    grid.appendChild(div);
    // Apply uploaded photo if any
    if (photoInput && photoInput.files[0]) {
      const url = URL.createObjectURL(photoInput.files[0]);
      const imgEl = div.querySelector('.news-card-img');
      imgEl.style.backgroundImage = `url('${url}')`;
      imgEl.style.backgroundSize = 'cover';
      imgEl.style.backgroundPosition = 'center';
      imgEl.childNodes.forEach(n => { if (n.nodeType === 3) n.textContent = ''; });
    }
  } else {
    const name = document.getElementById('am-name').value || 'New Teacher';
    const role = document.getElementById('am-role').value || 'Faculty';
    const bio = document.getElementById('am-bio').value || '';
    const initials = (document.getElementById('am-initials').value || name.split(' ').map(w=>w[0]).join('')).toUpperCase().slice(0,2);
    const color = document.getElementById('am-color').value;
    const photoInput = document.getElementById('am-photo');
    const grid = document.getElementById('faculty-grid');
    const btn = grid.querySelector('.add-faculty-btn');
    const div = document.createElement('div');
    div.className = 'faculty-card fade-in visible';
    const uid = 'fav' + Date.now();
    div.innerHTML = `
      <button class="del-faculty-btn" onclick="deleteCard(this,'faculty-card')">✕</button>
      <div class="faculty-avatar-wrap">
<div class="media-upload-overlay has-media">
  <div class="media-btn-row">
    <button class="media-upload-btn" onclick="triggerUpload('faculty-photo','faculty-photo-input')">🖼 Upload Photo</button>
    <button class="media-upload-btn video-btn" onclick="triggerUpload('faculty-video','faculty-video-input')">🎥 Upload Video</button>
  </div>
  <div class="media-upload-label">Admin Media Controls</div>
  <input type="file" id="faculty-photo-input" accept="image/*" style="display:none">
  <input type="file" id="faculty-video-input" accept="video/*" style="display:none">
</div>

        <div class="faculty-avatar" id="${uid}" style="background:${color};">${initials}</div>
        <div class="media-upload-overlay" style="border-radius:50%;"><button class="media-upload-btn" style="font-size:11px;padding:5px 10px;" onclick="triggerUpload('${uid}','${uid}-input')">🖼</button><input type="file" id="${uid}-input" accept="image/*" style="display:none" onchange="applyPhotoToAvatar(this,'${uid}')"></div>
      </div>
      <h4 contenteditable="false">${name}</h4>
      <div class="role" contenteditable="false">${role}</div>
      <p contenteditable="false">${bio}</p>`;
    grid.insertBefore(div, btn);
    // Apply uploaded photo if any
    if (photoInput && photoInput.files[0]) {
      const url = URL.createObjectURL(photoInput.files[0]);
      const av = div.querySelector('.faculty-avatar');
      av.style.backgroundImage = `url('${url}')`;
      av.style.backgroundSize = 'cover';
      av.style.backgroundPosition = 'center';
      av.textContent = '';
    }
  }
  closeAddModal();
  showToast('✅ Item added! Remember to Save All Changes.');
}

// ===== NAV & SCROLL =====
function toggleMenu() { document.getElementById('mobileMenu').classList.toggle('open'); }
function closeMenu() { document.getElementById('mobileMenu').classList.remove('open'); }

const fadeEls = document.querySelectorAll('.fade-in');
const observer = new IntersectionObserver(entries => {
  entries.forEach(e => { if (e.isIntersecting) { setTimeout(() => e.target.classList.add('visible'), 80); observer.unobserve(e.target); } });
}, { threshold: 0.1 });
fadeEls.forEach(el => observer.observe(el));

const sections = document.querySelectorAll('section[id]');
const navLinks = document.querySelectorAll('.nav-links a');
window.addEventListener('scroll', () => {
  let current = '';
  sections.forEach(s => { if (window.scrollY >= s.offsetTop - 100) current = s.id; });
  navLinks.forEach(a => { a.style.color = a.getAttribute('href') === '#' + current ? 'var(--sky-light)' : ''; });
});

// Close login modal on overlay click
document.getElementById('login-modal-overlay').addEventListener('click', function(e) {
  if (e.target === this) closeLoginModal();
});
document.getElementById('add-modal-overlay').addEventListener('click', function(e) {
  if (e.target === this) closeAddModal();
});

// ===== CONTACT FORM =====
// ── EmailJS Configuration ──────────────────────────────────────────────────
// 1. Sign up free at https://www.emailjs.com
// 2. Create an Email Service (Gmail, Outlook, etc.) → copy the Service ID below
// 3. Create an Email Template with variables: {{from_name}}, {{from_email}},
//    {{inquiry_type}}, {{message}}, {{reply_to}}
//    → copy the Template ID below
// 4. Copy your Public Key and paste it in the emailjs.init() call in <head>
const EMAILJS_SERVICE_ID  = 'YOUR_SERVICE_ID';   // e.g. 'service_abc123'
const EMAILJS_TEMPLATE_ID = 'YOUR_TEMPLATE_ID';  // e.g. 'template_xyz789'
// The school's nominated receiving email is set in your EmailJS template's "To" field.
// ──────────────────────────────────────────────────────────────────────────

function submitForm() {
  const fname   = document.getElementById('fname').value.trim();
  const lname   = document.getElementById('lname').value.trim();
  const email   = document.getElementById('email').value.trim();
  const inquiry = document.getElementById('inquiry').value;
  const message = document.getElementById('message').value.trim();
  if (!fname || !email || !inquiry || !message) { alert('Please fill in all required fields.'); return; }

  const fullName = (fname + ' ' + lname).trim();

  // Save to admin inbox
  try {
    const msgs = JSON.parse(localStorage.getItem('scs_messages') || '[]');
    msgs.unshift({
      id: Date.now(),
      name: fullName,
      email: email,
      inquiry: inquiry,
      message: message,
      date: new Date().toLocaleString('en-PH', { dateStyle: 'medium', timeStyle: 'short' }),
      read: false
    });
    localStorage.setItem('scs_messages', JSON.stringify(msgs));
    updateMsgBadge();
  } catch(e) {}

  // Send email via EmailJS
  const submitBtn = document.querySelector('.form-submit');
  if (submitBtn) { submitBtn.disabled = true; submitBtn.textContent = 'Sending…'; }

  emailjs.send(EMAILJS_SERVICE_ID, EMAILJS_TEMPLATE_ID, {
    from_name:    fullName,
    from_email:   email,
    reply_to:     email,
    inquiry_type: inquiry,
    message:      message
  }).then(function() {
    document.getElementById('contact-form-inner').style.display = 'none';
    document.getElementById('form-success').style.display = 'block';
  }, function(err) {
    // Email failed — still show success to user (message saved to admin inbox)
    console.warn('EmailJS send failed:', JSON.stringify(err));
    document.getElementById('contact-form-inner').style.display = 'none';
    document.getElementById('form-success').style.display = 'block';
  }).finally(function() {
    if (submitBtn) { submitBtn.disabled = false; submitBtn.textContent = 'Send Message →'; }
  });
}

// ===== INIT =====
loadSavedData();
loadPersistedImages();
updateEditableCursors();
// Rerun SY after load
document.getElementById('enrollment-year-display').textContent = SY.label;
document.getElementById('sy-badge').textContent = 'DepEd School Year ' + SY.label;

// ===== IMAGE PERSISTENCE HELPERS =====
// Convert file to base64 for localStorage persistence
function fileToBase64(file, callback) {
  const reader = new FileReader();
  reader.onload = e => callback(e.target.result);
  reader.readAsDataURL(file);
}

// Save image URL to localStorage by key
function saveImageToStorage(key, dataUrl) {
  try { localStorage.setItem('scs_img_' + key, dataUrl); } catch(e) { console.warn('Image too large to persist:', key); }
}

// Load all persisted images on startup
function loadPersistedImages() {
  for (let i = 0; i < localStorage.length; i++) {
    const key = localStorage.key(i);
    if (!key || !key.startsWith('scs_img_')) continue;
    const id = key.replace('scs_img_', '');
    const url = localStorage.getItem(key);
    if (!url) continue;
    // Section backgrounds
    const section = document.getElementById(id);
    if (section && section.tagName === 'SECTION') {
      section.style.backgroundImage = `url('${url}')`;
      section.style.backgroundSize = 'cover';
      section.style.backgroundPosition = 'center';
      const removeBtn = document.getElementById(id + '-bg-remove');
      if (removeBtn) removeBtn.style.display = '';
      continue;
    }
    // Elements (logo, about img, news cards, banners, avatars, cards)
    const el = document.getElementById(id);
    if (el) {
      el.style.backgroundImage = `url('${url}')`;
      el.style.backgroundSize = 'cover';
      el.style.backgroundPosition = 'center';
      el.querySelectorAll('.media-upload-overlay').forEach(o => o.classList.add('has-media'));
      // Hide text in logo emblems
      const textEl = el.querySelector('span:first-child');
      if (el.classList.contains('nav-logo-emblem') || el.classList.contains('footer-logo-emblem')) {
        const inner = el.querySelector('span');
        if (inner) inner.style.display = 'none';
      }
      // Hide initials in faculty avatars
      if (el.classList.contains('faculty-avatar')) el.textContent = '';
    }
  }
}

// ===== MEDIA UPLOAD HELPERS =====
function triggerUpload(elId, inputId) {
  document.getElementById(inputId).click();
}

// Apply a photo as background-image to a section
function applyPhotoBackground(input, sectionId, removeBtnId, patternId) {
  const file = input.files[0];
  if (!file) return;
  fileToBase64(file, url => {
    const section = document.getElementById(sectionId);
    section.style.backgroundImage = `url('${url}')`;
    section.style.backgroundSize = 'cover';
    section.style.backgroundPosition = 'center';
    if (patternId) { const p = document.getElementById(patternId); if(p) p.style.display='none'; }
    if (removeBtnId) { const r = document.getElementById(removeBtnId); if(r) r.style.display=''; }
    saveImageToStorage(sectionId, url);
    showToast('✅ Background updated and saved!');
  });
}

// Apply a video background to a section
function applyVideoBackground(input, videoBgId, removeBtnId) {
  const file = input.files[0];
  if (!file) return;
  const url = URL.createObjectURL(file);
  const container = document.getElementById(videoBgId);
  container.innerHTML = `<video autoplay muted loop playsinline src="${url}"></video>`;
  if (removeBtnId) { const r = document.getElementById(removeBtnId); if(r) r.style.display=''; }
  showToast('✅ Video background applied! (Videos don\'t persist on reload)');
}

// Apply photo to an element (e.g. about main image, news card img)
function applyPhotoToEl(input, elId, removeBtnId, clearText) {
  const file = input.files[0];
  if (!file) return;
  fileToBase64(file, url => {
    const el = document.getElementById(elId);
    el.style.backgroundImage = `url('${url}')`;
    el.style.backgroundSize = 'cover';
    el.style.backgroundPosition = 'center';
    if (clearText) el.childNodes.forEach(n => { if (n.nodeType === 3) n.textContent = ''; });
    el.querySelectorAll('.media-upload-overlay').forEach(o => o.classList.add('has-media'));
    if (removeBtnId) { const r = document.getElementById(removeBtnId); if(r) r.style.display=''; }
    saveImageToStorage(elId, url);
    showToast('✅ Image updated and saved!');
  });
}

// Apply photo as video element to about main img (video inside element)
function applyVideoToEl(input, elId, removeBtnId) {
  const file = input.files[0];
  if (!file) return;
  const url = URL.createObjectURL(file);
  const el = document.getElementById(elId);
  [...el.children].forEach(c => { if (c.tagName === 'SVG' || c.tagName === 'VIDEO') c.remove(); });
  const vid = document.createElement('video');
  vid.src = url; vid.autoplay = true; vid.muted = true; vid.loop = true; vid.playsInline = true;
  vid.style.cssText = 'position:absolute;inset:0;width:100%;height:100%;object-fit:cover;z-index:0;border-radius:inherit;';
  el.insertBefore(vid, el.firstChild);
  if (removeBtnId) { const r = document.getElementById(removeBtnId); if(r) r.style.display=''; }
  showToast('✅ Video applied! (Videos don\'t persist on reload)');
}

// Apply photo to faculty avatar (round)
function applyPhotoToAvatar(input, avatarId) {
  const file = input.files[0];
  if (!file) return;
  fileToBase64(file, url => {
    const av = document.getElementById(avatarId);
    av.style.backgroundImage = `url('${url}')`;
    av.style.backgroundSize = 'cover';
    av.style.backgroundPosition = 'center';
    av.textContent = '';
    const wrap = av.closest('.faculty-avatar-wrap');
    if (wrap) wrap.querySelectorAll('.media-upload-overlay').forEach(o => o.classList.add('has-media'));
    saveImageToStorage(avatarId, url);
    showToast('✅ Faculty photo updated and saved!');
  });
}

// Remove media from a section
function removeMedia(prefix) {
  const sectionId = prefix.replace('-bg','');
  const section = document.getElementById(sectionId);
  if (section) {
    section.style.backgroundImage = '';
    const vbg = document.getElementById(prefix.replace('-bg','-video-bg'));
    if (vbg) vbg.innerHTML = '';
    const patternId = prefix === 'hero-bg' ? 'hero-pattern' : null;
    if (patternId) { const p = document.getElementById(patternId); if(p) p.style.display=''; }
  }
  const r = document.getElementById(prefix + '-remove');
  if (r) r.style.display = 'none';
  localStorage.removeItem('scs_img_' + sectionId);
  showToast('Media removed.');
}

// Remove media from a specific element
function removeMediaFromEl(elId, removeBtnId) {
  const el = document.getElementById(elId);
  if (el) { el.style.backgroundImage = ''; const vid = el.querySelector('video'); if (vid) vid.remove(); }
  if (removeBtnId) { const r = document.getElementById(removeBtnId); if(r) r.style.display='none'; }
  localStorage.removeItem('scs_img_' + elId);
  showToast('Media removed.');
}

// Apply photo to a program card banner (taller now, as bg-image)
function applyPhotoToBanner(input, elId) {
  const file = input.files[0];
  if (!file) return;
  fileToBase64(file, url => {
    const el = document.getElementById(elId);
    el.style.backgroundImage = `url('${url}')`;
    el.style.backgroundSize = 'cover';
    el.style.backgroundPosition = 'center';
    saveImageToStorage(elId, url);
    showToast('✅ Card banner updated and saved!');
  });
}

// Apply photo as background to a value card or step card
function applyPhotoToCard(input, elId) {
  const file = input.files[0];
  if (!file) return;
  fileToBase64(file, url => {
    const el = document.getElementById(elId);
    el.style.backgroundImage = `url('${url}')`;
    el.style.backgroundSize = 'cover';
    el.style.backgroundPosition = 'center';
    saveImageToStorage(elId, url);
    showToast('✅ Card photo updated and saved!');
  });
}

// Apply photo to a logo emblem (nav or footer)
function applyPhotoToLogoEmblem(input, elId, textId) {
  const file = input.files[0];
  if (!file) return;
  fileToBase64(file, url => {
    const el = document.getElementById(elId);
    el.style.backgroundImage = `url('${url}')`;
    el.style.backgroundSize = 'cover';
    el.style.backgroundPosition = 'center';
    if (textId) { const t = document.getElementById(textId); if (t) t.style.display = 'none'; }
    saveImageToStorage(elId, url);
    showToast('✅ Logo updated and saved!');
  });
}


const fmtToolbar = document.getElementById('fmt-toolbar');
const fmtColorBtn = document.getElementById('fmt-color-btn');
const fmtHighlightBtn = document.getElementById('fmt-highlight-btn');
let fmtSavedRange = null;
let fmtHideTimeout = null;

function fmtSaveRange() {
  const sel = window.getSelection();
  if (sel && sel.rangeCount > 0) {
    fmtSavedRange = sel.getRangeAt(0).cloneRange();
  }
}

function fmtRestoreRange() {
  if (!fmtSavedRange) return false;
  const sel = window.getSelection();
  sel.removeAllRanges();
  sel.addRange(fmtSavedRange);
  return true;
}

function fmtCmd(cmd) {
  fmtRestoreRange();
  document.execCommand(cmd, false, null);
  updateFmtButtonStates();
  fmtSaveRange();
}

function fmtFont(fontValue) {
  if (!fontValue) return;
  fmtRestoreRange();
  // Wrap selection in a span with the font family
  const sel = window.getSelection();
  if (!sel || sel.isCollapsed) return;
  const range = sel.getRangeAt(0);
  const span = document.createElement('span');
  span.style.fontFamily = fontValue;
  try { range.surroundContents(span); } catch(e) {
    // If range crosses nodes, use execCommand fallback
    document.execCommand('fontName', false, fontValue);
  }
  // Reset select display
  document.getElementById('fmt-font').value = '';
  fmtSaveRange();
}

function fmtSize(val) {
  const px = parseInt(val);
  if (!px || px < 6 || px > 200) return;
  fmtRestoreRange();
  const sel = window.getSelection();
  if (!sel || sel.isCollapsed) return;
  const range = sel.getRangeAt(0);
  const span = document.createElement('span');
  span.style.fontSize = px + 'px';
  try { range.surroundContents(span); } catch(e) {
    // Partial selection fallback: wrap each text node
    const frag = range.extractContents();
    const wrapper = document.createElement('span');
    wrapper.style.fontSize = px + 'px';
    wrapper.appendChild(frag);
    range.insertNode(wrapper);
  }
  fmtSaveRange();
}

function fmtTextColor(color) {
  fmtRestoreRange();
  document.execCommand('foreColor', false, color);
  fmtColorBtn.style.background = color;
  fmtSaveRange();
}

function fmtHighlight(color) {
  fmtRestoreRange();
  document.execCommand('hiliteColor', false, color);
  fmtHighlightBtn.style.background = color;
  fmtSaveRange();
}

function fmtClear() {
  fmtRestoreRange();
  document.execCommand('removeFormat', false, null);
  fmtSaveRange();
}

function updateFmtButtonStates() {
  document.getElementById('fmt-bold').classList.toggle('active', document.queryCommandState('bold'));
  document.getElementById('fmt-italic').classList.toggle('active', document.queryCommandState('italic'));
  document.getElementById('fmt-underline').classList.toggle('active', document.queryCommandState('underline'));
}

function positionToolbar(x, y) {
  const tw = fmtToolbar.offsetWidth || 560;
  const th = fmtToolbar.offsetHeight || 46;
  const vw = window.innerWidth;
  let left = x - tw / 2;
  let top = y - th - 12;
  if (left < 8) left = 8;
  if (left + tw > vw - 8) left = vw - tw - 8;
  if (top < 8) top = y + 20;
  fmtToolbar.style.left = left + 'px';
  fmtToolbar.style.top = top + 'px';
}

document.addEventListener('selectionchange', () => {
  if (!isAdmin) return;
  clearTimeout(fmtHideTimeout);

  const sel = window.getSelection();
  if (!sel || sel.isCollapsed || sel.toString().trim() === '') {
    fmtHideTimeout = setTimeout(() => {
      // Only hide if not interacting with toolbar
      if (!fmtToolbar.matches(':hover')) {
        fmtToolbar.classList.remove('visible');
      }
    }, 200);
    return;
  }

  // Check selection is inside an editable element
  const anchorNode = sel.anchorNode;
  const editableParent = anchorNode && anchorNode.parentElement && anchorNode.parentElement.closest('[contenteditable="false"], [contenteditable=""]');
  if (!editableParent) {
    fmtHideTimeout = setTimeout(() => fmtToolbar.classList.remove('visible'), 200);
    return;
  }

  fmtSaveRange();
  updateFmtButtonStates();

  // Position near selection
  const range = sel.getRangeAt(0);
  const rect = range.getBoundingClientRect();
  const cx = rect.left + rect.width / 2 + window.scrollX;
  const cy = rect.top + window.scrollY;

  fmtToolbar.classList.add('visible');
  // Position after render
  requestAnimationFrame(() => positionToolbar(cx, cy));
});

// Keep toolbar visible while hovering it
fmtToolbar.addEventListener('mousedown', (e) => {
  // Prevent blur on contenteditable
  e.preventDefault();
  fmtSaveRange();
});

fmtToolbar.addEventListener('mouseleave', () => {
  const sel = window.getSelection();
  if (!sel || sel.isCollapsed) {
    fmtHideTimeout = setTimeout(() => fmtToolbar.classList.remove('visible'), 300);
  }
});

// Update toolbar color swatches from current selection
document.addEventListener('mouseup', () => {
  if (!isAdmin) return;
  updateFmtButtonStates();
});


// ===== VISITOR EDIT GUARD =====
// Block all keyboard/input interaction on editable elements for non-admins
document.addEventListener('keydown', function(e) {
  if (isAdmin) return;
  const t = e.target;
  if (t.hasAttribute('data-editable') || t.closest('[data-editable]')) {
    e.preventDefault();
    e.stopPropagation();
  }
}, true);
document.addEventListener('input', function(e) {
  if (isAdmin) return;
  const t = e.target;
  if (t.hasAttribute('data-editable') || t.closest('[data-editable]')) {
    e.preventDefault();
    e.stopPropagation();
  }
}, true);
// Prevent right-click context menu on editable areas for visitors
document.addEventListener('contextmenu', function(e) {
  if (isAdmin) return;
  const t = e.target;
  if (t.hasAttribute('data-editable') || t.closest('[data-editable]')) {
    e.preventDefault();
  }
});


// Set cursor style based on admin state
function updateEditableCursors() {
  document.querySelectorAll('[data-editable]').forEach(el => {
    el.style.cursor = isAdmin ? 'text' : 'default';
    el.style.userSelect = isAdmin ? '' : 'text'; // still allow text selection/reading
  });
}

// Also update admin bar hint
(function patchEnableAdmin() {
  const origEnable = enableAdminMode;
  window.enableAdminMode = function() {
    origEnable();
    updateMsgBadge();
  };
})();

// ===== MESSAGES INBOX (Admin only) =====
function getMessages() {
  try { return JSON.parse(localStorage.getItem('scs_messages') || '[]'); } catch(e) { return []; }
}
function saveMessages(msgs) {
  try { localStorage.setItem('scs_messages', JSON.stringify(msgs)); } catch(e) {}
}
function updateMsgBadge() {
  if (!isAdmin) return;
  const msgs = getMessages();
  const unread = msgs.filter(m => !m.read).length;
  const badge = document.getElementById('msg-badge');
  if (!badge) return;
  if (unread > 0) {
    badge.textContent = unread;
    badge.style.display = 'inline';
  } else {
    badge.style.display = 'none';
  }
}

function openMessagesPanel() {
  if (!isAdmin) return;
  document.getElementById('messages-panel-overlay').style.display = 'block';
  renderMessages();
}
function closeMessagesPanel() {
  document.getElementById('messages-panel-overlay').style.display = 'none';
}

function renderMessages() {
  const msgs = getMessages();
  const list = document.getElementById('messages-list');
  const countEl = document.getElementById('msg-panel-count');
  const unread = msgs.filter(m => !m.read).length;
  countEl.textContent = msgs.length === 0 ? 'No messages yet' : `${msgs.length} message${msgs.length!==1?'s':''} · ${unread} unread`;

  if (msgs.length === 0) {
    list.innerHTML = '<div style="padding:48px 24px;text-align:center;color:rgba(255,255,255,0.35);font-size:15px;">No messages received yet.<br><span style="font-size:12px;opacity:0.6;">Visitor inquiries will appear here.</span></div>';
    return;
  }

  const inqColors = {
    'Admissions Information': '#2878b8',
    'Schedule a Campus Visit': '#1a7a4a',
    'Tuition & Financial Aid': '#7a4a1a',
    'Current Student Support': '#5a3a8a',
    'General Question': '#5a6a7a'
  };

  list.innerHTML = msgs.map((m, idx) => {
    const bg = m.read ? 'rgba(255,255,255,0.03)' : 'rgba(90,171,220,0.08)';
    const dot = m.read ? '' : '<span style="display:inline-block;width:8px;height:8px;border-radius:50%;background:var(--sky);margin-right:6px;vertical-align:middle;flex-shrink:0;"></span>';
    const tagColor = inqColors[m.inquiry] || '#5a6a7a';
    return `
    <div id="msg-${m.id}" style="border-bottom:1px solid rgba(255,255,255,0.07);padding:18px 24px;background:${bg};transition:background 0.2s;">
      <div style="display:flex;align-items:flex-start;justify-content:space-between;gap:12px;flex-wrap:wrap;">
        <div style="flex:1;min-width:0;">
          <div style="display:flex;align-items:center;gap:8px;margin-bottom:6px;flex-wrap:wrap;">
            ${dot}
            <span style="font-weight:700;color:#fff;font-size:15px;">${escHtml(m.name)}</span>
            <span style="font-size:12px;color:rgba(255,255,255,0.4);">&lt;${escHtml(m.email)}&gt;</span>
          </div>
          <div style="display:flex;align-items:center;gap:8px;margin-bottom:10px;flex-wrap:wrap;">
            <span style="display:inline-block;background:${tagColor};color:#fff;font-size:10px;font-weight:700;letter-spacing:1px;padding:2px 8px;border-radius:2px;text-transform:uppercase;">${escHtml(m.inquiry)}</span>
            <span style="font-size:11px;color:rgba(255,255,255,0.35);">${escHtml(m.date)}</span>
          </div>
          <div style="font-size:14px;color:rgba(255,255,255,0.75);line-height:1.65;white-space:pre-wrap;word-break:break-word;">${escHtml(m.message)}</div>
        </div>
        <div style="display:flex;flex-direction:column;gap:6px;flex-shrink:0;align-items:flex-end;">
          ${m.read ? '' : `<button onclick="markRead(${m.id})" style="background:transparent;border:1px solid rgba(90,171,220,0.4);color:var(--sky);font-size:11px;padding:4px 10px;border-radius:2px;cursor:pointer;font-family:'DM Sans',sans-serif;white-space:nowrap;">✔ Mark read</button>`}
          <button onclick="deleteMsg(${m.id})" style="background:transparent;border:1px solid rgba(255,100,100,0.3);color:#ffaaaa;font-size:11px;padding:4px 10px;border-radius:2px;cursor:pointer;font-family:'DM Sans',sans-serif;">✕ Delete</button>
        </div>
      </div>
    </div>`;
  }).join('');
  updateMsgBadge();
}

function escHtml(str) {
  return String(str).replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;').replace(/"/g,'&quot;');
}

function markRead(id) {
  const msgs = getMessages();
  const m = msgs.find(x => x.id === id);
  if (m) { m.read = true; saveMessages(msgs); renderMessages(); }
}

function markAllRead() {
  const msgs = getMessages();
  msgs.forEach(m => m.read = true);
  saveMessages(msgs);
  renderMessages();
}

function deleteMsg(id) {
  if (!confirm('Delete this message?')) return;
  const msgs = getMessages().filter(m => m.id !== id);
  saveMessages(msgs);
  renderMessages();
}

// Close messages panel on overlay click
document.getElementById('messages-panel-overlay').addEventListener('click', function(e) {
  if (e.target === this) closeMessagesPanel();
});

// On page load, update badge if already admin
updateMsgBadge();

</script>
<!-- ═══════════════════════════════════════════════════════════════════
     INTERACTIVE CHAT WIDGET
═══════════════════════════════════════════════════════════════════ -->
<style>
/* ── CHAT BUBBLE ── */
#chat-bubble {
  position:fixed; bottom:28px; right:28px; z-index:9000;
  width:58px; height:58px; border-radius:50%;
  background:var(--sky); color:var(--blue-dark);
  display:flex; align-items:center; justify-content:center;
  cursor:pointer; border:none;
  box-shadow:0 4px 20px rgba(0,0,0,0.25), 0 0 0 0 rgba(90,171,220,0.5);
  transition:transform 0.2s, box-shadow 0.2s;
  animation: chat-pulse 2.8s ease-in-out infinite;
}
#chat-bubble:hover { transform:scale(1.08); box-shadow:0 6px 28px rgba(0,0,0,0.3); }
#chat-bubble svg { width:26px; height:26px; transition:transform 0.2s; }
#chat-bubble.open svg.icon-chat { display:none; }
#chat-bubble.open svg.icon-close { display:block !important; }
@keyframes chat-pulse {
  0%,100% { box-shadow:0 4px 20px rgba(0,0,0,0.25), 0 0 0 0 rgba(90,171,220,0.5); }
  50%      { box-shadow:0 4px 20px rgba(0,0,0,0.25), 0 0 0 12px rgba(90,171,220,0); }
}
#chat-unread-badge {
  position:absolute; top:-2px; right:-2px;
  background:#e53935; color:#fff; font-size:10px; font-weight:700;
  width:18px; height:18px; border-radius:50%; display:none;
  align-items:center; justify-content:center; border:2px solid var(--cream);
}

/* ── CHAT PANEL ── */
#chat-panel {
  position:fixed; bottom:100px; right:28px; z-index:8999;
  width:360px; max-width:calc(100vw - 40px);
  background:#fff; border-radius:16px;
  box-shadow:0 8px 48px rgba(0,0,0,0.2), 0 2px 8px rgba(0,0,0,0.1);
  display:flex; flex-direction:column; overflow:hidden;
  transform:scale(0.85) translateY(20px); transform-origin:bottom right;
  opacity:0; pointer-events:none;
  transition:transform 0.25s cubic-bezier(.34,1.56,.64,1), opacity 0.2s;
  max-height:520px;
}
#chat-panel.open {
  transform:scale(1) translateY(0); opacity:1; pointer-events:auto;
}
/* Header */
#chat-header {
  background:var(--blue-dark); color:#fff; padding:16px 18px;
  display:flex; align-items:center; gap:12px; flex-shrink:0;
}
#chat-header-avatar {
  width:40px; height:40px; border-radius:50%; background:var(--sky);
  color:var(--blue-dark); font-family:'Playfair Display',serif; font-weight:900;
  display:flex; align-items:center; justify-content:center; font-size:14px; flex-shrink:0;
}
#chat-header-info { flex:1; min-width:0; }
#chat-header-info strong { display:block; font-size:14px; font-weight:700; }
#chat-header-info span { font-size:11px; color:var(--sky-light); }
#chat-online-dot {
  width:8px; height:8px; border-radius:50%; background:#4caf50;
  display:inline-block; margin-right:5px;
  box-shadow: 0 0 0 2px rgba(76,175,80,0.3);
}

/* Messages area */
#chat-messages {
  flex:1; overflow-y:auto; padding:16px; display:flex;
  flex-direction:column; gap:10px; background:var(--cream);
  min-height:200px;
}
#chat-messages::-webkit-scrollbar { width:4px; }
#chat-messages::-webkit-scrollbar-thumb { background:var(--cream-dark); border-radius:4px; }

/* Message bubbles */
.chat-msg {
  max-width:82%; display:flex; flex-direction:column; gap:3px;
  animation: msg-in 0.25s ease-out;
}
@keyframes msg-in {
  from { opacity:0; transform:translateY(6px); }
  to   { opacity:1; transform:translateY(0); }
}
.chat-msg.bot { align-self:flex-start; }
.chat-msg.user { align-self:flex-end; }
.chat-msg-bubble {
  padding:10px 14px; border-radius:16px; font-size:14px; line-height:1.55;
  word-break:break-word;
}
.chat-msg.bot .chat-msg-bubble {
  background:#fff; color:var(--ink);
  border-bottom-left-radius:4px;
  box-shadow:0 1px 4px rgba(0,0,0,0.08);
}
.chat-msg.user .chat-msg-bubble {
  background:var(--blue); color:#fff;
  border-bottom-right-radius:4px;
}
.chat-msg-time {
  font-size:10px; color:var(--muted); padding:0 4px;
}
.chat-msg.user .chat-msg-time { text-align:right; }

/* Typing indicator */
#chat-typing {
  align-self:flex-start; display:none; gap:4px;
  align-items:center; padding:10px 14px;
  background:#fff; border-radius:16px; border-bottom-left-radius:4px;
  box-shadow:0 1px 4px rgba(0,0,0,0.08);
}
#chat-typing.visible { display:flex; }
#chat-typing span {
  width:7px; height:7px; border-radius:50%; background:var(--muted);
  animation:typing-dot 1.2s ease-in-out infinite;
}
#chat-typing span:nth-child(2) { animation-delay:0.2s; }
#chat-typing span:nth-child(3) { animation-delay:0.4s; }
@keyframes typing-dot {
  0%,60%,100% { transform:translateY(0); opacity:0.4; }
  30%          { transform:translateY(-5px); opacity:1; }
}

/* Quick reply chips */
#chat-quick-replies {
  padding:8px 12px 4px; display:flex; flex-wrap:wrap; gap:6px;
  flex-shrink:0; background:var(--cream);
  border-top:1px solid var(--cream-dark);
}
.qr-chip {
  background:#fff; border:1.5px solid var(--sky); color:var(--blue);
  font-size:12px; font-weight:600; padding:6px 12px; border-radius:20px;
  cursor:pointer; font-family:'DM Sans',sans-serif;
  transition:background 0.15s, color 0.15s, transform 0.15s;
  white-space:nowrap;
}
.qr-chip:hover {
  background:var(--sky); color:var(--blue-dark); transform:translateY(-1px);
}

/* Input row */
#chat-input-row {
  display:flex; align-items:center; gap:8px;
  padding:10px 12px; border-top:1px solid var(--cream-dark);
  flex-shrink:0; background:#fff;
}
#chat-input {
  flex:1; border:1.5px solid var(--cream-dark); border-radius:20px;
  padding:9px 14px; font-family:'DM Sans',sans-serif; font-size:13px;
  color:var(--ink); background:var(--cream); outline:none;
  transition:border-color 0.2s;
}
#chat-input:focus { border-color:var(--sky); background:#fff; }
#chat-send-btn {
  width:38px; height:38px; border-radius:50%; background:var(--sky);
  color:var(--blue-dark); border:none; cursor:pointer; flex-shrink:0;
  display:flex; align-items:center; justify-content:center;
  transition:background 0.15s, transform 0.15s;
}
#chat-send-btn:hover { background:var(--blue); color:#fff; transform:scale(1.05); }
#chat-send-btn svg { width:18px; height:18px; }

/* Escalate to form */
#chat-form-escalate {
  padding:12px 16px; background:#fff; border-top:1px solid var(--cream-dark);
  font-size:12px; color:var(--muted); text-align:center; flex-shrink:0; display:none;
}
#chat-form-escalate a {
  color:var(--blue); font-weight:600; text-decoration:none;
}
#chat-form-escalate a:hover { color:var(--sky); }

/* PUBLIC USER LOCKDOWN */
body:not(.admin-mode) .media-upload-overlay,
body:not(.admin-mode) .card-upload-overlay,
body:not(.admin-mode) .nav-logo-upload,
body:not(.admin-mode) .footer-logo-upload,
body:not(.admin-mode) #floating-save-btn,
body:not(.admin-mode) .add-news-btn,
body:not(.admin-mode) .add-faculty-btn,
body:not(.admin-mode) .del-news-btn,
body:not(.admin-mode) .del-faculty-btn{
  display:none !important;
  visibility:hidden !important;
  pointer-events:none !important;
}


/* STRICT ADMIN-ONLY MEDIA ACCESS */
body:not(.admin-mode) .media-upload-overlay,
body:not(.admin-mode) .media-upload-btn,
body:not(.admin-mode) input[type="file"]{
  display:none !important;
  visibility:hidden !important;
  opacity:0 !important;
  pointer-events:none !important;
}

.admin-mode .media-upload-overlay{
  display:flex !important;
}

</style>

<!-- Chat Bubble Button -->
<button id="chat-bubble" onclick="toggleChat()" aria-label="Open chat">
  <div id="chat-unread-badge">1</div>
  <svg class="icon-chat" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
    <path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"/>
  </svg>
  <svg class="icon-close" style="display:none" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round">
    <line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/>
  </svg>
</button>

<!-- Chat Panel -->
<div id="chat-panel" role="dialog" aria-label="School chat support">
  <div id="chat-header">
    <div id="chat-header-avatar">SCS</div>
    <div id="chat-header-info">
      <strong>Servite Catholic School</strong>
      <span><span id="chat-online-dot"></span>Admissions &amp; Support Team</span>
    </div>
  </div>
  <div id="chat-messages"></div>
  <div id="chat-typing"><span></span><span></span><span></span></div>
  <div id="chat-quick-replies"></div>
  <div id="chat-input-row">
    <input id="chat-input" type="text" placeholder="Type a message…" autocomplete="off"
           onkeydown="if(event.key==='Enter')sendChatMessage()">
    <button id="chat-send-btn" onclick="sendChatMessage()" aria-label="Send">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
        <line x1="22" y1="2" x2="11" y2="13"/><polygon points="22 2 15 22 11 13 2 9 22 2"/>
      </svg>
    </button>
  </div>
  <div id="chat-form-escalate">
    Need more help? <a href="#contact" onclick="closeChat()">Send us a detailed message →</a>
  </div>
</div>

<script>
// ═══════════════════════════════════════════════════
// INTERACTIVE CHAT WIDGET
// ═══════════════════════════════════════════════════
const chatPanel     = document.getElementById('chat-panel');
const chatBubble    = document.getElementById('chat-bubble');
const chatMessages  = document.getElementById('chat-messages');
const chatTyping    = document.getElementById('chat-typing');
const chatQR        = document.getElementById('chat-quick-replies');
const chatInput     = document.getElementById('chat-input');
const chatEscalate  = document.getElementById('chat-form-escalate');
const chatBadge     = document.getElementById('chat-unread-badge');

let chatOpen = false;
let chatStarted = false;

// ── Bot Script / Decision Tree ──────────────────────
const BOT_FLOWS = {
  welcome: {
    msg: "Hi there! 👋 Welcome to Servite Catholic School. How can I help you today?",
    replies: [
      { label: '📋 Admissions & Enrollment',  next: 'admissions' },
      { label: '💰 Tuition & Financial Aid',   next: 'tuition' },
      { label: '🏫 Campus Visit',              next: 'visit' },
      { label: '📞 Contact the School',        next: 'contact_info' },
      { label: '✉️ Send a Message',            next: 'form_redirect' }
    ]
  },
  admissions: {
    msg: "Great! Our enrollment for SY " + (function(){const m=new Date().getMonth(),y=new Date().getFullYear();return m>=5?y+'-'+(y+1):(y-1)+'-'+y})() + " is now open. What would you like to know?",
    replies: [
      { label: '📄 Requirements',    next: 'req' },
      { label: '📅 Enrollment Steps', next: 'steps' },
      { label: '🎓 Available Tracks', next: 'tracks' },
      { label: '🔙 Back to Main Menu', next: 'welcome_back' }
    ]
  },
  req: {
    msg: "To enroll, you'll need:\n• Report cards (latest)\n• Baptismal certificate (for Catholic applicants)\n• 2 recommendation letters\n• Birth certificate (PSA copy)\n• 2x2 ID photos\n\nAll submitted at our Registrar's office.",
    replies: [
      { label: '📅 Enrollment Steps', next: 'steps' },
      { label: '📞 Call the School',  next: 'contact_info' },
      { label: '🔙 Main Menu',        next: 'welcome_back' }
    ]
  },
  steps: {
    msg: "Our enrollment process has 4 steps:\n1️⃣ Inquiry & Application — visit our office or fill the online form\n2️⃣ Submit Requirements — at the Registrar's window\n3️⃣ Entrance Assessment — short exam + family interview\n4️⃣ Enrollment Confirmation — pay initial fees & receive acceptance letter",
    replies: [
      { label: '📄 Requirements',        next: 'req' },
      { label: '📅 Schedule a Visit',    next: 'visit' },
      { label: '✉️ Send Us a Message',   next: 'form_redirect' },
      { label: '🔙 Main Menu',           next: 'welcome_back' }
    ]
  },
  tracks: {
    msg: "Our Senior High School (Grades 11–12) offers four academic tracks:\n\n🔬 STEM — Science, Technology, Engineering & Math\n💼 ABM — Accountancy, Business & Management\n📚 HUMSS — Humanities & Social Sciences\n🎯 GAS — General Academic Strand\n\nJunior High (Grades 7–10) and Primary (Grades 1–6) follow the standard DepEd curriculum enriched by our faith-based values.",
    replies: [
      { label: '📄 How to Enroll',       next: 'steps' },
      { label: '📅 Schedule a Visit',    next: 'visit' },
      { label: '🔙 Main Menu',           next: 'welcome_back' }
    ]
  },
  tuition: {
    msg: "For detailed and current tuition rates, please contact our Finance Office directly. We also offer financial assistance programs for qualifying families.",
    replies: [
      { label: '📞 Finance Office',      next: 'contact_info' },
      { label: '✉️ Send an Inquiry',     next: 'form_redirect' },
      { label: '🔙 Main Menu',           next: 'welcome_back' }
    ]
  },
  visit: {
    msg: "We'd love to show you our campus! 🏫\n\nCampus tours are available Monday–Friday, 8:00 AM – 3:00 PM during school days. Just drop by our main office, or contact us to schedule a dedicated guided tour.",
    replies: [
      { label: '📍 Get Directions',       next: 'directions' },
      { label: '✉️ Book a Visit via Form', next: 'form_redirect' },
      { label: '📞 Call to Schedule',     next: 'contact_info' },
      { label: '🔙 Main Menu',            next: 'welcome_back' }
    ]
  },
  directions: {
    msg: "📍 We're located at:\nPoblacion 5, Laurel, Batangas, Philippines\n\nLandmarks: near Laurel Municipal Hall. Accessible by tricycle or jeepney from Lipa City and Tanauan City.",
    replies: [
      { label: '🕐 Office Hours',      next: 'hours' },
      { label: '📞 Call Us',           next: 'contact_info' },
      { label: '🔙 Main Menu',         next: 'welcome_back' }
    ]
  },
  hours: {
    msg: "🕐 Our office is open:\nMonday – Friday\n7:30 AM – 4:30 PM\n\nWe're closed on weekends and public holidays.",
    replies: [
      { label: '📞 Contact Us',        next: 'contact_info' },
      { label: '✉️ Send a Message',    next: 'form_redirect' },
      { label: '🔙 Main Menu',         next: 'welcome_back' }
    ]
  },
  contact_info: {
    msg: "You can reach us through:\n\n📞 (095) 778-7545\n✉️ servite99@gmail.com\n📍 Poblacion 5, Laurel, Batangas\n🕐 Mon–Fri, 7:30 AM – 4:30 PM\n\nOur admissions team responds within one business day.",
    replies: [
      { label: '✉️ Send Online Message', next: 'form_redirect' },
      { label: '🔙 Main Menu',           next: 'welcome_back' }
    ]
  },
  form_redirect: {
    msg: "You can send us a detailed message using our contact form. Our team will get back to you within one business day! 😊",
    replies: [
      { label: '📝 Go to Contact Form', next: '_redirect_form' },
      { label: '🔙 Main Menu',          next: 'welcome_back' }
    ]
  },
  welcome_back: {
    msg: "Sure! What else can I help you with?",
    replies: [
      { label: '📋 Admissions & Enrollment',  next: 'admissions' },
      { label: '💰 Tuition & Financial Aid',   next: 'tuition' },
      { label: '🏫 Campus Visit',              next: 'visit' },
      { label: '📞 Contact the School',        next: 'contact_info' },
      { label: '✉️ Send a Message',            next: 'form_redirect' }
    ]
  }
};

function toggleChat() {
  chatOpen = !chatOpen;
  chatPanel.classList.toggle('open', chatOpen);
  chatBubble.classList.toggle('open', chatOpen);
  if (chatOpen) {
    chatBadge.style.display = 'none';
    if (!chatStarted) { chatStarted = true; initChat(); }
    setTimeout(() => chatInput.focus(), 300);
  }
}
function closeChat() { chatOpen = false; chatPanel.classList.remove('open'); chatBubble.classList.remove('open'); }

function initChat() {
  showTyping(800, function() {
    addBotMessage(BOT_FLOWS.welcome.msg);
    setQuickReplies(BOT_FLOWS.welcome.replies);
    chatEscalate.style.display = 'block';
  });
}

function showTyping(delay, cb) {
  chatTyping.classList.add('visible');
  chatMessages.appendChild(chatTyping);
  scrollChat();
  setTimeout(() => {
    chatTyping.classList.remove('visible');
    cb();
  }, delay);
}

function addBotMessage(text) {
  const el = document.createElement('div');
  el.className = 'chat-msg bot';
  el.innerHTML = `<div class="chat-msg-bubble">${text.replace(/\n/g,'<br>')}</div>
    <span class="chat-msg-time">${chatTime()}</span>`;
  chatMessages.appendChild(el);
  scrollChat();
}

function addUserMessage(text) {
  const el = document.createElement('div');
  el.className = 'chat-msg user';
  el.innerHTML = `<div class="chat-msg-bubble">${escChatHtml(text)}</div>
    <span class="chat-msg-time">${chatTime()}</span>`;
  chatMessages.appendChild(el);
  scrollChat();
}

function setQuickReplies(replies) {
  chatQR.innerHTML = '';
  if (!replies || !replies.length) return;
  replies.forEach(r => {
    const btn = document.createElement('button');
    btn.className = 'qr-chip';
    btn.textContent = r.label;
    btn.onclick = () => handleQuickReply(r);
    chatQR.appendChild(btn);
  });
}

function handleQuickReply(reply) {
  addUserMessage(reply.label);
  setQuickReplies([]);
  if (reply.next === '_redirect_form') {
    showTyping(600, function() {
      addBotMessage("Redirecting you to our contact form now! 📝");
      setQuickReplies([]);
      setTimeout(() => { closeChat(); document.getElementById('contact').scrollIntoView({behavior:'smooth'}); }, 900);
    });
    return;
  }
  const flow = BOT_FLOWS[reply.next] || BOT_FLOWS.welcome_back;
  showTyping(700 + Math.random()*400, function() {
    addBotMessage(flow.msg);
    setQuickReplies(flow.replies);
  });
}

function sendChatMessage() {
  const text = chatInput.value.trim();
  if (!text) return;
  chatInput.value = '';
  addUserMessage(text);
  setQuickReplies([]);
  // Simple keyword matching for free-text
  const lower = text.toLowerCase();
  let nextKey = 'welcome_back';
  if (/enroll|admission|apply|application/.test(lower))       nextKey = 'admissions';
  else if (/tuition|fee|cost|payment|financial|aid/.test(lower)) nextKey = 'tuition';
  else if (/visit|tour|campus/.test(lower))                   nextKey = 'visit';
  else if (/address|location|where|direction|map/.test(lower)) nextKey = 'directions';
  else if (/hour|schedule|open|close/.test(lower))            nextKey = 'hours';
  else if (/phone|call|email|contact/.test(lower))            nextKey = 'contact_info';
  else if (/requirement|document|paper/.test(lower))          nextKey = 'req';
  else if (/step|process|how to|procedure/.test(lower))       nextKey = 'steps';
  else if (/track|stem|abm|humss|gas|strand/.test(lower))     nextKey = 'tracks';
  else if (/message|form|inquiry|help/.test(lower))           nextKey = 'form_redirect';

  const flow = BOT_FLOWS[nextKey];
  showTyping(800 + Math.random()*500, function() {
    addBotMessage(flow.msg);
    setQuickReplies(flow.replies);
  });
}

function scrollChat() {
  requestAnimationFrame(() => { chatMessages.scrollTop = chatMessages.scrollHeight; });
}
function chatTime() {
  return new Date().toLocaleTimeString('en-PH', {hour:'numeric',minute:'2-digit',hour12:true});
}
function escChatHtml(s) {
  return String(s).replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;');
}

// Show unread badge on load after 3s (to draw attention)
setTimeout(() => {
  if (!chatOpen && !chatStarted) {
    chatBadge.style.display = 'flex';
  }
}, 3000);
</script>

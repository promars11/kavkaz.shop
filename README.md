[index (3).html](https://github.com/user-attachments/files/35666306/index.3.html)
<!doctype html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<style>:root{padding:env(safe-area-inset-top,0) 0 env(safe-area-inset-bottom,0)}body{margin:0}img{max-width:100%}[hidden]{display:none!important}</style>
<title>Kavkaz shop</title>
<meta name="claude:viewport-fit-sides" content="cover">
<link id="fonts" rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Unbounded:wght@400;600;700&family=Manrope:wght@400;500;700&family=Pacifico&family=Playfair+Display:wght@600;700&display=swap">
<style id="css">
/* Цвета, шрифты и скругления меняются кнопкой «Тема». Макет: 3D-банка на весь экран, текст чередуется слева и справа, ниже каталог. */
:root,body{
  color-scheme:dark;
  --bg:#0c0805; --surface:#17100a; --text:#f9f0e1; --gold:#f5ae24; --ink:#201303;
  --muted:color-mix(in srgb,var(--text) 70%,var(--bg)); --line:color-mix(in srgb,var(--gold) 20%,transparent);
  --gold-2:color-mix(in srgb,var(--gold) 65%,var(--text)); --r-card:28px; --r-btn:100px;
  --display:"Unbounded","Trebuchet MS",sans-serif; --body:"Manrope",system-ui,sans-serif;
}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{background:var(--bg);color:var(--text);font:500 16px/1.65 var(--body);overflow-x:hidden}
a{color:inherit;text-decoration:none}
h1,h2,h3{font-family:var(--display);line-height:1.12;margin:0;text-wrap:balance;letter-spacing:-.02em}
h1{font-size:clamp(2.1rem,5.6vw,4.9rem);font-weight:700}
h2{font-size:clamp(1.6rem,3.4vw,2.8rem);font-weight:600}
h3{font-size:1.05rem;font-weight:600}
p{margin:0}
button,input{font:inherit;color:inherit}
:focus-visible{outline:2px solid var(--gold-2);outline-offset:3px}
.wrap{max-width:1240px;margin:0 auto;padding-left:max(20px,env(safe-area-inset-left,0px));padding-right:max(20px,env(safe-area-inset-right,0px))}

#glow{position:fixed;inset:0;pointer-events:none;z-index:0;
  background:radial-gradient(46vmax 46vmax at var(--gx,72%) 48%,color-mix(in srgb,var(--gold) 22%,transparent),transparent 70%),
             radial-gradient(60vmax 30vmax at 50% 112%,color-mix(in srgb,var(--gold) 18%,transparent),transparent 70%)}
#gl{position:fixed;inset:0;width:100%;height:100%;pointer-events:none;z-index:1}

#intro{position:fixed;inset:0;z-index:100;background:var(--bg);display:flex;align-items:center;justify-content:center;flex-direction:column;gap:16px;cursor:pointer;transition:opacity .5s ease}
#intro.hide{opacity:0;pointer-events:none}
.intro-drop-wrap{position:relative;width:60px;height:84px}
.intro-drop{position:absolute;top:0;left:50%;width:15px;height:19px;border-radius:70% 70% 70% 0;background:linear-gradient(160deg,var(--gold-2),var(--gold));
  opacity:0;transform:translateX(-50%) rotate(45deg) translateY(-12px) scale(.5);animation:intro-drop .85s cubic-bezier(.6,0,1,.4) .2s forwards}
.intro-ripple{position:absolute;left:50%;top:62px;width:8px;height:8px;border-radius:50%;border:2px solid var(--gold);
  opacity:0;transform:translate(-50%,-50%);animation:intro-ripple .7s ease-out .9s forwards}
.intro-mark{display:flex;align-items:center;gap:10px;opacity:0;transform:translateY(8px);animation:intro-mark .6s ease .95s forwards}
.intro-mark i{width:26px;height:30px;background:linear-gradient(160deg,var(--gold-2),var(--gold));clip-path:polygon(50% 0,100% 25%,100% 75%,50% 100%,0 75%,0 25%)}
.intro-mark span{font:600 1.25rem var(--display);color:var(--text)}
@keyframes intro-drop{0%{opacity:0;transform:translateX(-50%) rotate(45deg) translateY(-12px) scale(.5)}15%{opacity:1}
  80%{opacity:1;transform:translateX(-50%) rotate(45deg) translateY(60px) scale(1)}100%{opacity:0;transform:translateX(-50%) rotate(45deg) translateY(64px) scale(.3)}}
@keyframes intro-ripple{0%{opacity:.9;width:8px;height:8px}100%{opacity:0;width:110px;height:110px}}
@keyframes intro-mark{to{opacity:1;transform:none}}
@media (prefers-reduced-motion:reduce){#intro{display:none}}
main,footer{position:relative;z-index:2}

header{position:fixed;left:0;right:0;top:env(safe-area-inset-top,0px);z-index:20;padding-top:14px}
.bar{display:flex;align-items:center;justify-content:space-between;gap:12px;background:color-mix(in srgb,var(--surface) 68%,transparent);
  border:1px solid var(--line);border-radius:var(--r-btn);padding:8px 8px 8px 18px;backdrop-filter:blur(16px);-webkit-backdrop-filter:blur(16px)}
.logo{display:flex;align-items:center;gap:10px;font:600 .95rem var(--display);white-space:nowrap}
.logo small{display:block;font:500 .7rem var(--body);color:var(--gold-2);line-height:1.2}
.logo i{width:24px;height:27px;background:linear-gradient(160deg,var(--gold-2),var(--gold));clip-path:polygon(50% 0,100% 25%,100% 75%,50% 100%,0 75%,0 25%)}
nav{display:flex;gap:28px;font-size:.92rem;color:var(--muted)}
nav a:hover{color:var(--text)}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;border:1px solid transparent;border-radius:var(--r-btn);padding:12px 24px;font-weight:700;cursor:pointer;
  background:linear-gradient(180deg,color-mix(in srgb,var(--gold) 70%,#fff),var(--gold));color:var(--ink);transition:transform .2s,box-shadow .2s}
.btn:hover{transform:translateY(-2px);box-shadow:0 10px 30px -8px color-mix(in srgb,var(--gold) 60%,transparent)}
.btn.ghost{background:color-mix(in srgb,var(--gold) 7%,transparent);color:var(--text);border-color:var(--line)}
.btn.small{padding:9px 18px;font-size:.9rem}
.count{background:var(--ink);color:var(--gold-2);border-radius:100px;min-width:22px;padding:0 6px;font-size:.78rem;line-height:22px;text-align:center}

.scene{min-height:100vh;min-height:100svh;display:flex;align-items:center;padding-block:100px 40px}
.scene>.wrap{width:100%;display:flex}
.scene.right>.wrap{justify-content:flex-end}
.copy{max-width:520px;display:grid;gap:22px;justify-items:start;min-width:0}
.copy p{color:var(--muted);font-size:1.08rem;max-width:44ch}
.actions{display:flex;flex-wrap:wrap;gap:12px}
h1 em{font-style:normal;background:linear-gradient(100deg,var(--gold-2),var(--gold) 55%,color-mix(in srgb,var(--gold) 80%,#000));-webkit-background-clip:text;background-clip:text;color:transparent}
.facts{display:flex;flex-wrap:wrap;gap:12px;margin:8px 0 0;padding:0;list-style:none}
.facts li{border:1px solid var(--line);border-radius:calc(var(--r-card)*.65);padding:12px 18px;background:color-mix(in srgb,var(--surface) 60%,transparent);backdrop-filter:blur(10px);-webkit-backdrop-filter:blur(10px);font-size:.84rem;color:var(--muted)}
.facts b{display:block;font:600 1.15rem var(--display);color:var(--text)}

.scene:first-of-type{min-height:88vh;min-height:88svh}
#catalog{padding-top:44px;scroll-margin-top:50px}
.shelf{color:var(--muted);margin:-8px 0 18px;font-size:.93rem}
.block{background:linear-gradient(180deg,transparent,var(--bg) 90px);padding-block:90px 60px;scroll-margin-top:30px}
.head{display:flex;flex-wrap:wrap;justify-content:space-between;align-items:end;gap:16px;margin-bottom:36px}
.head p{color:var(--muted);max-width:44ch}
.grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:18px}
.grid.four{grid-template-columns:repeat(4,minmax(0,1fr))}
.group{margin:0 0 16px}
.grid+.group{margin-top:48px}
.btn.wa{background:#25d366;color:#05240f}
.card{--tone:#f5ae24;position:relative;border:1px solid var(--line);border-radius:var(--r-card);padding:20px;display:flex;flex-direction:column;gap:12px;min-width:0;
  background:radial-gradient(100% 60% at 50% 18%,color-mix(in srgb,var(--tone) 26%,transparent),transparent 75%),var(--surface);
  transform:perspective(900px) rotateX(var(--rx,0deg)) rotateY(var(--ry,0deg));transition:transform .25s ease-out,border-color .25s}
.card:hover{border-color:color-mix(in srgb,var(--gold) 50%,transparent)}
.jar{height:250px;display:grid;place-items:center}
.jar img{height:250px;width:auto;object-fit:contain;filter:drop-shadow(0 20px 22px rgba(0,0,0,.55));transition:transform .35s}
.card:hover .jar img{transform:translateY(-8px) scale(1.04)}
.jar span{width:120px;height:138px;background:var(--tone);clip-path:polygon(50% 0,100% 25%,100% 75%,50% 100%,0 75%,0 25%)}
.card p{color:var(--muted);font-size:.93rem;flex:1}
.sizes{display:flex;gap:6px}
.sizes button{background:none;border:1px solid var(--line);border-radius:var(--r-btn);padding:5px 14px;font-size:.85rem;cursor:pointer;color:var(--muted)}
.sizes button[aria-pressed="true"]{border-color:var(--gold);color:var(--text);background:color-mix(in srgb,var(--gold) 16%,transparent)}
.buy{display:flex;align-items:center;justify-content:space-between;gap:10px;flex-wrap:wrap;border-top:1px solid var(--line);padding-top:14px}
.price{font:600 1.1rem var(--display);font-variant-numeric:tabular-nums}

.link,footer a{color:var(--gold-2);text-decoration:underline;text-underline-offset:3px}
.adminlink{background:none;border:0;padding:0;color:var(--gold-2);text-decoration:underline;cursor:pointer}
.pr{display:grid;gap:8px;border-bottom:1px solid var(--line);padding-bottom:14px}
.pr>div{display:flex;gap:10px}.pr label{flex:1;min-width:0}
.badge{align-self:flex-start;border-radius:var(--r-btn);padding:2px 12px;font-size:.78rem;font-weight:700;border:1px solid var(--line);color:var(--muted)}
.badge.yes{background:#1f8f4e;border-color:#1f8f4e;color:#fff}
.opt{display:grid;grid-template-columns:minmax(0,3fr) minmax(0,2fr);gap:28px;align-items:start}
.optrow{display:grid;grid-template-columns:minmax(0,1fr) auto minmax(90px,auto);gap:10px 18px;align-items:center;border-top:1px solid var(--line);padding-block:16px}
.optrow small{display:block;color:var(--muted)}
.optrow input{width:72px;text-align:center;padding:7px}
.optrow output{text-align:right;font-variant-numeric:tabular-nums;font-weight:700}
.panel{border:1px solid var(--line);border-radius:var(--r-card);background:var(--surface);padding:22px;display:grid;gap:14px;min-width:0}
.meter{height:10px;border-radius:10px;background:var(--line);overflow:hidden}
.meter i{display:block;height:100%;width:0;background:var(--gold);transition:width .3s}
.btn[aria-disabled="true"],.btn:disabled{opacity:.45;cursor:not-allowed;transform:none;box-shadow:none}
.tools{display:flex;gap:8px}
.swatch{width:16px;height:16px;border-radius:50%;background:conic-gradient(#f5ae24,#e5546c,#6ea8ff,#35c77f,#f5ae24)}
.presets{display:flex;flex-wrap:wrap;gap:8px}
.colors{display:grid;grid-template-columns:1fr 1fr;gap:12px}
input[type=color]{height:44px;padding:4px;cursor:pointer}
input[type=checkbox]{width:18px;height:18px;accent-color:var(--gold);padding:0}
label.check{display:flex;align-items:center;gap:10px;color:var(--text)}
select{width:100%;font:inherit;color:var(--text);background:var(--bg);border:1px solid var(--line);border-radius:calc(var(--r-card)*.5);padding:11px 14px}
.lead{color:var(--muted);max-width:68ch;margin-bottom:28px}
.slogan{color:var(--gold-2)}
.benefits{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:0 40px;margin-bottom:44px}
.benefits>div{border-top:1px solid var(--line);padding-block:20px;display:grid;gap:6px;align-content:start}
.benefits p{color:var(--muted)}
.tip{border:1px solid var(--line);border-radius:var(--r-card);padding:22px 24px;background:var(--surface);display:grid;gap:6px;margin-bottom:20px}
.steps{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:18px;counter-reset:s;list-style:none;margin:0;padding:0}
.steps li{counter-increment:s;border-top:1px solid var(--line);padding-top:22px;display:grid;gap:8px;align-content:start}
.steps li::before{content:counter(s);width:40px;height:46px;display:grid;place-items:center;background:var(--gold);color:var(--ink);font:700 1rem var(--display);clip-path:polygon(50% 0,100% 25%,100% 75%,50% 100%,0 75%,0 25%)}
.steps p{color:var(--muted)}
footer{background:var(--bg);border-top:1px solid var(--line);padding-block:34px 44px;color:var(--muted);font-size:.9rem}
footer .wrap{display:flex;flex-wrap:wrap;gap:16px;justify-content:space-between}

.shade{position:fixed;inset:0;background:rgba(5,3,1,.65);z-index:30}
.drawer{position:fixed;top:0;bottom:0;right:0;width:min(440px,100%);z-index:31;background:var(--surface);border-left:1px solid var(--line);overflow-y:auto;
  padding:calc(22px + env(safe-area-inset-top,0px)) max(22px,env(safe-area-inset-right,0px)) calc(28px + env(safe-area-inset-bottom,0px)) max(22px,env(safe-area-inset-left,0px));display:flex;flex-direction:column;gap:18px;animation:in .35s ease}
@keyframes in{from{transform:translateX(40px);opacity:0}}
.drawer header{position:static;display:flex;justify-content:space-between;align-items:center;padding:0}
.row{display:grid;grid-template-columns:minmax(0,1fr) auto;gap:6px 12px;border-bottom:1px solid var(--line);padding-bottom:14px}
.qty{display:flex;align-items:center;gap:10px}
.qty button{width:30px;height:30px;border-radius:50%;border:1px solid var(--line);background:none;cursor:pointer}
.total{display:flex;justify-content:space-between;font:600 1.15rem var(--display)}
form{display:grid;gap:12px}
label{display:grid;gap:5px;font-size:.85rem;color:var(--muted)}
input,textarea{width:100%;background:var(--bg);border:1px solid var(--line);border-radius:calc(var(--r-card)*.5);padding:11px 14px;color:var(--text)}
textarea{font:500 .88rem/1.5 var(--body);min-height:210px;resize:vertical}
.note{font-size:.85rem;color:var(--muted)}

@media (max-width:900px){
  .grid.four{grid-template-columns:repeat(2,minmax(0,1fr))}
  .steps,.benefits,.opt{grid-template-columns:1fr}
}
@media (max-width:760px){
  nav{display:none}
  .scene{align-items:flex-end;padding-block:80px 28px;position:relative}
  .scene::before{content:"";position:absolute;inset:38% 0 0;background:linear-gradient(180deg,transparent,color-mix(in srgb,var(--bg) 88%,transparent) 32%,color-mix(in srgb,var(--bg) 72%,transparent) 85%,transparent)}
  .scene>.wrap{position:relative}
  .copy{gap:14px}.copy p{font-size:.98rem}
  .facts li{padding:8px 14px}
  #glow{--gx:50%!important}
}
@media (max-width:760px){.scene:first-of-type{min-height:100vh;min-height:100svh}.facts{display:none}}
@media (max-width:560px){.tools .word{display:none}.optrow{grid-template-columns:minmax(0,1fr) auto}.optrow output{grid-column:1/-1}.grid,.grid.four{grid-template-columns:1fr}.logo{font-size:.8rem}}
@media (prefers-reduced-motion:reduce){html{scroll-behavior:auto}*{transition:none!important;animation:none!important}}
</style>
</head>
<body>

<script type="application/json" id="settings">{"prices":{"mix":{"05":2500,"1":4000},"buck":{"05":2500,"1":4000},"almond":{"250":3750,"500":7500},"peanut":{"250":2000,"500":4000},"hazel":{"250":3500,"500":7500},"cashew":{"250":3750,"500":7500}},"stock":{"mix":false,"buck":false,"almond":true,"peanut":false,"hazel":false,"cashew":false},"opt":{"almond":9000,"hazel":9000,"cashew":9000},"optMin":25000,"theme":{"bg":"#0c0805","surface":"#17100a","text":"#f9f0e1","accent":"#f5ae24","label":"#1b1108","font":"modern","shape":"round","decor":true}}</script>
<template id="app"><div id="intro" aria-hidden="true">
  <div class="intro-drop-wrap"><span class="intro-drop"></span><span class="intro-ripple"></span></div>
  <div class="intro-mark"><i></i><span>Kavkaz shop</span></div>
</div>
<div id="glow"></div>
<canvas id="gl" aria-hidden="true"></canvas>

<header><div class="wrap"><div class="bar">
  <a class="logo" href="#top"><i></i><span>Kavkaz shop<small>By Mansur</small></span></a>
  <nav><a href="#catalog">Каталог</a><a href="#wholesale">Оптом</a><a href="#benefits">Польза</a><a href="#order">Как заказать</a></nav>
  <div class="tools"><button class="btn ghost small" type="button" id="openTheme" aria-label="Тема сайта"><span class="swatch"></span><span class="word">Тема</span></button><button class="btn small" id="openCart">Корзина <span class="count" id="count">0</span></button></div>
</div></div></header>

<main id="top">
  <section class="scene"><div class="wrap"><div class="copy">
    <h1>Урбеч &amp; <em>Мёд</em></h1>
    <p>Мёд разнотравье и гречишный, ореховый урбеч. Заказ и предзаказ в WhatsApp, оптовые покупки. Доставляем по всему Казахстану.</p>
    <div class="actions"><a class="btn" href="#catalog">Открыть каталог</a><a class="btn ghost" href="#about">Узнать больше</a></div>
    <ul class="facts"><li><b>2</b>вида мёда</li><li><b>4</b>вкуса урбеча</li><li><b>Доставка</b>по всему Казахстану</li></ul>
  </div></div></section>

  <section class="block" id="catalog"><div class="wrap">
    <div class="head"><div><h2>Каталог</h2><p>Нет в наличии? Сделайте предзаказ.</p></div><a class="btn ghost" href="#wholesale">Купить оптом</a></div>
    <h3 class="group">Мёд</h3><div class="grid" id="grid-honey"></div>
    <h3 class="group">Урбеч — паста из орехов</h3><p class="shelf">Срок годности: от 9 до 12 месяцев.</p><div class="grid four" id="grid-urbech"></div>
  </div></section>

  <section class="block" id="wholesale"><div class="wrap">
    <div class="head"><div><h2>Оптом</h2><p>Урбеч по 1 кг. Оптовый заказ от <b id="optMinText"></b>.</p></div></div>
    <div class="opt">
      <div id="optRows"></div>
      <form class="panel" id="optForm">
        <div class="total"><span>Итого</span><span id="optTotal"></span></div>
        <div class="meter"><i id="optBar"></i></div>
        <p class="note" id="optStatus" role="status"></p>
        <label>Имя (необязательно)<input id="oName" autocomplete="name"></label>
        <label>Город и адрес (необязательно)<input id="oAddr" autocomplete="street-address"></label>
        <a class="btn wa" id="optWa" target="_blank" rel="noopener">Заказать оптом в WhatsApp</a>
        <button class="btn ghost" type="button" id="optCopy">Скопировать текст</button>
        <label id="optTextBox" hidden>Текст заказа<textarea id="optText" readonly></textarea></label>
      </form>
    </div>
  </div></section>

  <section class="scene right" id="about"><div class="wrap"><div class="copy">
    <h2>Вкус зависит от того, что цветёт</h2>
    <p>Разнотравье и гречишный мёд отличаются цветом, ароматом и вкусом. Всё зависит от того, что цвело рядом с ульем.</p>
  </div></div></section>

  <section class="scene"><div class="wrap"><div class="copy">
    <h2>Загустел? Так и должно быть</h2>
    <p>Натуральный мёд со временем кристаллизуется. Чтобы он снова стал жидким, прогрейте банку на водяной бане не выше 40 °C.</p>
  </div></div></section>

  <section class="scene right"><div class="wrap"><div class="copy">
    <h2>От улья до вашего стола</h2>
    <p>Храните банку закрытой, в сухом месте без прямого солнца. Берите мёд сухой ложкой, и вкус сохранится надолго.</p>
    <a class="btn" href="#catalog">Перейти в каталог</a>
  </div></div></section>

  <section class="block" id="benefits"><div class="wrap">
    <div class="head"><h2>Урбеч — <span class="slogan">Сытно, Вкусно, Сладко</span></h2></div>
    <p class="lead">Урбеч — традиционная дагестанская паста из перемолотых орехов или семян. В нашем урбече орехи и 10% сахара. Орехи дают растительный белок, полезные жиры и клетчатку, поэтому урбеч хорошо насыщает. Его мажут на хлеб, добавляют в кашу и едят с мёдом. Срок годности урбеча — от 9 до 12 месяцев.</p>
    <div class="benefits">
      <div><h3>Миндальный урбеч</h3><p>Источник витамина E, магния и клетчатки. У него мягкий ореховый вкус.</p></div>
      <div><h3>Арахисовый урбеч</h3><p>Богат растительным белком и содержит витамин B3 (ниацин). Хорошо насыщает.</p></div>
      <div><h3>Урбеч из фундука</h3><p>Содержит витамин E, марганец и мононенасыщенные жиры. Вкус яркий, подходит к десертам.</p></div>
      <div><h3>Урбеч из кешью</h3><p>Источник меди, магния и цинка. Нежный, сливочный и чуть сладковатый.</p></div>
      <div><h3>Мёд разнотравье</h3><p>Быстро даёт энергию. Тёплый напиток с мёдом помогает смягчить кашель и раздражённое горло.</p></div>
      <div><h3>Гречишный мёд</h3><p>Тёмный, с терпким вкусом. Даёт быструю энергию, а антиоксидантов в тёмных сортах обычно больше, чем в светлых.</p></div>
    </div>
    <div class="tip"><h3>Урбеч с мёдом</h3><p class="note">Смешайте 2 части урбеча и 1 часть мёда. Получится сладкая паста к завтраку: орехи дают сытость, мёд добавляет сладость и энергию.</p></div>
    <p class="note">И урбеч, и мёд калорийны, поэтому достаточно 1–2 ложек в день. Не подходят людям с аллергией на эти продукты. Мёд нельзя детям младше года. Это продукты питания, а не лекарство.</p>
  </div></section>

  <section class="block" id="order"><div class="wrap">
    <div class="head"><h2>Как заказать</h2><p>Доставка по всему Казахстану. Стоимость и срок уточняйте в WhatsApp <a class="link" href="https://wa.me/79894512902" target="_blank" rel="noopener">+7 989 451 29 02</a> или в Instagram <a class="link" href="https://www.instagram.com/urbech.time/" target="_blank" rel="noopener">Urbech.time</a>.</p></div>
    <ol class="steps">
      <li><h3>Соберите корзину</h3><p>Выберите мёд или урбеч и объём. Чего нет в наличии, добавляется как предзаказ.</p></li>
      <li><h3>Откройте WhatsApp</h3><p>Нажмите кнопку в корзине. Список товаров и сумма уже будут в сообщении.</p></li>
      <li><h3>Отправьте сообщение</h3><p>Доставку и оплату согласуете с продавцом в чате.</p></li>
    </ol>
  </div></section>
</main>

<footer><div class="wrap"><span>© 1448 г. по хиджре · Kavkaz shop · By Mansur</span><span>WhatsApp: <a href="https://wa.me/79894512902" target="_blank" rel="noopener">+7 989 451 29 02</a></span><span>Instagram: <a href="https://www.instagram.com/urbech.time/" target="_blank" rel="noopener">Urbech.time</a></span><button class="adminlink" type="button" id="openAdmin" hidden>Админка</button><span>Мёд не дают детям младше одного года. Урбеч содержит орехи (или арахис) и сахар.</span></div></footer>

<div class="shade" id="shade" hidden></div>
<aside class="drawer" id="admin" role="dialog" aria-modal="true" aria-label="Админка" hidden>
  <header><h3>Цены и наличие</h3><button class="btn ghost small" type="button" id="closeAdmin">Закрыть</button></header>
  <form id="priceForm" novalidate>
    <div id="priceFields" style="display:grid;gap:14px"></div>
    <button class="btn" type="submit" id="save">Сохранить</button>
    <p class="note" id="adminNote" role="status"></p>
  </form>
</aside>
<aside class="drawer" id="themes" role="dialog" aria-modal="true" aria-label="Тема сайта" hidden>
  <header><h3>Тема сайта</h3><button class="btn ghost small" type="button" id="closeTheme">Закрыть</button></header>
  <div class="presets" id="presets"></div>
  <div class="colors">
    <label>Фон<input type="color" data-theme-key="bg"></label>
    <label>Карточки<input type="color" data-theme-key="surface"></label>
    <label>Текст<input type="color" data-theme-key="text"></label>
    <label>Кнопки и крышка<input type="color" data-theme-key="accent"></label>
    <label>Этикетка банки<input type="color" data-theme-key="label"></label>
  </div>
  <label>Шрифт<select data-theme-key="font"><option value="modern">Современный</option><option value="classic">Классический</option><option value="simple">Простой</option></select></label>
  <label>Форма кнопок и карточек<select data-theme-key="shape"><option value="round">Круглая</option><option value="soft">Мягкая</option><option value="square">Прямая</option></select></label>
  <label class="check"><input type="checkbox" data-theme-key="decor">Соты и искры вокруг банки</label>
  <button class="btn ghost" type="button" id="themeReset">Вернуть тему сайта</button>
  <button class="btn" type="button" id="themeSave" hidden>Сделать темой для всех</button>
  <p class="note" id="themeNote" role="status">Изменения видны только на этом устройстве.</p>
</aside>
<aside class="drawer" id="drawer" role="dialog" aria-modal="true" aria-label="Корзина" hidden>
  <header><h3>Ваш заказ</h3><button class="btn ghost small" id="closeCart">Закрыть</button></header>
  <div id="items" style="display:grid;gap:14px"></div>
  <div class="total" id="totalRow"><span>Итого</span><span id="total"></span></div>
  <p class="note" id="preNote" hidden>Предзаказ: продавец сообщит в чате, когда товар будет готов.</p>
  <form id="form">
    <label>Имя (необязательно)<input id="fName" autocomplete="name"></label>
    <label>Город и адрес (необязательно)<input id="fAddr" autocomplete="street-address"></label>
    <a class="btn wa" id="wa" target="_blank" rel="noopener">Заказать в WhatsApp</a>
    <p class="note">Откроется чат с готовым текстом. Нажмите в WhatsApp «Отправить».</p>
    <label>Текст заказа<textarea id="orderText" readonly></textarea></label>
    <button class="btn ghost" type="button" id="copy">Скопировать текст</button>
    <p class="note">Если WhatsApp не открылся, отправьте этот текст на +7 989 451 29 02.</p>
  </form>
</aside></template>
<script id="main">
(()=>{const t=document.getElementById('app');t.before(t.content.cloneNode(true));})();
(()=>{const el=document.getElementById('intro');if(!el)return;
  let seen=false;try{seen=sessionStorage.getItem('kavkaz-intro-seen')==='1';}catch(e){}
  if(matchMedia('(prefers-reduced-motion: reduce)').matches||seen){el.remove();return;}
  try{sessionStorage.setItem('kavkaz-intro-seen','1');}catch(e){}
  const close=()=>{el.classList.add('hide');setTimeout(()=>el.remove(),520);};
  const timer=setTimeout(close,2050);
  el.addEventListener('click',()=>{clearTimeout(timer);close();});})();
/* ===== НАСТРОЙКИ МАГАЗИНА: поменяйте на свои ===== */
const SHOP = { whatsapp: "79894512902", currency: "₸" };
// цены, наличие, опт и тема лежат в блоке <script id="settings"> и меняются через админку
const PRODUCTS = [
  {id:"mix",     type:"honey",  name:"Разнотравье", color:[.96,.58,.04], text:"Янтарный, с ароматом луговых цветов."},
  {id:"buck",    type:"honey",  name:"Гречишный",   color:[.50,.15,.015],text:"Тёмный мёд с терпким вкусом и карамельной нотой."},
  {id:"almond",  type:"urbech", name:"Миндальный",  color:[.66,.43,.23], text:"Состав: миндаль и 10% сахара."},
  {id:"peanut",  type:"urbech", name:"Арахисовый",  color:[.70,.42,.14], text:"Состав: арахис и 10% сахара."},
  {id:"hazel",   type:"urbech", name:"Из фундука",  color:[.40,.21,.09], text:"Состав: фундук и 10% сахара."},
  {id:"cashew",  type:"urbech", name:"Из кешью",    color:[.86,.68,.40], text:"Состав: кешью и 10% сахара."}
];
const SIZES = {
  honey: [{id:"05",name:"500 г"},{id:"1",name:"1 кг"}],
  urbech:[{id:"250",name:"250 г"},{id:"500",name:"500 г"}]
};

const $=id=>document.getElementById(id);
const SETTINGS=JSON.parse($('settings').textContent);

/* ===== Тема ===== */
const PRESETS={
  'Мёд':    {bg:'#0c0805',surface:'#17100a',text:'#f9f0e1',accent:'#f5ae24',label:'#1b1108'},
  'Светлая':{bg:'#fbf4e7',surface:'#ffffff',text:'#2b1b08',accent:'#d98200',label:'#fff1d2'},
  'Изумруд':{bg:'#06130e',surface:'#0d2118',text:'#eaf7ef',accent:'#35c77f',label:'#0b2a1d'},
  'Гранат': {bg:'#140609',surface:'#230c12',text:'#fbebed',accent:'#e5546c',label:'#2b0d14'},
  'Ночь':   {bg:'#070b16',surface:'#0f1629',text:'#eaf0ff',accent:'#6ea8ff',label:'#101a33'}};
const FONTS={modern:['"Unbounded","Trebuchet MS",sans-serif','"Manrope",system-ui,sans-serif'],
  classic:['"Playfair Display",Georgia,serif','"Manrope",system-ui,sans-serif'],simple:['"Manrope",system-ui,sans-serif','"Manrope",system-ui,sans-serif']};
const SHAPES={round:['28px','100px'],soft:['16px','12px'],square:['3px','3px']};
const rgb=h=>[1,3,5].map(i=>parseInt(h.slice(i,i+2),16)/255);
const light=h=>{const [r,g,b]=rgb(h);return .299*r+.587*g+.114*b>.55;};
const blend=(a,b,t)=>'#'+rgb(a).map((v,i)=>Math.round((v+(rgb(b)[i]-v)*t)*255).toString(16).padStart(2,'0')).join('');
function cleanTheme(raw){const out={};
  for(const [k,v] of Object.entries(raw||{})){
    if(['bg','surface','text','accent','label'].includes(k)&&/^#[0-9a-f]{6}$/i.test(v))out[k]=v;
    if(k==='font'&&Object.hasOwn(FONTS,v))out[k]=v;
    if(k==='shape'&&Object.hasOwn(SHAPES,v))out[k]=v;
    if(k==='decor'&&typeof v==='boolean')out[k]=v;}
  return out;}
let THEME={...SETTINGS.theme};
try{Object.assign(THEME,cleanTheme(JSON.parse(localStorage.getItem('kavkaz-theme'))));}catch(e){}
function paint(){const st=document.documentElement.style,t=THEME;
  const vars={'--bg':t.bg,'--surface':t.surface,'--text':t.text,'--gold':t.accent,'--ink':light(t.accent)?'#201303':'#ffffff',
    '--display':FONTS[t.font][0],'--body':FONTS[t.font][1],'--r-card':SHAPES[t.shape][0],'--r-btn':SHAPES[t.shape][1]};
  // переменные задаём и на body, чтобы производные цвета пересчитались
  for(const el of [document.documentElement,document.body])for(const [k,v] of Object.entries(vars))el.style.setProperty(k,v);
  st.colorScheme=light(t.bg)?'light':'dark';st.background=t.bg;}
paint();

/* ===== 3D ===== */
const Scene = (() => {
  const cv = document.getElementById('gl');
  const gl = cv.getContext('webgl',{alpha:true,antialias:true,premultipliedAlpha:true});
  if(!gl){ cv.remove(); return null; }
  const VS=`attribute vec3 p,n;attribute vec2 t;uniform mat4 M,VP;varying vec3 N,W,O;varying vec2 T;
  void main(){vec4 w=M*vec4(p,1.);W=w.xyz;O=p;N=mat3(M[0].xyz,M[1].xyz,M[2].xyz)*n;T=t;gl_Position=VP*w;}`;
  const FS=`precision highp float;varying vec3 N,W,O;varying vec2 T;uniform vec3 C,E;uniform float K,time;uniform sampler2D S;
  vec3 env(vec3 r){
    vec3 c=mix(vec3(.05,.025,.008),vec3(.36,.22,.09),smoothstep(-.7,.9,r.y));
    c+=vec3(1.5,1.2,.8)*pow(max(dot(r,normalize(vec3(-.5,.7,.6))),0.),40.);
    c+=vec3(1.3,.95,.55)*smoothstep(.13,.0,abs(r.x-.72))*smoothstep(-.6,.1,r.y);
    c+=vec3(.7,.55,.4)*smoothstep(.05,.0,abs(r.x+.82))*smoothstep(-.5,.2,r.y);
    c+=vec3(.9,.4,.05)*pow(max(-r.y,0.),3.)*.6;
    return c;}
  void main(){
    vec3 n=normalize(N),v=normalize(E-W);if(dot(n,v)<0.&&K!=2.)n=-n;
    vec3 r=reflect(-v,n),L=normalize(vec3(-.45,.75,.55));
    float d=max(dot(n,L),0.),nv=abs(dot(n,v)),s=pow(max(dot(r,L),0.),50.);
    vec3 c;float a=1.;
    if(K<.5){c=C*(env(r)*1.5+d*.55+.18)+s*vec3(1.,.85,.55)*.6;}
    else if(K<1.5){
      float sw=sin(O.y*5.+sin(O.x*4.+time*.5)*2.+time*.3)*.5+.5;
      c=C*(.42+d*.5+sw*.09);
      c+=C*vec3(1.,.85,.5)*pow(max(dot(n,normalize(vec3(.6,-.35,.7))),0.),2.)*.55;
      c*=mix(.62,1.08,smoothstep(0.,.8,nv));
      c+=env(r)*.16+s*.35;}
    else if(K<2.5){
      float f=pow(1.-nv,2.6);
      vec3 rf=env(r);
      a=clamp(.025+f*.5,0.,1.);
      c=rf*(.09+f*.85)+s*.9;
      gl_FragColor=vec4(c,a);return;}
    else if(K<3.5){
      vec4 x=texture2D(S,vec2(fract(T.x),T.y));
      c=x.rgb*(.78+d*.34)+env(r)*.09+s*.18;}
    else if(K<4.5){c=C*(1.+.4*sin(time*2.+W.x*7.));a=.7;}
    else{c=C*(.5+d*.48)*mix(.7,1.04,smoothstep(0.,.8,nv))+env(r)*.07+s*.12;}
    c=c/(1.+max(c-.8,0.)*.5);
    gl_FragColor=vec4(c*a,a);}`;
  const sh=(type,src)=>{const s=gl.createShader(type);gl.shaderSource(s,src);gl.compileShader(s);
    if(!gl.getShaderParameter(s,gl.COMPILE_STATUS))console.error(gl.getShaderInfoLog(s));return s;};
  const pr=gl.createProgram();gl.attachShader(pr,sh(gl.VERTEX_SHADER,VS));gl.attachShader(pr,sh(gl.FRAGMENT_SHADER,FS));
  ['p','n','t'].forEach((a,i)=>gl.bindAttribLocation(pr,i,a));gl.linkProgram(pr);gl.useProgram(pr);
  const U={};['M','VP','C','E','K','time','S'].forEach(u=>U[u]=gl.getUniformLocation(pr,u));

  function mesh(v,i){const b=gl.createBuffer();gl.bindBuffer(gl.ARRAY_BUFFER,b);gl.bufferData(gl.ARRAY_BUFFER,new Float32Array(v),gl.STATIC_DRAW);
    const e=gl.createBuffer();gl.bindBuffer(gl.ELEMENT_ARRAY_BUFFER,e);gl.bufferData(gl.ELEMENT_ARRAY_BUFFER,new Uint16Array(i),gl.STATIC_DRAW);return{b,e,len:i.length};}
  function lathe(P,seg=72,uv){const v=[],ix=[],m=P.length;
    for(let k=0;k<m;k++){const a=P[Math.max(k-1,0)],b=P[Math.min(k+1,m-1)];let nr=b[1]-a[1],ny=-(b[0]-a[0]);const l=Math.hypot(nr,ny)||1;nr/=l;ny/=l;
      for(let j=0;j<=seg;j++){const th=j/seg*Math.PI*2,s=Math.sin(th),c=Math.cos(th);
        v.push(P[k][0]*s,P[k][1],P[k][0]*c,nr*s,ny,nr*c,j/seg*(uv?1:0)+.25,uv?k/(m-1):0);}}
    for(let k=0;k<m-1;k++)for(let j=0;j<seg;j++){const q=k*(seg+1)+j,u=q+seg+1;ix.push(q,q+1,u+1,q,u+1,u);}
    return mesh(v,ix);}
  function hex(ro,ri,h){const v=[],ix=[];
    const quad=(pts,ns)=>{const o=v.length/8;pts.forEach((p,i)=>{const n=ns.length>1?ns[i]:ns[0];v.push(...p,...n,0,0)});ix.push(o,o+1,o+2,o,o+2,o+3);};
    const at=(i,r,z)=>{const a=Math.PI/6+i*Math.PI/3;return[Math.cos(a)*r,Math.sin(a)*r,z];};
    const b=.07;
    for(let i=0;i<6;i++){const m=Math.PI/3+i*Math.PI/3,n=[Math.cos(m),Math.sin(m),0],neg=[-n[0],-n[1],0];
      quad([at(i,ro,-h+b),at(i+1,ro,-h+b),at(i+1,ro,h-b),at(i,ro,h-b)],[n]);
      for(const z of[1,-1]){const bn=[n[0]*.7,n[1]*.7,z*.7];
        quad([at(i,ro,z*(h-b)),at(i+1,ro,z*(h-b)),at(i+1,ro-b,z*h),at(i,ro-b,z*h)],[bn]);
        quad([at(i,ro-b,z*h),at(i+1,ro-b,z*h),at(i+1,ri,z*h),at(i,ri,z*h)],[[0,0,z]]);}
      if(ri>0)quad([at(i,ri,-h),at(i+1,ri,-h),at(i+1,ri,h),at(i,ri,h)],[neg]);}
    return mesh(v,ix);}
  const arc=(cr,cy,r,a0,a1,n=6)=>Array.from({length:n+1},(_,i)=>{const a=a0+(a1-a0)*i/n;return[cr+Math.cos(a)*r,cy+Math.sin(a)*r];});
  const H=Math.PI/2;
  const glass=lathe([[0,-1.27],[.4,-1.27],...arc(.7,-1.01,.26,-H,0),[.96,-.4],[.96,.2],...arc(.62,.62,.34,0,H*.85),[.72,1.0],[.71,1.2]]);
  const honey=lathe([[0,-1.17],[.4,-1.17],...arc(.69,-.97,.2,-H,0),[.89,-.4],[.89,.2],...arc(.6,.58,.29,0,H*.7),[.62,.87],[.4,.9],[0,.885]]);
  const lid=lathe([[0,1.1],[.74,1.1],[.78,1.12],[.79,1.16],[.77,1.18],[.77,1.36],...arc(.7,1.36,.07,0,H),[.62,1.43],[.6,1.455],[.3,1.465],[0,1.47]]);
  const label=lathe([[.972,-.72],[.972,-.46],[.972,-.2],[.972,.06],[.972,.32]],96,true);
  const rim=lathe([[.972,0],[.99,.018],[.972,.036]]);
  const cell=hex(1,.8,.24), fill=hex(.81,0,.13);
  const ball=lathe(arc(0,0,1,-H,H,12),20);

  const tex=gl.createTexture(), tc=document.createElement('canvas');tc.width=2048;tc.height=512;
  function setLabel(title='Honey',sub='for Kz'){const x=tc.getContext('2d');x.setTransform(1,0,0,512/340,0,0);
    const L=THEME.label,main=light(L)?blend(THEME.accent,'#000000',.55):blend(THEME.accent,'#ffffff',.5);
    x.fillStyle=L;x.fillRect(0,0,2048,340);
    x.strokeStyle=THEME.accent;x.lineWidth=5;[14,326].forEach(y=>{x.beginPath();x.moveTo(0,y);x.lineTo(2048,y);x.stroke();});
    for(const cx of[512,1536]){x.textAlign='center';x.textBaseline='alphabetic';
      x.fillStyle=main;x.font='700 132px Unbounded, sans-serif';x.fillText(title,cx,194,600);
      x.fillStyle=light(L)?'#2b1b08':'#fbf3e6';x.font='400 62px Pacifico, cursive';x.fillText(sub,cx,278,600);}
    gl.bindTexture(gl.TEXTURE_2D,tex);gl.pixelStorei(gl.UNPACK_FLIP_Y_WEBGL,true);
    gl.texImage2D(gl.TEXTURE_2D,0,gl.RGBA,gl.RGBA,gl.UNSIGNED_BYTE,tc);
    [gl.TEXTURE_WRAP_S,gl.TEXTURE_WRAP_T].forEach(k=>gl.texParameteri(gl.TEXTURE_2D,k,gl.CLAMP_TO_EDGE));
    gl.texParameteri(gl.TEXTURE_2D,gl.TEXTURE_MIN_FILTER,gl.LINEAR);}

  const mul=(a,b)=>{const o=new Float32Array(16);for(let c=0;c<4;c++)for(let r=0;r<4;r++)o[c*4+r]=a[r]*b[c*4]+a[4+r]*b[c*4+1]+a[8+r]*b[c*4+2]+a[12+r]*b[c*4+3];return o;};
  const T=(x,y,z)=>new Float32Array([1,0,0,0,0,1,0,0,0,0,1,0,x,y,z,1]);
  const S=(x,y=x,z=x)=>new Float32Array([x,0,0,0,0,y,0,0,0,0,z,0,0,0,0,1]);
  const RX=a=>{const c=Math.cos(a),s=Math.sin(a);return new Float32Array([1,0,0,0,0,c,s,0,0,-s,c,0,0,0,0,1]);};
  const RY=a=>{const c=Math.cos(a),s=Math.sin(a);return new Float32Array([c,0,-s,0,0,1,0,0,s,0,c,0,0,0,0,1]);};
  const RZ=a=>{const c=Math.cos(a),s=Math.sin(a);return new Float32Array([c,s,0,0,-s,c,0,0,0,0,1,0,0,0,0,1]);};
  const chain=(...m)=>m.reduce(mul);
  const FOV=35*Math.PI/180, DIST=9, HH=DIST*Math.tan(FOV/2);
  function camera(asp){const f=1/Math.tan(FOV/2),n=.1,fr=50;
    const P=new Float32Array([f/asp,0,0,0,0,f,0,0,0,0,(fr+n)/(n-fr),-1,0,0,2*fr*n/(n-fr),0]);
    gl.uniformMatrix4fv(U.VP,false,mul(P,T(0,0,-DIST)));gl.uniform3f(U.E,0,0,DIST);}
  function draw(m,model,kind,color=[1,1,1]){
    gl.bindBuffer(gl.ARRAY_BUFFER,m.b);gl.bindBuffer(gl.ELEMENT_ARRAY_BUFFER,m.e);
    [[3,0],[3,12],[2,24]].forEach(([s,o],i)=>{gl.enableVertexAttribArray(i);gl.vertexAttribPointer(i,s,gl.FLOAT,false,32,o);});
    gl.uniformMatrix4fv(U.M,false,model);gl.uniform1f(U.K,kind);gl.uniform3fv(U.C,color);
    gl.drawElements(gl.TRIANGLES,m.len,gl.UNSIGNED_SHORT,0);}
  let GOLD=rgb(THEME.accent);
  function jarSolid(J,color,lidM,kind=1){
    draw(honey,J,kind,color);draw(label,J,3);
    draw(rim,mul(J,T(0,-.745,0)),0,GOLD);draw(rim,mul(J,T(0,.31,0)),0,GOLD);
    draw(lid,mul(J,lidM||T(0,0,0)),0,GOLD);}
  function jarGlass(J){gl.depthMask(false);gl.enable(gl.CULL_FACE);
    gl.cullFace(gl.FRONT);draw(glass,J,2);gl.cullFace(gl.BACK);draw(glass,J,2);
    gl.disable(gl.CULL_FACE);gl.depthMask(true);}
  function begin(){gl.viewport(0,0,cv.width,cv.height);gl.clearColor(0,0,0,0);gl.depthMask(true);gl.clear(gl.COLOR_BUFFER_BIT|gl.DEPTH_BUFFER_BIT);
    gl.enable(gl.DEPTH_TEST);gl.enable(gl.BLEND);gl.blendFunc(gl.ONE,gl.ONE_MINUS_SRC_ALPHA);gl.uniform1i(U.S,0);}

  /* четыре положения: банка и соты */
  const KEY=[ // x, y, масштаб, rx, ry, rz, крышка
    [ .47,-.12,1.00, .10,-.30,-.20,0],
    [-.47, .00, .92, .12, 6.18, .14,0],
    [ .47,-.40, .90, .34,12.75,-.10,1],
    [-.46, .12, .98, .16,18.85, .00,0]];
  const N=19, rnd=i=>{const x=Math.sin(i*91.7+3.1)*43758.5;return x-Math.floor(x);};
  const grid=[];for(let q=-2;q<=2;q++)for(let r=-2;r<=2;r++)if(Math.abs(q+r)<=2)grid.push([Math.sqrt(3)*(q+r/2),1.5*r]);
  grid.sort((a,b)=>Math.hypot(...a)-Math.hypot(...b));
  function layout(k,i,t){ // x,y,z,rx,ry,rz,size
    const a=i/N*Math.PI*2;
    if(k===0){const o=a+t*.12,R=1.65+rnd(i)*.75;
      return[Math.cos(o)*R,(rnd(i+7)-.5)*3.9+Math.sin(t*.8+i)*.1,Math.sin(o)*.9-.9,rnd(i+2)*2+t*.2,rnd(i+4)*3+t*.25,rnd(i+9)*3,.08+rnd(i+5)*.17];}
    if(k===1)return[grid[i][0]*.52,grid[i][1]*.52,-1.7+Math.sin(t*1.4-Math.hypot(...grid[i]))*.12,0,0,0,.48];
    if(k===2){const o=a+t*.3;return[Math.cos(o)*1.8,-.98+Math.sin(o*3+t)*.08,Math.sin(o)*1.8,0,-o+Math.PI/2,0,.24];}
    return[grid[i][0]*.46,-1.62-Math.hypot(...grid[i])*.07+Math.sin(t*1.3+i)*.025,grid[i][1]*.46,Math.PI/2,0,0,.42];}

  const reduce=matchMedia('(prefers-reduced-motion: reduce)').matches;
  const scenes=[...document.querySelectorAll('.scene')], glow=document.getElementById('glow');
  let cur=0,mx=0,my=0,sx=0,sy=0,last=0,start=null;
  addEventListener('pointermove',e=>{if(e.pointerType==='touch')return;mx=e.clientX/innerWidth-.5;my=e.clientY/innerHeight-.5;},{passive:true});
  const ease=x=>x*x*(3-2*x), clamp=x=>Math.min(1,Math.max(0,x)), mix=(a,b,t)=>a+(b-a)*t;
  function progress(){const y=scrollY;for(let i=scenes.length-2;i>=0;i--){const a=scenes[i].offsetTop,b=scenes[i+1].offsetTop;
    const from=i?a:b-innerHeight; // между первым экраном и блоком о мёде стоит каталог
    if(y>=from)return i+clamp((y-from)/(b-from));}return 0;}
  function frame(now){
    requestAnimationFrame(frame);
    const t=reduce?0:now/1000,dt=Math.min(.05,(now-last)/1000||.016);last=now;if(start===null)start=now;
    const vh=innerHeight,y0=scrollY,out=top=>1-clamp((y0-top-vh*.12)/(vh*.6));
    const first=out(scenes[0].offsetTop),story=clamp((y0+vh*.6-scenes[1].offsetTop)/(vh*.5))*out(scenes[scenes.length-1].offsetTop);
    const fade=Math.max(first,story);
    cv.style.opacity=fade;cv.style.visibility=fade?'visible':'hidden';
    const follow=reduce?1:1-Math.exp(-dt*5.5);
    cur+=(progress()-cur)*follow;sx+=(mx-sx)*follow*.6;sy+=(my-sy)*follow*.6;
    const i=Math.min(2,Math.floor(cur)),f=ease(clamp(cur-i)),k=KEY[i].map((v,j)=>mix(v,KEY[i+1][j],f));
    glow.style.setProperty('--gx',(50+k[0]*50)+'%');glow.style.opacity=.4+.6*fade;
    if(!fade)return;
    const dpr=Math.min(devicePixelRatio||1,2),w=Math.round(cv.clientWidth*dpr),h=Math.round(cv.clientHeight*dpr);
    if(cv.width!==w||cv.height!==h){cv.width=w;cv.height=h;}
    const asp=w/h,narrow=cv.clientWidth<=760,HW=HH*asp;
    const intro=reduce?1:clamp((now-start)/1700),io=1-Math.pow(1-intro,4);
    let x=k[0]*HW,y=k[1],sc=k[2]*Math.min(1,asp/1.35);
    if(narrow){x=0;sc=k[2]*Math.min(.66,HW/2.1);y=1.05+k[1]*.35;}
    y+=Math.sin(t*1.1)*.07+(1-io)*4;
    begin();camera(asp);gl.uniform1f(U.time,t);
    const base=mul(T(x,y,0),S(sc*mix(.6,1,io)));
    const J=chain(base,RX(k[3]+sy*.25),RZ(k[5]+Math.sin(t*.7)*.025),RY(k[4]+sx*.7-(1-io)*5+Math.sin(t*.5)*.12));
    const l=k[6];
    const lidM=chain(T(l*.42,l*.95+Math.sin(t*2)*.04*l,0),T(0,1.28,0),RZ(-l*.42),RY(l*t*.8),T(0,-1.28,0));
    jarSolid(J,PRODUCTS[0].color,lidM);
    const world=chain(base,RX(sy*.18+.06),RY(sx*.3));
    for(let n=0;n<(THEME.decor?N:0);n++){
      const d=ease(clamp((clamp(cur-i)-n/N*.28)/.72)),A=layout(i,n,t),B=layout(i+1,n,t),v=A.map((a,j)=>mix(a,B[j],d));
      const M=chain(world,T(v[0],v[1],v[2]),RY(v[4]),RX(v[3]),RZ(v[5]),S(v[6]*io));
      draw(cell,M,0,GOLD);
      if(n%3===0)draw(fill,M,1,PRODUCTS[0].color);}
    if(l>.02)for(let n=0;n<5;n++){const q=(t*.55+n/5)%1,r=(.055+rnd(n)*.045)*l*Math.sin(q*Math.PI);
      draw(ball,chain(J,T(.12+(rnd(n+3)-.5)*.5,mix(1.1+l*.9,.95,q*q),(rnd(n+8)-.5)*.4),S(r,r*(1.3+q),r)),1,PRODUCTS[0].color);}
    for(let n=0;n<(THEME.decor?34:0);n++){const px=(rnd(n+20)-.5)*HW*2.2,py=((rnd(n+60)*7+t*(.08+rnd(n)*.16)+scrollY*.0012)%7)-3.5;
      draw(ball,mul(T(px+sx*rnd(n+4),py,-3+rnd(n+90)*4),S((.008+rnd(n+40)*.022)*io)),4,GOLD);}
    jarGlass(J);
  }
  function thumbs(){
    const w=cv.width,h=cv.height;cv.width=440;cv.height=520;
    const out=PRODUCTS.map(p=>{const u=p.type==='urbech';u?setLabel('Urbech','For Dagestan'):setLabel();begin();camera(440/520);gl.uniform1f(U.time,1);
      const J=chain(T(0,-.17,0),S(1.72),RX(.2),RY(-.12));jarSolid(J,p.color,null,u?5:1);jarGlass(J);return cv.toDataURL('image/png');});
    cv.width=w||1;cv.height=h||1;setLabel();return out;}
  cv.addEventListener('webglcontextlost',e=>{e.preventDefault();cv.hidden=true;});
  return {thumbs,label:setLabel,accent:()=>{GOLD=rgb(THEME.accent);},run:()=>requestAnimationFrame(frame)};
})();

/* ===== Каталог и корзина ===== */
const money=n=>n.toLocaleString('ru-RU')+' '+SHOP.currency;
const priceOf=(p,s)=>SETTINGS.prices[p.id][s.id];
const inStock=p=>SETTINGS.stock[p.id]===true;
const find=key=>{const [a,b]=key.split(':'),p=PRODUCTS.find(x=>x.id===a),s=p&&SIZES[p.type].find(x=>x.id===b);return s?{p,s}:null;};
const title=p=>p.type==='honey'?`Мёд «${p.name}»`:`Урбеч ${p.name.toLowerCase()}`;
const chosen={};
for(const type of Object.keys(SIZES))$('grid-'+type).innerHTML=PRODUCTS.filter(p=>p.type===type).map(p=>{chosen[p.id]=SIZES[type][0];
  return `<article class="card" data-id="${p.id}" style="--tone:rgb(${p.color.map(c=>Math.round(c*255))})">
  <div class="jar"><span></span></div><span class="badge ${inStock(p)?'yes':''}">${inStock(p)?'В наличии':'Нет в наличии'}</span><h3>${p.name}</h3><p>${p.text}</p>
  <div class="sizes">${SIZES[type].map((s,i)=>`<button type="button" data-size="${s.id}" aria-pressed="${!i}">${s.name}</button>`).join('')}</div>
  <div class="buy"><span class="price">${money(priceOf(p,SIZES[type][0]))}</span><button class="btn small" type="button" data-add>${inStock(p)?'В корзину':'Предзаказ'}</button></div></article>`;}).join('');
let cart={};
try{const saved=JSON.parse(localStorage.getItem('kavkaz-cart-2')||'{}');
  for(const [k,q] of Object.entries(saved))if(find(k)&&q>=1)cart[k]=Math.floor(q);}catch(e){}
function order(){
  let total=0,n=0;const have=[],pre=[];
  for(const [key,q] of Object.entries(cart)){const {p,s}=find(key),sum=priceOf(p,s)*q;total+=sum;(inStock(p)?have:pre).push({p,line:`${title(p)}, ${s.name} × ${q} = ${money(sum)}`});}
  const part=(head,list)=>list.length?[head,...list.map(x=>`${++n}. ${x.line}`),'']:[];
  const onlyPre=pre.length&&!have.length;
  const name=$('fName').value.trim(),addr=$('fAddr').value.trim();
  const text=[`Здравствуйте! Хочу сделать ${onlyPre?'предзаказ':'заказ'} в Kavkaz shop:`,'',...part('В наличии:',have),...part('Предзаказ:',pre),`Итого: ${money(total)}`,
    ...(name?[`Имя: ${name}`]:[]),...(addr?[`Доставка: ${addr}`]:[])].join('\n');
  $('orderText').value=text;
  $('wa').href=`https://wa.me/${SHOP.whatsapp}?text=${encodeURIComponent(text)}`;
  $('wa').textContent=onlyPre?'Оформить предзаказ в WhatsApp':'Заказать в WhatsApp';
  $('preNote').hidden=!pre.length;
  $('copy').textContent='Скопировать текст';
  return total;
}
function render(){
  try{localStorage.setItem('kavkaz-cart-2',JSON.stringify(cart));}catch(e){}
  let count=0;
  const rows=Object.entries(cart).map(([key,q])=>{const {p,s}=find(key);count+=q;
    return `<div class="row"><b>${title(p)}, ${s.name}${inStock(p)?'':' · предзаказ'}</b><span>${money(priceOf(p,s)*q)}</span><div class="qty"><button type="button" data-k="${key}" data-d="-1" aria-label="Убрать одну банку">−</button><span>${q}</span><button type="button" data-k="${key}" data-d="1" aria-label="Добавить банку">+</button></div></div>`;});
  $('items').innerHTML=rows.join('')||'<p class="note">Корзина пуста. Добавьте товар из каталога.</p>';
  $('total').textContent=money(order());$('count').textContent=count;
  $('form').hidden=!count;$('totalRow').hidden=!count;
}
$('catalog').addEventListener('click',e=>{const card=e.target.closest('.card');if(!card)return;const p=PRODUCTS.find(x=>x.id===card.dataset.id);
  const size=e.target.closest('[data-size]');
  if(size){chosen[p.id]=SIZES[p.type].find(s=>s.id===size.dataset.size);
    card.querySelectorAll('[data-size]').forEach(b=>b.setAttribute('aria-pressed',b===size));
    card.querySelector('.price').textContent=money(priceOf(p,chosen[p.id]));}
  const add=e.target.closest('[data-add]');
  if(add){const k=p.id+':'+chosen[p.id].id;cart[k]=(cart[k]||0)+1;render();add.textContent='Добавлено ✓';clearTimeout(add.t);add.t=setTimeout(()=>add.textContent=inStock(p)?'В корзину':'Предзаказ',1300);}});
document.querySelectorAll('.card').forEach(c=>{
  c.addEventListener('pointermove',e=>{if(e.pointerType==='touch')return;const r=c.getBoundingClientRect();
    c.style.setProperty('--ry',((e.clientX-r.left)/r.width-.5)*9+'deg');c.style.setProperty('--rx',(.5-(e.clientY-r.top)/r.height)*9+'deg');});
  c.addEventListener('pointerleave',()=>{c.style.setProperty('--rx','0deg');c.style.setProperty('--ry','0deg');});});
const PANELS={drawer:['openCart','closeCart'],themes:['openTheme','closeTheme'],admin:['openAdmin','closeAdmin']};
function show(id){const was=Object.keys(PANELS).find(k=>!$(k).hidden);
  for(const k in PANELS)$(k).hidden=k!==id;
  $('shade').hidden=!id;document.body.style.overflow=id?'hidden':'';
  const focus=id?$(PANELS[id][1]):was&&$(PANELS[was][0]);if(focus)focus.focus({preventScroll:true});}
$('openCart').onclick=()=>show('drawer');$('openTheme').onclick=()=>show('themes');
for(const k in PANELS)$(PANELS[k][1]).onclick=()=>show(null);
$('shade').onclick=()=>show(null);
addEventListener('keydown',e=>{if(e.key==='Escape')show(null);});
$('items').addEventListener('click',e=>{const b=e.target.closest('[data-k]');if(!b)return;const k=b.dataset.k;cart[k]+=+b.dataset.d;if(cart[k]<=0)delete cart[k];render();});
$('form').addEventListener('submit',e=>e.preventDefault());
$('form').addEventListener('input',order);
$('copy').onclick=async()=>{try{await navigator.clipboard.writeText($('orderText').value);$('copy').textContent='Скопировано ✓';}
  catch(e){$('orderText').select();$('copy').textContent='Текст выделен, скопируйте его';}};
render();

/* ===== Опт ===== */
const OPT=PRODUCTS.filter(p=>SETTINGS.opt[p.id]);
let kg={};
try{const saved=JSON.parse(localStorage.getItem('kavkaz-opt')||'{}');for(const p of OPT)if(saved[p.id]>=1)kg[p.id]=Math.min(999,Math.floor(saved[p.id]));}catch(e){}
$('optMinText').textContent=money(SETTINGS.optMin);
$('optRows').innerHTML=OPT.map(p=>`<div class="optrow" data-id="${p.id}"><div><b>${title(p)}</b><small>${money(SETTINGS.opt[p.id])} за 1 кг · ${inStock(p)?'в наличии':'предзаказ'}</small></div>
  <div class="qty"><button type="button" data-d="-1" aria-label="Минус 1 кг">−</button><input type="number" min="0" max="999" step="1" inputmode="numeric" value="${kg[p.id]||0}" aria-label="Килограммов: ${title(p)}"><button type="button" data-d="1" aria-label="Плюс 1 кг">+</button></div><output></output></div>`).join('');
function optUpdate(){
  let total=0;const lines=[];
  for(const p of OPT){const q=kg[p.id]||0,sum=q*SETTINGS.opt[p.id];total+=sum;
    $('optRows').querySelector(`[data-id="${p.id}"] output`).textContent=money(sum);
    if(q)lines.push(`${lines.length+1}. ${title(p)}, ${q} кг × ${money(SETTINGS.opt[p.id])} = ${money(sum)} (${inStock(p)?'в наличии':'предзаказ'})`);}
  try{localStorage.setItem('kavkaz-opt',JSON.stringify(kg));}catch(e){}
  const ready=total>0&&total>=SETTINGS.optMin,name=$('oName').value.trim(),addr=$('oAddr').value.trim();
  const text=['Здравствуйте! Хочу сделать оптовый заказ в Kavkaz shop:','',...lines,'',`Итого оптом: ${money(total)}`,
    ...(name?[`Имя: ${name}`]:[]),...(addr?[`Доставка: ${addr}`]:[])].join('\n');
  $('optTotal').textContent=money(total);
  $('optBar').style.width=Math.min(100,total/SETTINGS.optMin*100)+'%';
  $('optStatus').textContent=ready?'Минимальная сумма набрана. Откройте WhatsApp и нажмите «Отправить».':`Добавьте ещё на ${money(SETTINGS.optMin-total)}, чтобы оформить опт.`;
  $('optText').value=ready?text:'';$('optTextBox').hidden=!ready;$('optCopy').disabled=!ready;$('optCopy').textContent='Скопировать текст';
  const a=$('optWa');a.setAttribute('aria-disabled',!ready);
  if(ready)a.href=`https://wa.me/${SHOP.whatsapp}?text=${encodeURIComponent(text)}`;else a.removeAttribute('href');
}
function setKg(id,v){kg[id]=Math.min(999,Math.max(0,Math.floor(v)||0));optUpdate();}
$('optRows').addEventListener('click',e=>{const b=e.target.closest('[data-d]');if(!b)return;const row=b.closest('.optrow'),id=row.dataset.id;
  setKg(id,(kg[id]||0)+Number(b.dataset.d));row.querySelector('input').value=kg[id];});
$('optRows').addEventListener('input',e=>setKg(e.target.closest('.optrow').dataset.id,Number(e.target.value)));
$('optRows').addEventListener('change',e=>{e.target.value=kg[e.target.closest('.optrow').dataset.id];});
$('optForm').addEventListener('submit',e=>e.preventDefault());
$('optForm').addEventListener('input',optUpdate);
$('optCopy').onclick=async()=>{try{await navigator.clipboard.writeText($('optText').value);$('optCopy').textContent='Скопировано ✓';}
  catch(e){$('optText').select();$('optCopy').textContent='Текст выделен, скопируйте его';}};
optUpdate();

/* ===== Кнопка «Тема» ===== */
let redraw=()=>{},redrawTimer;
function fillTheme(){for(const el of $('themes').querySelectorAll('[data-theme-key]')){const k=el.dataset.themeKey;if(el.type==='checkbox')el.checked=THEME[k];else el.value=THEME[k];}}
function setTheme(change,keep=true){Object.assign(THEME,cleanTheme(change));paint();
  if(keep)try{localStorage.setItem('kavkaz-theme',JSON.stringify(THEME));}catch(e){}
  clearTimeout(redrawTimer);redrawTimer=setTimeout(()=>redraw(),180);}
$('presets').innerHTML=Object.entries(PRESETS).map(([n,t])=>`<button type="button" class="btn small" data-preset="${n}" style="background:${t.bg};color:${t.text};border-color:${t.accent}">${n}</button>`).join('');
$('presets').addEventListener('click',e=>{const b=e.target.closest('[data-preset]');if(!b)return;setTheme(PRESETS[b.dataset.preset]);fillTheme();});
$('themes').addEventListener('input',e=>{const k=e.target.dataset.themeKey;if(k)setTheme({[k]:e.target.type==='checkbox'?e.target.checked:e.target.value});});
$('themeReset').onclick=()=>{try{localStorage.removeItem('kavkaz-theme');}catch(e){}setTheme(SETTINGS.theme,false);fillTheme();};
fillTheme();

/* ===== Админка ===== */
// Собирает страницу заново из исходников, а не из того, что сейчас на экране
function source(settings){
  return '<title>Kavkaz shop</title>\n<meta name="claude:viewport-fit-sides" content="cover">\n'
    +$('fonts').outerHTML+'\n<style id="css">'+$('css').textContent+'<\/style>\n'
    +'<script type="application/json" id="settings">'+JSON.stringify(settings)+'<\/script>\n'
    +'<template id="app">'+$('app').innerHTML+'<\/template>\n'
    +'<script id="main">'+$('main').textContent+'<\/script>\n';
}
function fullPage(settings){
  const reset=':root{color-scheme:light;padding:env(safe-area-inset-top,0px) 0 env(safe-area-inset-bottom,0px)}body{margin:0;font:14px system-ui,sans-serif}img{max-width:100%}[hidden]{display:none!important}';
  return '<!doctype html><html><head><meta charset=utf8><meta name=viewport content="width=device-width,initial-scale=1,viewport-fit=cover"><style>'+reset+'</style></head><body>'+source(settings)+'</body></html>';
}
let publisher=null;
const field=(label,kind,id,size,value)=>`<label>${label}<input type="number" min="1" step="1" inputmode="numeric" data-kind="${kind}" data-p="${id}" data-s="${size}" value="${value}"></label>`;
function fillAdmin(){$('adminNote').textContent='';
  $('priceFields').innerHTML=PRODUCTS.map(p=>`<div class="pr"><b>${title(p)}</b><label class="check"><input type="checkbox" data-kind="stock" data-p="${p.id}" ${inStock(p)?'checked':''}>В наличии</label>
    <div>${SIZES[p.type].map(s=>field(s.name,'price',p.id,s.id,priceOf(p,s))).join('')}</div>${SETTINGS.opt[p.id]?`<div>${field('Опт, за 1 кг','opt',p.id,'',SETTINGS.opt[p.id])}</div>`:''}</div>`).join('')
    +field('Минимальная сумма опта','min','','',SETTINGS.optMin);}
$('openAdmin').onclick=()=>{fillAdmin();show('admin');};
async function save(next,note,button){
  if(publisher){button.disabled=true;note.textContent='Сохраняю…';
    try{await publisher.publish(fullPage(next));note.textContent='Сохранено.';}
    catch(err){note.textContent=['not_writer','not_granted'].includes(err.code)?'Нет прав на изменение этой страницы.':err.code==='conflict'?'Страница уже обновилась. Откройте панель снова.':'Не удалось сохранить. Попробуйте ещё раз.';}
    button.disabled=false;}
  else{const a=document.createElement('a');a.href=URL.createObjectURL(new Blob([fullPage(next)],{type:'text/html'}));a.download='index.html';a.click();
    Object.assign(SETTINGS,next);note.textContent='Скачан новый index.html. Замените им старый файл сайта.';}}
const copy=()=>JSON.parse(JSON.stringify(SETTINGS));
$('priceForm').addEventListener('submit',e=>{e.preventDefault();
  const next=copy(),note=$('adminNote');
  for(const i of $('priceFields').querySelectorAll('input')){const {kind,p,s}=i.dataset;
    if(kind==='stock'){next.stock[p]=i.checked;continue;}
    const v=Number(i.value);
    if(!Number.isInteger(v)||v<1){note.textContent='Впишите цену целым числом больше нуля.';i.focus();return;}
    if(kind==='price')next.prices[p][s]=v;else if(kind==='opt')next.opt[p]=v;else next.optMin=v;}
  save(next,note,$('save'));});
$('themeSave').onclick=()=>{const next=copy();next.theme={...THEME};
  try{localStorage.removeItem('kavkaz-theme');}catch(e){}
  save(next,$('themeNote'),$('themeSave'));};
(async()=>{
  if(window.claude){ // на claude.ai админку видит только тот, кто может редактировать страницу
    const [a,u]=await Promise.all([claude.use('artifact'),claude.use('user')]);
    if(a&&u&&await u.canEdit()){publisher=a;$('openAdmin').hidden=$('themeSave').hidden=false;}
  }else{ // на своём хостинге: адрес сайта с #admin
    const check=()=>{if(location.hash==='#admin'){$('openAdmin').hidden=$('themeSave').hidden=false;$('save').textContent='Скачать сайт с изменениями';fillAdmin();show('admin');}};
    check();addEventListener('hashchange',check);}
})();

if(Scene){
  const boot=()=>{Scene.label();Scene.thumbs().forEach((src,i)=>{document.querySelectorAll('.jar')[i].innerHTML=`<img src="${src}" alt="Банка: ${title(PRODUCTS[i])}">`;});};
  boot();Scene.run();redraw=()=>{Scene.accent();boot();};
  if(document.fonts)Promise.all([document.fonts.load('700 100px Unbounded','Honey'),document.fonts.load('400 62px Pacifico','for Kz For Dagestan')]).then(boot).catch(()=>{});
}
</script>

</body>
</html>

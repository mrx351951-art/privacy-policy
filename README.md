<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Privacy Policy – Daily Hisab</title>
<meta name="description" content="Privacy Policy for the Daily Hisab Android app by Abdal Hossen.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Hind+Siliguri:wght@400;600;700&family=Source+Serif+4:opsz,wght@8..60,400;8..60,600&display=swap" rel="stylesheet">
<style>
:root{
  --green-900:#034d24; --green-700:#0a7a3a; --green-500:#1aa24f; --green-100:#e3f4e8; --green-50:#f2faf4;
  --gold:#f5b800;
  --bg:#f6faf7; --surface:#ffffff; --text:#1d2a22; --muted:#5a6b60; --line:#d9e7dd;
  --head:'Hind Siliguri','Segoe UI',system-ui,-apple-system,sans-serif;
  --body:'Source Serif 4',Georgia,'Times New Roman',serif;
}
@media (prefers-color-scheme: dark){
  :root:not([data-theme="light"]){
    --bg:#0c1710; --surface:#122019; --text:#e4efe8; --muted:#9db3a5; --line:#24382c; --green-100:#16301f; --green-50:#0f2418; --green-700:#4fd17f;
  }
}
*{box-sizing:border-box}
html{scroll-padding-top:24px}
@media (prefers-reduced-motion:no-preference){html{scroll-behavior:smooth}}
body{margin:0;background:var(--bg);color:var(--text);font:18px/1.7 var(--body);-webkit-font-smoothing:antialiased}
:root{padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
a{color:var(--green-700)}
a:focus-visible,summary:focus-visible{outline:3px solid var(--gold);outline-offset:3px;border-radius:4px}

.masthead{background:linear-gradient(160deg,var(--green-700),var(--green-900));color:#fff}
.masthead .in{max-width:1080px;margin:0 auto;padding:44px 24px 52px;display:flex;gap:24px;align-items:center}
.masthead img{width:84px;height:84px;border-radius:20px;flex:none;box-shadow:0 0 0 3px rgba(255,255,255,.35)}
.masthead h1{margin:0;font:700 clamp(30px,5vw,46px)/1.15 var(--head);letter-spacing:-.01em}
.masthead p{margin:8px 0 0;font:400 17px/1.5 var(--head);color:#d4f3de}

.wrap{max-width:1080px;margin:0 auto;padding:0 24px 72px;display:grid;grid-template-columns:240px minmax(0,1fr);gap:56px}
nav.toc{position:sticky;top:24px;align-self:start;padding-top:36px;font:400 15px/1.45 var(--head)}
nav.toc strong{display:block;margin-bottom:10px;font-weight:600;color:var(--muted)}
nav.toc ol{list-style:none;margin:0;padding:0;border-left:2px solid var(--line)}
nav.toc a{display:block;padding:5px 0 5px 14px;margin-left:-2px;border-left:2px solid transparent;color:var(--text);text-decoration:none}
nav.toc a:hover{border-left-color:var(--green-500);color:var(--green-700)}
details.toc-m{display:none}

main{padding-top:36px;max-width:680px}
.summary{background:var(--green-50);border:1px solid var(--line);border-left:6px solid var(--green-700);border-radius:10px;padding:22px 26px;margin-bottom:12px}
.summary h2{margin:0 0 10px;font:700 21px/1.3 var(--head);border:0;padding:0}
.summary ul{margin:0;padding:0;list-style:none}
.summary li{position:relative;padding-left:30px;margin:7px 0}
.summary li::before{content:"✓";position:absolute;left:0;top:0;color:var(--green-700);font:700 18px/1.7 var(--head)}
.meta{font:400 15px/1.6 var(--head);color:var(--muted);margin:18px 0 0}
.meta b{color:var(--text);font-weight:600}

section{padding-top:14px}
h2{font:700 25px/1.3 var(--head);margin:44px 0 12px;padding-top:26px;border-top:1px solid var(--line);color:var(--green-900)}
@media (prefers-color-scheme: dark){:root:not([data-theme="light"]) h2{color:#bfeccf}}
h2 .n{display:inline-block;min-width:1.7em;color:var(--green-700);font-weight:600}
h3{font:600 18px/1.4 var(--head);margin:22px 0 4px}
p{margin:10px 0}
ul.pl{padding-left:22px;margin:10px 0}
ul.pl li{margin:6px 0;padding-left:4px}
ul.pl li::marker{color:var(--green-500)}
.note{background:var(--surface);border:1px solid var(--line);border-radius:10px;padding:16px 20px;margin:16px 0;font-size:17px}
.contact{background:var(--surface);border:1px solid var(--line);border-radius:12px;padding:20px 24px;margin-top:14px;font:400 17px/1.8 var(--head)}
.contact b{font-weight:600}
footer{margin-top:48px;padding-top:20px;border-top:1px solid var(--line);font:400 14px/1.6 var(--head);color:var(--muted)}

@media (max-width:900px){
  .wrap{grid-template-columns:1fr;gap:0}
  nav.toc{display:none}
  details.toc-m{display:block;margin-top:24px;background:var(--surface);border:1px solid var(--line);border-radius:10px;font:400 16px/1.5 var(--head)}
  details.toc-m summary{padding:14px 18px;font-weight:600;cursor:pointer}
  details.toc-m ol{margin:0;padding:0 18px 14px 40px}
  details.toc-m a{display:block;padding:4px 0;color:var(--text);text-decoration:none}
  .masthead .in{padding:32px 20px 38px;gap:16px}
  .masthead img{width:64px;height:64px;border-radius:15px}
  .wrap{padding:0 20px 56px}
  body{font-size:17px}
}
@media print{
  .masthead{background:#fff;color:#000}.masthead p{color:#333}nav.toc,details.toc-m{display:none}
  .wrap{display:block}body{background:#fff;color:#000}
}
</style>
</head>
<body>
<header class="masthead">
  <div class="in">
    <img src="data:image/png;base64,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" alt="Daily Hisab app icon" width="84" height="84">
    <div>
      <h1>Privacy Policy</h1>
      <p>Daily Hisab (ডেইলি হিসাব) · Android app by Abdal Hossen</p>
    </div>
  </div>
</header>

<div class="wrap">
<nav class="toc" aria-label="Contents">
  <strong>On this page</strong>
  <ol>
    <li><a href="#overview">Overview</a></li>
    <li><a href="#stored">Data stored on your device</a></li>
    <li><a href="#not-collected">What we do not collect</a></li>
    <li><a href="#permissions">Permissions</a></li>
    <li><a href="#third-party">Third-party services</a></li>
    <li><a href="#ads">Advertising</a></li>
    <li><a href="#sharing">Sharing and exports</a></li>
    <li><a href="#control">Your control and deletion</a></li>
    <li><a href="#children">Children’s privacy</a></li>
    <li><a href="#security">Security</a></li>
    <li><a href="#changes">Changes to this policy</a></li>
    <li><a href="#contact">Contact</a></li>
  </ol>
</nav>

<main>
  <details class="toc-m">
    <summary>On this page</summary>
    <ol>
      <li><a href="#overview">Overview</a></li>
      <li><a href="#stored">Data stored on your device</a></li>
      <li><a href="#not-collected">What we do not collect</a></li>
      <li><a href="#permissions">Permissions</a></li>
      <li><a href="#third-party">Third-party services</a></li>
      <li><a href="#ads">Advertising</a></li>
      <li><a href="#sharing">Sharing and exports</a></li>
      <li><a href="#control">Your control and deletion</a></li>
      <li><a href="#children">Children’s privacy</a></li>
      <li><a href="#security">Security</a></li>
      <li><a href="#changes">Changes to this policy</a></li>
      <li><a href="#contact">Contact</a></li>
    </ol>
  </details>

  <div class="summary" style="margin-top:28px">
    <h2>In short</h2>
    <ul>
      <li>No account, no sign-up, and no login.</li>
      <li>Your accounts, history and shop details stay on your own phone.</li>
      <li>We do not collect your data on any server.</li>
      <li>The app shows no ads today. If that changes, this policy will be updated first.</li>
      <li>You can delete everything at any time from Settings.</li>
    </ul>
  </div>
  <p class="meta"><b>Effective date:</b> November 26, 2026 &nbsp;·&nbsp; <b>Last updated:</b> November 26, 2026</p>

  <section id="overview">
    <h2><span class="n">1.</span>Overview</h2>
    <p>Daily Hisab (“the App”, “we”, “our”) is an Android app for daily accounting. It includes a cash counter, credit and debit entries, amount-to-words conversion, saved calculation history, and PDF receipts. The App is developed by Abdal Hossen.</p>
    <p>This Privacy Policy explains what information the App handles, where it is kept, and the choices you have. The App is built to work offline first: your records are created and kept on your device, and we do not run a server that receives them.</p>
  </section>

  <section id="stored">
    <h2><span class="n">2.</span>Data stored on your device</h2>
    <p>The following information is created by you and stored locally on your device only:</p>
    <ul class="pl">
      <li><b>Shop profile:</b> shop name, proprietor name, cashier name, mobile number and address, if you choose to enter them.</li>
      <li><b>Shop picture:</b> an image you pick from your gallery. A copy is saved in the App’s private internal storage, which other apps cannot read.</li>
      <li><b>Transactions and calculations:</b> credit (+) and debit (−) entries, banknote counts, totals, net balances and date and time stamps.</li>
      <li><b>Preferences:</b> your chosen language (Bengali, English, Arabic, Hindi or Urdu) and theme (Light, Dark or System Default).</li>
      <li><b>Files you generate:</b> PDF receipts and JSON backup files that you create with the App and save on your device.</li>
    </ul>
    <p>None of this information is sent to us or to any server operated by us.</p>
  </section>

  <section id="not-collected">
    <h2><span class="n">3.</span>What we do not collect</h2>
    <p>We do not collect, sell or share your personal, financial or device data. We do not collect your location, contacts, messages, call history, camera images or microphone recordings. We do not ask for your card or bank details.</p>
  </section>

  <section id="permissions">
    <h2><span class="n">4.</span>Permissions</h2>
    <p>The App does not ask for storage, location, camera, contacts or microphone permissions. It uses these built-in Android features instead:</p>
    <ul class="pl">
      <li><b>System photo picker:</b> lets you choose a shop picture. The App only receives the one image you select.</li>
      <li><b>Android printing service:</b> sends a PDF receipt to a printer or saves it as a PDF, using your device’s own print screen.</li>
      <li><b>Internet access:</b> used only by Google Play features described below, such as purchases and updates. Your records are not uploaded.</li>
    </ul>
  </section>

  <section id="third-party">
    <h2><span class="n">5.</span>Third-party services</h2>
    <p>The App relies on a few Google and Android services. Each has its own privacy policy, and we do not control how they handle information.</p>
    <ul class="pl">
      <li><b>Google Play Billing:</b> handles optional purchases such as Premium. Payment is processed by Google Play. We never see or store your card or bank details. We only learn whether a purchase is active so the App can unlock Premium features.</li>
      <li><b>Google Play Store:</b> used when you check for updates, rate the App or share a link to it.</li>
      <li><b>Android Text-to-Speech:</b> the “Speak” feature reads amounts aloud using the speech engine installed on your device. Depending on your device and engine settings, that engine may use its own online voices under its provider’s policy.</li>
    </ul>
  </section>

  <section id="ads">
    <h2><span class="n">6.</span>Advertising</h2>
    <p>The App does not show advertisements at the time of this policy.</p>
    <p>We may introduce ads in a future version. If we do, we will use a third-party ad service, for example Google AdMob, and we will update this policy and our Google Play Data safety information before the ads appear. Ad services typically use your device’s advertising ID, IP address and basic device and app information to show and measure ads. Your shop profile and accounting entries will never be sent to advertisers. Buying Premium is intended to remove ads.</p>
  </section>

  <section id="sharing">
    <h2><span class="n">7.</span>Sharing and exports</h2>
    <p>The App has Share, PDF, Receipt and Backup features. When you use them, the App creates a file or text and hands it to the app you choose, such as a messenger, email app or file manager. You decide what to share and with whom. After you share something, the receiving app’s own privacy policy applies, and we cannot control or recall it.</p>
  </section>

  <section id="control">
    <h2><span class="n">8.</span>Your control and deletion</h2>
    <p>You are in control of your data at all times:</p>
    <ul class="pl">
      <li>Delete individual records from the History screen.</li>
      <li>Delete all data stored inside the App, including calculation logs, shop profile, settings and your shop picture, at any time from <b>Settings → Clear All Data (সকল ডাটা মুছুন)</b>.</li>
      <li>Uninstalling the App also removes the data kept in its private storage.</li>
    </ul>
    <div class="note">PDF receipts and backup files that you saved or exported outside the App’s private storage, for example in your Documents folder, belong to you. Delete them with your file manager if you no longer want them.</div>
    <p>Because we do not hold your data on any server, we cannot recover it for you if it is deleted or your device is lost. Keep a backup file in a safe place if your records matter to you.</p>
  </section>

  <section id="children">
    <h2><span class="n">9.</span>Children’s privacy</h2>
    <p>Daily Hisab is a general-purpose utility for cash counting and shop accounts. It is not directed at children under 13, and we do not knowingly collect personal information from children.</p>
  </section>

  <section id="security">
    <h2><span class="n">10.</span>Security</h2>
    <p>Your information stays on your device, so it is protected by your device’s security features such as screen lock and storage encryption. We recommend keeping your phone locked, keeping Android up to date, and storing backup files somewhere safe. No system is completely secure, and we cannot guarantee absolute security.</p>
  </section>

  <section id="changes">
    <h2><span class="n">11.</span>Changes to this policy</h2>
    <p>We may update this Privacy Policy from time to time, for example when we add new features. The updated version will be posted on this page with a new effective date. Please check it now and then.</p>
  </section>

  <section id="contact">
    <h2><span class="n">12.</span>Contact</h2>
    <p>If you have questions or concerns about this policy or the App, contact us:</p>
    <div class="contact">
      <b>Developer:</b> Abdal Hossen<br>
      <b>App:</b> Daily Hisab (ডেইলি হিসাব)<br>
      <b>Email:</b> <a href="mailto:mrx351951@gmail.com">mrx351951@gmail.com</a>
    </div>
  </section>

  <footer>© 2026 Abdal Hossen. Daily Hisab Privacy Policy.</footer>
</main>
</div>
</body>
</html>


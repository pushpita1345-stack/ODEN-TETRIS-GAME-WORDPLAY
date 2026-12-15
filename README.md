# ODEN-TETRIS-GAME-WORDPLAY
OWN YOUR DEN. PROTECT WHAT MATTERS.
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>ODEN: Own Your Den</title>
<meta name="claude:search" content="A vertical falling-block arcade game for the ODEN brand. Gold bricks carry letters that spell 56 data privacy terms; each finished word unlocks its meaning and a real-life use in a codex. Midnight-blue grid with a Rajput fort silhouette, chhatri domes and jaali patterns, pixel-art HUD with score, level, den shield and next piece. Has undo and restart. Similar to Tetris.">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,700;1,400&family=Press+Start+2P&display=swap">
<style>
:root{--um:#2A1710;--red:#C8102E;--gold:#E0A83A;--cream:#F2E6CF;--terra:#C65D3A;--teal:#2F8F88;--mid:#0D1633;
 box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);color-scheme:dark}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*,*::before,*::after{box-sizing:border-box}
body{margin:0;background:#140C0A;color:var(--cream);font-family:"Playfair Display",Georgia,serif;display:flex;justify-content:center;padding:12px}
.card{position:relative;width:100%;max-width:540px;background:var(--um);border:2px solid var(--red);padding:16px 14px 14px}
.card::before{content:"";position:absolute;inset:5px;border:2px solid var(--red);pointer-events:none}
.px{font-family:"Press Start 2P","Courier New",monospace}
h1{margin:4px 0 2px;text-align:center;color:var(--gold);font-size:clamp(18px,6vw,26px);letter-spacing:.1em;font-weight:400}
.sub{margin:0 0 12px;text-align:center;font-size:8px;color:var(--terra);letter-spacing:.08em}
.row{display:flex;gap:12px;justify-content:center;align-items:flex-start}
.wellwrap{position:relative;background:#7A3B1E;padding:5px}
canvas{display:block;background:var(--mid);height:min(50vh,460px);aspect-ratio:1/2;width:auto}
.side{display:flex;flex-direction:column;gap:12px;width:96px}
.side canvas{height:auto;width:96px;aspect-ratio:1/1;border:3px solid #7A3B1E}
.lab{font-size:7px;color:var(--teal);margin-bottom:6px;display:block}
.val{font-size:12px;color:var(--gold);word-break:break-all}
.bar{height:12px;background:var(--mid);border:2px solid #7A3B1E}
.bar i{display:block;height:100%;width:100%;background:var(--teal);transition:width .2s}
.bar.low i{background:var(--red)}
.overlay{position:absolute;inset:5px;background:rgba(13,22,51,.9);display:flex;flex-direction:column;align-items:center;justify-content:center;gap:14px;text-align:center;padding:14px}
.overlay[hidden]{display:none}
.overlay p{margin:0;font-style:italic;font-size:15px;line-height:1.4}
button{font-family:"Press Start 2P","Courier New",monospace;font-size:9px;cursor:pointer;border:0;background:var(--gold);color:var(--um);padding:11px 10px;touch-action:manipulation}
button:disabled{opacity:.4;cursor:default}
button:focus-visible{outline:2px solid var(--cream);outline-offset:2px}
.tray{display:flex;gap:4px;justify-content:center;flex-wrap:wrap;margin:14px 0 4px}
.tray span{width:26px;height:30px;display:flex;align-items:center;justify-content:center;font:12px "Press Start 2P",monospace;background:var(--mid);color:#33427A;border:2px solid #7A3B1E}
.tray span.on{background:var(--gold);color:var(--um);border-color:var(--gold)}
.hint{text-align:center;font-size:12px;font-style:italic;margin:0 0 10px;color:var(--cream)}
.codex{background:var(--mid);border:2px solid #7A3B1E;padding:12px}
.codex h2{margin:0 0 6px;font-size:11px;font-weight:400;color:var(--gold);line-height:1.5}
.codex .ci{font-size:13px;font-style:italic;color:var(--terra);margin-bottom:10px;min-height:1em}
.codex .k{font-size:7px;color:var(--teal);margin:10px 0 6px}
.codex p{margin:0;font-size:15px;line-height:1.5}
.cnt{font-size:7px;color:var(--gold);margin-top:14px}
.chips{display:flex;flex-wrap:wrap;gap:6px;margin-top:8px;max-height:120px;overflow-y:auto}
.chips button{font-size:7px;padding:7px 8px;background:var(--teal);color:var(--cream)}
.ctl{display:grid;grid-template-columns:repeat(3,1fr);gap:6px;margin-top:12px}
.ctl button{background:var(--terra);color:var(--cream)}
.pad{display:grid;grid-template-columns:repeat(5,1fr);gap:6px;margin-top:8px}
.pad button{font-size:16px;padding:12px 0;background:#3A2218;color:var(--gold)}
.pad .h{background:var(--red);color:var(--cream)}
.motto{margin:14px 0 0;text-align:center;font-size:8px;line-height:1.8;color:var(--gold)}
.mark{position:absolute;right:9px;bottom:9px;width:18px;height:18px;background:var(--gold);color:var(--um);font:9px "Press Start 2P",monospace;display:flex;align-items:center;justify-content:center}
@media (max-width:420px){.side{width:80px}.side canvas{width:80px}.val{font-size:10px}.tray span{width:22px;height:26px;font-size:10px}}
</style>
</head>
<body>
<main class="card">
 <h1 class="px">ODEN</h1>
 <p class="sub px">OWN DEN</p>
 <div class="row">
  <div class="wellwrap">
   <canvas id="b" width="300" height="600" aria-label="Game board"></canvas>
   <div class="overlay" id="ov"><p id="msg">Every brick is a letter. Spell the word to unlock what it means and how to use it.</p><button id="go">START</button></div>
  </div>
  <div class="side">
   <div><span class="lab px">SCORE</span><span class="val px" id="sc">0</span></div>
   <div><span class="lab px">LEVEL</span><span class="val px" id="lv">1</span></div>
   <div><span class="lab px">DEN SHIELD</span><span class="val px" id="sp">100%</span><div class="bar" id="bar"><i id="bi"></i></div></div>
   <div><span class="lab px">NEXT PIECE</span><canvas id="n" width="120" height="120" aria-label="Next piece"></canvas></div>
  </div>
 </div>
 <div class="tray" id="tray" aria-label="Word being spelled"></div>
 <p class="hint">Each brick adds the next letter of the word.</p>
 <div class="codex" aria-live="polite">
  <h2 class="px" id="cn">DEN CODEX</h2>
  <div class="ci" id="ci"></div>
  <div class="k px">MEANING</div>
  <p id="cd">Finish a word to unlock its meaning here.</p>
  <div class="k px">IN REAL LIFE</div>
  <p id="cu">Each word also shows how to use it in daily life.</p>
  <div class="cnt px" id="cnt"></div>
  <div class="chips" id="ch"></div>
 </div>
 <div class="ctl"><button id="un">UNDO</button><button id="rs">RESTART</button><button id="ps">PAUSE</button></div>
 <div class="pad">
  <button data-a="l" aria-label="Move left">◀</button>
  <button data-a="r" aria-label="Move right">▶</button>
  <button data-a="rot" aria-label="Rotate">⟳</button>
  <button data-a="d" aria-label="Soft drop">▼</button>
  <button data-a="h" class="h" aria-label="Hard drop">⤓</button>
 </div>
 <p class="motto px">OWN YOUR DEN.<br>PROTECT WHAT MATTERS.</p>
 <div class="mark">P</div>
</main>
<script>
(function(){
var C=10,R=20,S=30;
/* Each term: [WORD (one word, letters only), industry, meaning, real-life use] */
var T=[
["CONSENT","General","Free, specific, informed, unconditional and unambiguous agreement, given by a clear affirmative act, to the use of your personal data for a stated purpose.","When an app asks for your contacts, tap Allow only if you accept why it wants them. You can withdraw consent later in Settings."],
["PRINCIPAL","DPDP Act","The Data Principal is the individual the personal data is about. For a child or a person with a disability, the parent or lawful guardian acts for them.","You are the Data Principal whenever a bank, school or app holds your details, and you can use your rights as one."],
["FIDUCIARY","DPDP Act","The Data Fiduciary decides why and how personal data is processed and is legally responsible for protecting it, even when others do the work.","A hospital, e-commerce site or employer collecting your data is the fiduciary. Send complaints and requests to it first."],
["PROCESSOR","DPDP Act","A Data Processor handles personal data on behalf of a fiduciary under a contract. The fiduciary stays answerable for the processor’s work.","A firm using a cloud payroll vendor should have a contract binding the vendor to security and deletion duties."],
["PURPOSE","Principle","Personal data may be used only for the purpose stated when it was collected. A new purpose needs fresh notice and consent unless the law allows it.","A pharmacy that takes your number for delivery updates should not use it for marketing without asking you."],
["MINIMISE","Principle","Collect only the data actually needed for the stated purpose, and no more.","A gym sign-up form needs your name and contact details, not your religion. Question any field that looks unnecessary."],
["RETENTION","Principle","Data should be erased once its purpose is served or consent is withdrawn, unless a law requires it to be kept.","A recruiter should delete unsuccessful CVs after the hiring cycle. Ask any firm how long it keeps your data."],
["ACCESS","DPDP Act","A Data Principal can ask a fiduciary for a summary of the personal data it processes and the other parties it has shared it with.","Write to a company’s data contact and ask what it holds on you and who has received it."],
["CORRECTION","DPDP Act","The right to have inaccurate or incomplete personal data corrected, completed or updated.","If your insurer has misspelt your name or date of birth, ask in writing for a fix before a claim is rejected."],
["ERASURE","DPDP Act","The right to ask for personal data to be erased when it is no longer needed for the purpose it was collected for, unless the law requires it to be kept.","After closing a food delivery account, ask the platform to delete your profile and saved addresses."],
["NOMINATION","DPDP Act","The right to nominate another person to exercise your data rights if you die or become unable to act.","Where a wallet or health app offers it, name a trusted family member as your nominee."],
["GRIEVANCE","DPDP Act","The right to have complaints about your data answered by the fiduciary. A complaint to the Data Protection Board generally comes only after that.","If a lender shares your details without permission, write to its grievance officer and keep the reference number."],
["PORTABILITY","GDPR","A GDPR right to receive your data in a structured, machine-readable format and move it to another service. India’s DPDP Act has no such right.","Switching fitness or banking apps in the EU, you can ask for your history as a file."],
["LEGITIMATE","DPDP Act","The Act lists legitimate uses where consent is not needed, such as voluntarily shared data, medical emergencies, certain State functions and employment purposes.","An employer may process staff data needed for payroll and attendance without fresh consent each time."],
["SIGNIFICANT","DPDP Act","The Government can notify a Significant Data Fiduciary by volume and sensitivity of data. It must appoint an India-based data protection officer and an independent auditor, and run impact assessments.","Large platforms and payment companies face stricter duties than a small shop with a customer list."],
["ASSESSMENT","Compliance","A Data Protection Impact Assessment identifies privacy risks before a project starts and records how they will be reduced.","Before introducing face-scan attendance, a company should weigh the risks, the alternatives and how long images are kept."],
["SAFEGUARD","DPDP Act","The duty to protect personal data with reasonable security measures such as encryption, access controls and backups.","Turn on two-factor login wherever it is offered. A firm that fails to keep reasonable safeguards can be penalised."],
["BREACH","DPDP Act","A personal data breach is unauthorised processing, loss or disclosure of personal data. The fiduciary must inform the Board and each affected person.","If an airline emails you about a leak, change your password, watch for fraud and keep the notice."],
["ENCRYPT","Security","Converting data into unreadable form with a key, so only authorised holders can read it, whether stored or in transit.","Look for the padlock on websites and keep device encryption on, so a lost phone does not expose your files."],
["ANONYMISE","Security","Irreversibly removing identifiers so data cannot be traced to a person. Truly anonymous data falls outside most privacy laws.","A hospital sharing statistics for research should remove names and IDs and test whether people could still be re-identified."],
["PSEUDONYMISE","Security","Replacing identifiers with codes while the key is held separately. The data is still personal data under the GDPR.","A clinical trial tracks participants by code numbers, while the key linking codes to names stays locked away."],
["PROFILING","Marketing","Automated analysis of personal data to evaluate or predict a person’s behaviour, interests, health or finances.","A lending app that scores you from phone data is profiling you. Ask what data it uses and how to contest a rejection."],
["CHILD","DPDP Act","Anyone under 18. Fiduciaries need verifiable parental consent and must not track children, monitor their behaviour or target advertising at them.","An education app should have a parent verify consent before a student’s profile is created."],
["TRANSFER","DPDP Act","Personal data may be sent outside India, except to countries the Government restricts by notification.","An Indian software firm storing user data on overseas servers must check that the destination country is not restricted."],
["LOCALISATION","Finance","A rule that certain data must be stored within the country. The RBI requires payment system data to be stored only in India.","Global card networks keep Indian transaction data in local storage because of this directive."],
["SOVEREIGNTY","Constitutional","The principle that data is subject to the laws of the country where it is stored or collected.","A government contract may require a cloud provider to host data in India so that Indian law and courts apply."],
["ADEQUACY","GDPR","An EU decision that a non-EU country protects data to GDPR standards, allowing data to flow freely.","Where no adequacy decision exists, a firm moving EU data relies on standard contractual clauses and similar safeguards."],
["CONTROLLER","GDPR","The GDPR’s term for the party that decides the purposes and means of processing. It is the counterpart of the Data Fiduciary.","An Indian start-up serving EU customers is a controller and must honour their GDPR requests."],
["PUTTASWAMY","Constitutional","The 2017 Supreme Court judgment holding privacy a fundamental right under Article 21. Any intrusion must satisfy legality, necessity and proportionality.","Cite it when arguing against excessive surveillance or data collection by the State."],
["AADHAAR","Government","The 12-digit biometric-based identity number. After the 2018 Supreme Court ruling, private companies generally cannot make it compulsory.","Where a masked copy is accepted, share that, and write the purpose and date on any photocopy you hand over."],
["DIGILOCKER","Government","A government platform for storing and sharing digitally issued documents, which many agencies accept as valid.","Share your licence or marksheet from it instead of handing over photocopies that can be misused."],
["KYC","Banking","Know Your Customer rules require banks and other regulated entities to verify identity. Records are kept for five years after the relationship ends.","Give KYC documents only to regulated entities, and ask how your copies are stored."],
["AGGREGATOR","Finance","An RBI-regulated Account Aggregator relays your financial data between institutions only with your consent.","When applying for a loan, share bank statements through an aggregator app and revoke access once the loan is approved."],
["TOKENISATION","Finance","Replacing a card number with a unique token, so the merchant does not store the actual number. The RBI requires this for saved cards.","When a shopping app saves your card, it keeps a token, so a breach there does not reveal your card number."],
["BUREAU","Finance","Credit information companies hold your credit history and may share your report with lenders who have your consent.","Check your credit report each year for errors and dispute them in writing."],
["UNDERWRITING","Insurance","Insurers assess risk using the health, financial and lifestyle data you provide.","Answer proposal forms truthfully, since concealment can sink a claim, and ask how your medical data is shared."],
["TELEMATICS","Insurance","Data from vehicle devices, such as speed, braking and location, used to price motor cover.","Before choosing a pay-as-you-drive policy, ask what trip data is collected, who sees it and how long it is kept."],
["HIPAA","Healthcare","The US law protecting identifiable health information held by healthcare providers, insurers and their business associates.","An Indian outsourcing firm processing US patient records must sign a business associate agreement and follow strict security rules."],
["SENSITIVE","Healthcare","The 2011 IT rules treat passwords, financial details, health data and biometrics as sensitive personal data needing stricter handling. The DPDP Act sets one standard for all personal data.","Share health or financial data only with services that explain how it is secured."],
["BIOMETRIC","Employment","Fingerprint, face and iris data that uniquely identifies a person and cannot be changed if leaked.","If an employer wants face or fingerprint attendance, ask about the purpose, storage and a non-biometric alternative."],
["COOKIES","E-commerce","Small files that recognise your device. EU rules require consent for non-essential cookies. In India, DPDP consent rules apply when cookies identify a person.","On a cookie banner, choose Reject all or Manage, and clear cookies regularly."],
["DARKPATTERN","E-commerce","Deceptive design that pushes users into choices, such as false urgency or hidden charges. India’s 2023 guidelines prohibit specified dark patterns.","If a site makes cancelling harder than subscribing, screenshot it and complain to the National Consumer Helpline."],
["SPAM","Telecom","Unsolicited commercial calls and messages. TRAI’s rules let you register preferences and report violations.","Set your Do Not Disturb preference with your operator and report spam through the operator or the TRAI DND app."],
["PHISHING","Banking","A scam where fraudsters impersonate trusted entities to steal OTPs, passwords or card details.","Banks never ask for your OTP or PIN. If you are cheated, call 1930 or report at cybercrime.gov.in."],
["DEEPFAKE","Media","AI-generated or altered audio and video that falsely shows a real person. Remedies draw on impersonation law, IT rules and personality rights.","Report a fake video of yourself to the platform’s grievance officer, save evidence and consider a police complaint."],
["INTERMEDIARY","Social media","A platform hosting user content. It keeps legal protection only by following due diligence under the IT Act and IT Rules, including a grievance officer.","To remove a harmful post, complain to the platform’s grievance officer and escalate if there is no response."],
["TAKEDOWN","Social media","A request to remove unlawful or private content from a platform.","Send the exact link, the reason and proof of identity, and keep a record of the date."],
["MONITORING","Employment","Employer oversight of email, devices or location. It should be disclosed in a policy and be proportionate to a legitimate aim.","Read your employer’s acceptable-use policy and keep personal chats off work devices."],
["PROCTORING","Education","Software that watches students during online exams through camera, screen or audio capture.","Ask the institution what is recorded, who can view it and when the recordings are deleted."],
["GEOLOCATION","Mobility","Data showing where a device is. It can reveal your home, workplace and habits.","On ride and delivery apps, set location access to While using the app rather than Always."],
["CCTV","Real estate","Camera surveillance in societies, offices and shops. It should be proportionate, sign

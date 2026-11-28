<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#10243a">
<title>Hotel Communication Intelligence | Three-Portal System</title>
<style>
:root{--navy:#10243a;--navy2:#1a3a52;--teal:#159b8b;--teal2:#dff6f1;--gold:#e6b45c;--ink:#192d3c;--muted:#6b7d89;--bg:#f2f6f8;--card:#fff;--line:#e2eaee;--red:#c94f55;--blue:#547fbd;--green:#20815e;--shadow:0 10px 28px rgba(16,36,58,.07);--radius:16px}
*{box-sizing:border-box}html{scroll-behavior:smooth}body{margin:0;background:var(--bg);font-family:Inter,Segoe UI,Arial,sans-serif;color:var(--ink)}button,input,select,textarea{font:inherit}button{cursor:pointer}button:disabled{opacity:.5;cursor:not-allowed}
.hero{color:#fff;padding:25px max(5vw,22px) 30px;background:linear-gradient(110deg,rgba(8,26,43,.98),rgba(14,48,65,.88)),url('https://images.unsplash.com/photo-1566073771259-6a8506099945?auto=format&fit=crop&w=1800&q=80') center/cover;min-height:230px}.topline{display:flex;justify-content:space-between;align-items:center;gap:16px}.brand{font-size:11px;letter-spacing:2px;text-transform:uppercase;color:#b9d4df;font-weight:900}.team{font-size:11px;border:1px solid #ffffff55;border-radius:30px;padding:8px 13px;color:#eaf5f7}.hero h1{font-size:clamp(29px,4vw,45px);line-height:1.05;margin:31px 0 10px;max-width:850px}.hero p{max-width:780px;color:#d2e2e8;line-height:1.55;font-size:14px;margin:0}.hero-meta{display:flex;gap:8px;flex-wrap:wrap;margin-top:18px}.pill{background:#ffffff18;border:1px solid #ffffff38;border-radius:30px;padding:7px 11px;font-size:11px;color:#eaf5f7}
.shell{max-width:1460px;margin:auto;padding:22px 26px 50px}.notice{background:#fff8e9;border:1px solid #f0dfb9;color:#725824;border-radius:12px;padding:13px 15px;font-size:12px;line-height:1.55;margin-bottom:17px}.notice strong{color:#624713}.rolebar{display:flex;gap:9px;align-items:center;flex-wrap:wrap;margin-bottom:20px}.role-tab{border:1px solid var(--line);background:#fff;color:#4d6270;border-radius:11px;padding:12px 17px;font-size:13px;font-weight:800;box-shadow:0 3px 12px rgba(10,30,45,.03)}.role-tab.active{background:var(--navy);border-color:var(--navy);color:#fff}.role-help{margin-left:auto;color:var(--muted);font-size:11px}
.view{display:none}.view.active{display:block}.section-head{display:flex;justify-content:space-between;align-items:end;gap:15px;margin:7px 0 17px}.eyebrow{font-size:10px;text-transform:uppercase;letter-spacing:1.8px;color:var(--teal);font-weight:900}.section-head h2{font-size:25px;color:var(--navy);margin:5px 0}.section-head p,.sub{color:var(--muted);font-size:12px;line-height:1.55;margin:0}.grid{display:grid;gap:15px}.two{grid-template-columns:repeat(2,minmax(0,1fr))}.three{grid-template-columns:repeat(3,minmax(0,1fr))}.four{grid-template-columns:repeat(4,minmax(0,1fr))}.card{background:var(--card);border:1px solid var(--line);border-radius:var(--radius);padding:18px;box-shadow:var(--shadow);min-width:0}.card h3{color:var(--navy);font-size:15px;margin:0 0 6px}.desc{color:var(--muted);font-size:11px;line-height:1.5;margin:0 0 14px}.kpi{position:relative;overflow:hidden}.kpi:after{content:"";position:absolute;width:75px;height:75px;border-radius:50%;background:var(--teal2);right:-26px;top:-26px}.kpi-label{font-size:11px;color:var(--muted);font-weight:800}.kpi-value{font-size:30px;font-weight:900;color:var(--navy);margin:9px 0 3px;font-variant-numeric:tabular-nums}.kpi-foot{font-size:10px;color:var(--muted)}.kpi-icon{position:absolute;right:15px;top:14px;font-size:17px;color:var(--teal);z-index:1}
.form-grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:11px}.field{display:flex;flex-direction:column;gap:6px;min-width:0}.field.full{grid-column:1/-1}.field label{font-size:10px;font-weight:900;color:#536876}.field input,.field select,.field textarea,.search,.table-select{width:100%;border:1px solid #d9e3e8;border-radius:9px;padding:10px 11px;background:#fbfcfd;color:var(--ink);font-size:12px;outline:none}.field textarea{resize:vertical;min-height:78px;line-height:1.5}.field input:focus,.field select:focus,.field textarea:focus,.search:focus{border-color:var(--teal);box-shadow:0 0 0 3px #159b8b18}.hint{color:var(--muted);font-size:10px;line-height:1.45}.btn{border:0;border-radius:9px;padding:10px 14px;font-size:11px;font-weight:900;background:var(--teal);color:#fff}.btn:hover{filter:brightness(.96)}.btn.dark{background:var(--navy)}.btn.secondary{background:#eaf1f4;color:var(--navy)}.btn.gold{background:#e8b65d;color:#493717}.btn.danger{background:#fae9e9;color:#a83d42}.btn.small{padding:7px 10px;font-size:10px}.actions{display:flex;gap:8px;flex-wrap:wrap;align-items:center;margin-top:13px}.output{background:#f1faf7;border:1px solid #d6eee6;border-radius:11px;padding:13px;margin-top:12px;font-size:12px;line-height:1.55}.output strong{color:#087d70}.output:empty{display:none}.hidden{display:none!important}
.lookup-result{margin-top:12px}.status{display:inline-flex;align-items:center;white-space:nowrap;border-radius:30px;padding:5px 9px;font-size:9px;font-weight:900;letter-spacing:.2px}.s-new,.s-pending,.s-pending-review{background:#fff2d9;color:#936315}.s-urgent,.s-critical,.s-overdue{background:#fde8e8;color:#ab373d}.s-progress,.s-contacting-guest,.s-acknowledged{background:#e5f0fb;color:#315f91}.s-resolved,.s-done,.s-confirmed,.s-closed{background:#e1f5eb;color:#176c4b}.s-cancelled,.s-modification-needed{background:#f0eafa;color:#69419a}.s-normal,.s-low{background:#eef2f4;color:#5b6c77}
.table-wrap{width:100%;overflow:auto;border:1px solid var(--line);border-radius:11px}table{width:100%;border-collapse:collapse;min-width:720px;font-size:11px;background:#fff}th{text-align:left;color:#71828d;background:#f7f9fa;font-size:9px;text-transform:uppercase;letter-spacing:.6px;padding:11px 10px;white-space:nowrap}td{padding:10px;border-top:1px solid var(--line);color:#344958;vertical-align:top;line-height:1.45}td .muted{display:block;color:var(--muted);font-size:10px;margin-top:3px}td .table-select{min-width:130px;padding:7px;font-size:10px}.table-actions{display:flex;gap:6px;align-items:center}.empty{padding:22px;text-align:center;color:var(--muted);font-size:11px}.toolbar{display:flex;gap:8px;align-items:center;flex-wrap:wrap}.toolbar .search{max-width:260px}.list{display:grid;gap:9px}.list-item{border:1px solid var(--line);border-radius:11px;padding:12px;background:#fff}.list-item-top{display:flex;justify-content:space-between;gap:10px;align-items:center}.list-item p{font-size:11px;line-height:1.45;margin:7px 0;color:#4b606e}.list-item small{font-size:9px;color:var(--muted)}.bar-row{display:grid;grid-template-columns:125px 1fr 42px;gap:9px;align-items:center;margin:12px 0;font-size:10px}.track{height:8px;background:#edf1f3;border-radius:20px;overflow:hidden}.fill{height:100%;background:linear-gradient(90deg,var(--teal),#75d4c5);border-radius:20px}.fill.warn{background:linear-gradient(90deg,#dba24b,#f1d18d)}.fill.bad{background:linear-gradient(90deg,#d45c61,#efa2a2)}.divider{height:1px;background:var(--line);margin:15px 0}.callout{border-radius:13px;background:var(--navy);padding:17px;color:#fff}.callout h3{color:#fff}.callout p{color:#c9d8e0;font-size:11px;line-height:1.55;margin:7px 0 0}.callout .big{font-size:24px;font-weight:900;color:#8de0d3}.gate{max-width:480px;margin:25px auto}.gate .lock{font-size:25px;background:var(--teal2);color:var(--teal);width:52px;height:52px;border-radius:15px;display:grid;place-items:center;margin-bottom:14px}.gate-note{font-size:10px;line-height:1.5;color:#8a6b30;background:#fff8e9;border:1px solid #f0dfb9;border-radius:9px;padding:10px;margin-top:12px}.session-strip{display:flex;justify-content:space-between;align-items:center;gap:10px;flex-wrap:wrap;background:#eaf4f5;border-radius:11px;padding:10px 13px;margin-bottom:15px;font-size:11px;color:#385565}.toolbar-label{font-size:10px;color:var(--muted);font-weight:800}.footer{text-align:center;color:#87959e;font-size:10px;padding:24px 8px}.toast{position:fixed;right:22px;bottom:20px;z-index:20;padding:12px 16px;border-radius:10px;background:var(--navy);color:white;font-size:11px;box-shadow:var(--shadow);opacity:0;transform:translateY(8px);transition:.2s;pointer-events:none}.toast.show{opacity:1;transform:translateY(0)}.manager-subnav{display:flex;gap:7px;flex-wrap:wrap;margin-bottom:15px}.manager-subnav button{border:1px solid var(--line);border-radius:8px;padding:8px 11px;background:white;color:#536574;font-size:10px;font-weight:800}.manager-subnav button.active{background:var(--navy);color:#fff}.manager-panel{display:none}.manager-panel.active{display:block}.checkline{display:flex;align-items:center;gap:8px;font-size:11px;color:#566b77}.checkline input{accent-color:var(--teal)}
@media(max-width:1000px){.four{grid-template-columns:repeat(2,minmax(0,1fr))}.three{grid-template-columns:1fr 1fr}.two{grid-template-columns:1fr}.role-help{width:100%;margin:2px 0 0}}
@media(max-width:650px){.shell{padding:16px 12px 35px}.hero{padding:22px 17px 25px}.hero h1{margin-top:27px}.team{display:none}.role-tab{flex:1;padding:11px 9px;font-size:11px}.three,.four{grid-template-columns:1fr 1fr}.card{padding:14px}.form-grid{grid-template-columns:1fr}.field.full{grid-column:auto}.section-head{display:block}.section-head h2{font-size:22px}.bar-row{grid-template-columns:96px 1fr 35px}.toolbar .search{max-width:none;width:100%}.toolbar{width:100%}}
@media(max-width:390px){.three,.four{grid-template-columns:1fr}.hero h1{font-size:28px}}

.qr-hub{margin:0 0 18px}.qr-layout{display:grid;grid-template-columns:minmax(220px,.8fr) minmax(0,2fr);gap:15px;align-items:start}.qr-builder{background:#f7fafb;border:1px solid var(--line);border-radius:12px;padding:14px}.qr-grid{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:10px}.qr-code-card{border:1px solid var(--line);border-radius:12px;padding:12px;text-align:center;background:#fff;min-width:0}.qr-code-card h4{font-size:12px;color:var(--navy);margin:9px 0 4px}.qr-code-card p{font-size:10px;color:var(--muted);line-height:1.4;margin:0 0 8px;min-height:28px}.qr-image-wrap{width:100%;max-width:190px;aspect-ratio:1/1;margin:0 auto;background:#f4f7f8;border:1px dashed #ccd9df;border-radius:9px;display:grid;place-items:center;overflow:hidden}.qr-image-wrap img{width:100%;height:100%;object-fit:contain;background:#fff}.qr-placeholder{font-size:10px;color:#7b8d97;padding:14px}.qr-open{display:inline-block;font-size:10px;font-weight:800;color:#087d70;text-decoration:none;margin-top:7px}.qr-open:hover{text-decoration:underline}.qr-hint{font-size:10px;color:var(--muted);line-height:1.5;margin:9px 0 0}.qr-state{font-size:10px;line-height:1.45;margin-top:9px;color:#8b6421}.qr-state.ok{color:#18734f}.qr-hub .section-head{align-items:center}.qr-hub .section-head h2{font-size:19px;margin:4px 0}.qr-hub .section-head p{font-size:11px}.qr-print-title{display:none}
@media(max-width:900px){.qr-layout{grid-template-columns:1fr}.qr-grid{grid-template-columns:repeat(3,minmax(0,1fr))}}
@media(max-width:560px){.qr-grid{grid-template-columns:1fr}.qr-code-card{display:grid;grid-template-columns:110px 1fr;column-gap:12px;text-align:left;align-items:center}.qr-image-wrap{grid-row:1/4;max-width:110px}.qr-code-card h4{margin:0 0 4px}.qr-code-card p{min-height:0;margin:0}.qr-open{margin-top:4px}}
@media print{body *{visibility:hidden!important}#qrAccessHub,#qrAccessHub *{visibility:visible!important}#qrAccessHub{position:absolute!important;left:0!important;top:0!important;width:100%!important;box-shadow:none!important;border:0!important;margin:0!important;padding:0!important}#qrAccessHub .qr-builder,#qrAccessHub .no-print{display:none!important}#qrAccessHub .qr-print-title{display:block!important;margin:0 0 14px!important;color:#10243a!important}#qrAccessHub .qr-layout{display:block!important}#qrAccessHub .qr-grid{grid-template-columns:repeat(3,1fr)!important}#qrAccessHub .qr-code-card{display:block!important;text-align:center!important;break-inside:avoid!important}#qrAccessHub .qr-image-wrap{max-width:210px!important}#qrAccessHub .qr-open{display:none!important}}

</style>
</head>
<body>
<header class="hero">
 <div class="topline"><div class="brand">Hospitality · Communication Intelligence</div><div class="team">TEAM 5 · HOTEL INDUSTRY</div></div>
 <h1>Hotel Communication<br>Intelligence System</h1>
 <p>A role-based hotel operations interface connecting guest requests, staff coordination and management decisions through one shared record system.</p>
 <div class="hero-meta"><span class="pill">Customer portal</span><span class="pill">Staff operations</span><span class="pill">Restricted management console</span><span class="pill">Live record updates · Exportable data</span></div>
</header>
<main class="shell">
 <div class="notice"><strong>Prototype &amp; data note:</strong> This standalone file saves records in the browser where it is opened. Customer, staff and management screens use the same records; changes refresh the other open tabs in the same browser where browser storage and BroadcastChannel are available. For true multi-device, hotel-wide real-time access and secure logins, connect this interface to a hosted database and server-side authentication. The management PIN is a basic local access gate, not production-grade authentication. Do not enter real payment-card details or highly sensitive guest information.</div>
 <nav class="rolebar" aria-label="Choose interface">
  <button class="role-tab active" data-view="customerView">01 · Customer</button>
  <button class="role-tab" data-view="staffView">02 · Staff</button>
  <button class="role-tab" data-view="managementView">03 · Management</button>
  <span class="role-help" id="storageStatus">Checking local record storage…</span>
 </nav>

 <section class="card qr-hub" id="qrAccessHub" aria-labelledby="qrAccessHeading">
  <div class="section-head">
   <div><div class="eyebrow">Quick access by scan</div><h2 id="qrAccessHeading">Portal QR codes</h2><p>Generate separate scan codes for guests, employees and senior management.</p></div>
   <button type="button" class="btn secondary small no-print" id="printQrCards" disabled>Print QR cards</button>
  </div>
  <h3 class="qr-print-title">Hotel Communication Intelligence · Portal Access</h3>
  <div class="qr-layout">
   <div class="qr-builder no-print">
    <div class="field"><label for="qrBaseUrl">Hosted dashboard link</label><input id="qrBaseUrl" type="url" placeholder="https://your-hotel-dashboard.example"></div>
    <p class="qr-hint">Paste the URL where this HTML dashboard is hosted, then generate the codes. You can also use a reachable local-network address (for example, http://192.168.1.10:8080) when all devices are on the same Wi-Fi.</p>
    <div class="actions"><button type="button" class="btn" id="generatePortalQrs">Generate QR codes</button><button type="button" class="btn secondary" id="useCurrentPageUrl">Use current page URL</button></div>
    <p class="qr-state" id="qrState" role="status">A file:// address is only available on this computer. Host the file or run it on a network-accessible web server before creating scan codes.</p>
    <p class="qr-hint">The QR image service receives only the portal URL you enter. Do not put passwords, private tokens or guest details in that URL.</p>
   </div>
   <div class="qr-grid" id="portalQrCards">
    <article class="qr-code-card" id="qrCustomerCard"><div class="qr-image-wrap"><span class="qr-placeholder" id="qrCustomerPlaceholder">QR not generated yet</span><img id="qrCustomerImg" class="hidden" alt="Customer portal QR code"></div><h4>Customer portal</h4><p>Guest requests, feedback and booking enquiries</p><a class="qr-open hidden" id="qrCustomerLink" target="_blank" rel="noopener">Open customer portal ↗</a></article>
    <article class="qr-code-card" id="qrStaffCard"><div class="qr-image-wrap"><span class="qr-placeholder" id="qrStaffPlaceholder">QR not generated yet</span><img id="qrStaffImg" class="hidden" alt="Staff portal QR code"></div><h4>Staff portal</h4><p>Guest cases, department tasks and handovers</p><a class="qr-open hidden" id="qrStaffLink" target="_blank" rel="noopener">Open staff portal ↗</a></article>
    <article class="qr-code-card" id="qrManagementCard"><div class="qr-image-wrap"><span class="qr-placeholder" id="qrManagementPlaceholder">QR not generated yet</span><img id="qrManagementImg" class="hidden" alt="Management portal QR code"></div><h4>Management portal</h4><p>Restricted manager sign-in and operations console</p><a class="qr-open hidden" id="qrManagementLink" target="_blank" rel="noopener">Open management portal ↗</a></article>
   </div>
  </div>
 </section>

 <!-- CUSTOMER PORTAL -->
 <section class="view active" id="customerView">
  <div class="section-head"><div><div class="eyebrow">Guest-facing portal</div><h2>Welcome. How may we assist you?</h2><p>Submit a service issue, share feedback or send a reservation request. Every submission receives a reference number for tracking.</p></div></div>
  <div class="grid two">
   <div class="card">
    <h3>Raise a complaint or service request</h3><p class="desc">Use this form for room issues, service requests, suggestions or feedback during your stay.</p>
    <form id="customerCaseForm" class="form-grid">
     <div class="field"><label for="guestName">Guest name *</label><input id="guestName" maxlength="70" placeholder="Your name" required></div>
     <div class="field"><label for="guestRoom">Room number / booking reference</label><input id="guestRoom" maxlength="30" placeholder="e.g. 412 or booking reference"></div>
     <div class="field"><label for="guestContact">Contact number or email (optional)</label><input id="guestContact" maxlength="100" placeholder="Only if a reply is needed"></div>
     <div class="field"><label for="guestChannel">How are you contacting us?</label><select id="guestChannel"><option>Guest web portal</option><option>QR code</option><option>Front desk assisted</option></select></div>
     <div class="field"><label for="guestCaseType">Request type *</label><select id="guestCaseType" required><option>Complaint</option><option>Service request</option><option>Feedback</option><option>Suggestion</option></select></div>
     <div class="field"><label for="guestCategory">Category *</label><select id="guestCategory" required><option>Room cleanliness</option><option>Air conditioning / temperature</option><option>Wi-Fi / connectivity</option><option>Food / restaurant</option><option>Room service</option><option>Billing query</option><option>Noise disturbance</option><option>Maintenance / plumbing</option><option>Room amenities</option><option>Safety / security</option><option>Staff assistance</option><option>Other</option></select></div>
     <div class="field full"><label for="guestMessage">How can we help? *</label><textarea id="guestMessage" maxlength="1200" placeholder="Describe the issue or request. Please do not include payment-card details." required></textarea><span class="hint">Urgent safety-related requests are automatically highlighted for staff attention. In an immediate emergency, contact hotel staff directly.</span></div>
     <div class="field full"><button class="btn" type="submit">Submit request &amp; get reference</button></div>
    </form>
    <div class="output" id="customerCaseOutput" aria-live="polite"></div>
   </div>
   <div class="card">
    <h3>Reservation enquiry or change request</h3><p class="desc">Send a new booking enquiry, modification request or cancellation request. This is a request—not a confirmed reservation—until the hotel verifies it.</p>
    <form id="customerBookingForm" class="form-grid">
     <div class="field"><label for="bookGuest">Guest name *</label><input id="bookGuest" maxlength="70" required placeholder="Name on reservation"></div>
     <div class="field"><label for="bookContact">Phone or email *</label><input id="bookContact" maxlength="100" required placeholder="Contact for confirmation"></div>
     <div class="field"><label for="bookAction">Request type *</label><select id="bookAction"><option>New reservation</option><option>Modify existing reservation</option><option>Cancellation request</option></select></div>
     <div class="field"><label for="bookExistingRef">Existing booking reference</label><input id="bookExistingRef" maxlength="40" placeholder="Required for changes / cancellation"></div>
     <div class="field"><label for="bookGuests">Number of guests *</label><input id="bookGuests" type="number" min="1" max="20" value="2" required></div>
     <div class="field"><label for="bookRoomType">Preferred room type *</label><select id="bookRoomType"><option>Standard</option><option>Deluxe</option><option>Twin</option><option>Family</option><option>Suite</option><option>Executive</option></select></div>
     <div class="field"><label for="bookCheckIn">Requested check-in *</label><input id="bookCheckIn" type="date" required></div>
     <div class="field"><label for="bookCheckOut">Requested check-out *</label><input id="bookCheckOut" type="date" required></div>
     <div class="field full"><label for="bookNotes">Special requests (optional)</label><textarea id="bookNotes" maxlength="800" placeholder="Arrival time, accessibility needs, meal preference, etc."></textarea></div>
     <div class="field full"><button class="btn dark" type="submit">Send reservation request</button></div>
    </form>
    <div class="output" id="customerBookingOutput" aria-live="polite"></div>
   </div>
  </div>
  <div class="card" style="margin-top:15px">
   <h3>Track a request</h3><p class="desc">Enter the reference number and the name submitted with the request to see its latest status.</p>
   <form id="lookupForm" class="form-grid">
    <div class="field"><label for="lookupRef">Reference number *</label><input id="lookupRef" required placeholder="e.g. HC-20261128-1234"></div>
    <div class="field"><label for="lookupName">Guest name *</label><input id="lookupName" required placeholder="Name used when submitting"></div>
    <div class="field full"><button class="btn secondary" type="submit">Check request status</button></div>
   </form>
   <div class="lookup-result" id="lookupResult" aria-live="polite"></div>
  </div>
 </section>

 <!-- STAFF PORTAL -->
 <section class="view" id="staffView">
  <div class="section-head"><div><div class="eyebrow">Operational workspace</div><h2>Staff service desk</h2><p>Receive guest cases, acknowledge work, coordinate departments and record shift handovers.</p></div></div>
  <div class="session-strip"><div><strong>Current staff session:</strong> <span id="staffSessionLabel">Not set</span></div><div class="toolbar"><button class="btn secondary small" id="editStaffSession">Set staff identity</button><button class="btn secondary small" id="staffLogout">Clear session</button></div></div>
  <div class="card hidden" id="staffSessionEditor" style="margin-bottom:15px">
   <form id="staffSessionForm" class="form-grid"><div class="field"><label for="staffName">Staff name / initials *</label><input id="staffName" maxlength="60" placeholder="e.g. A. Sharma" required></div><div class="field"><label for="staffDepartment">Working department *</label><select id="staffDepartment"><option>Front Desk</option><option>Housekeeping</option><option>Maintenance</option><option>Restaurant</option><option>Room Service</option><option>IT</option><option>Security</option><option>Accounts / Billing</option><option>Management</option></select></div><div class="field full"><button class="btn" type="submit">Save staff session</button></div></form>
   <p class="hint">This identifies actions in the audit log. It is not an authenticated employee account.</p>
  </div>
  <div class="grid four" style="margin-bottom:15px">
   <div class="card kpi"><span class="kpi-icon">✉</span><div class="kpi-label">Unacknowledged cases</div><div class="kpi-value" id="staffNewCases">0</div><div class="kpi-foot">Waiting for a first response</div></div>
   <div class="card kpi"><span class="kpi-icon">↻</span><div class="kpi-label">Cases in progress</div><div class="kpi-value" id="staffProgressCases">0</div><div class="kpi-foot">Currently being handled</div></div>
   <div class="card kpi"><span class="kpi-icon">⚑</span><div class="kpi-label">Urgent cases</div><div class="kpi-value" id="staffUrgentCases">0</div><div class="kpi-foot">High-priority guest issues</div></div>
   <div class="card kpi"><span class="kpi-icon">▣</span><div class="kpi-label">Open work tasks</div><div class="kpi-value" id="staffOpenTasks">0</div><div class="kpi-foot">Pending or underway</div></div>
  </div>
  <div class="card" style="margin-bottom:15px">
   <div class="section-head" style="margin:0 0 12px"><div><h3>Guest cases inbox</h3><p class="desc" style="margin:0">Filter, open and update complaint / service-request records.</p></div><div class="toolbar"><input class="search" id="staffCaseSearch" placeholder="Search name, ID, room or issue"><select class="search" id="staffCaseFilter"><option value="all">All cases</option><option value="open">New / acknowledged / in progress</option><option value="urgent">Urgent / high priority</option><option value="resolved">Resolved / closed</option></select></div></div>
   <div class="table-wrap" id="staffCasesTable"></div>
  </div>
  <div class="grid two">
   <div class="card"><h3>Case details &amp; action</h3><p class="desc">Select a case from the inbox to view it, update ownership and record the next step.</p>
    <div id="staffCaseDetails" class="empty">No case selected. Open a case from the inbox above.</div>
    <div id="staffCaseEditor" class="hidden">
     <div class="form-grid">
      <div class="field"><label for="caseStatusUpdate">Status</label><select id="caseStatusUpdate"><option>New</option><option>Acknowledged</option><option>In progress</option><option>Resolved</option><option>Closed</option></select></div>
      <div class="field"><label for="caseDepartmentUpdate">Assigned department</label><select id="caseDepartmentUpdate"><option>Front Desk</option><option>Housekeeping</option><option>Maintenance</option><option>Restaurant</option><option>Room Service</option><option>IT</option><option>Security</option><option>Accounts / Billing</option><option>Management</option></select></div>
      <div class="field full"><button class="btn" id="saveCaseUpdate" type="button">Save case update</button></div>
      <div class="field full"><label for="caseInternalNote">Internal note / handover (not shown to guest)</label><textarea id="caseInternalNote" maxlength="600" placeholder="Action taken, who was contacted, pending step or shift handover"></textarea><button class="btn secondary" id="saveCaseNote" type="button">Add internal note</button></div>
     </div>
    </div>
   </div>
   <div class="card"><h3>Reservation coordination queue</h3><p class="desc">Review incoming guest reservation requests and flag pre-arrival checks.</p><div id="staffBookingsList" class="list"></div></div>
  </div>
  <div class="grid two" style="margin-top:15px">
   <div class="card"><h3>Department task board</h3><p class="desc">Track the owner, due time, acknowledgement and completion of operational tasks.</p><div id="staffTasksList" class="list"></div></div>
   <div class="card"><h3>Create a department task / handover</h3><p class="desc">Use for a staff-to-staff request that is not already represented by a guest case.</p>
    <form id="staffTaskForm" class="form-grid">
     <div class="field"><label for="taskTo">Assigned department *</label><select id="taskTo"><option>Front Desk</option><option>Housekeeping</option><option>Maintenance</option><option>Restaurant</option><option>Room Service</option><option>IT</option><option>Security</option><option>Accounts / Billing</option><option>Management</option></select></div>
     <div class="field"><label for="taskPriority">Priority *</label><select id="taskPriority"><option>Normal</option><option>High</option><option>Critical</option></select></div>
     <div class="field"><label for="taskArea">Room / location</label><input id="taskArea" maxlength="40" placeholder="Room 302 / Lobby"></div>
     <div class="field"><label for="taskDue">Target completion *</label><select id="taskDue"><option value="15">Within 15 minutes</option><option value="30" selected>Within 30 minutes</option><option value="60">Within 1 hour</option><option value="240">Within 4 hours</option><option value="1440">By end of day</option></select></div>
     <div class="field full"><label for="taskDescription">Task / handover details *</label><textarea id="taskDescription" maxlength="800" required placeholder="Describe the required action and any relevant context"></textarea></div>
     <div class="field full"><button class="btn" type="submit">Create &amp; record task</button></div>
    </form>
   </div>
  </div>
 </section>

 <!-- MANAGEMENT PORTAL -->
 <section class="view" id="managementView">
  <div id="managerGate" class="card gate">
   <div class="lock">▣</div><div class="eyebrow">Restricted management access</div><h2 style="color:var(--navy);margin:5px 0 8px">Management console</h2><p class="sub">For the hotel manager / operations head / authorised senior management team. Staff operational users should use the Staff interface.</p>
   <form id="managerLoginForm" style="margin-top:15px"><div class="field"><label for="managerPin">Manager access PIN</label><input type="password" id="managerPin" inputmode="numeric" required placeholder="Enter manager PIN"></div><div class="actions"><button class="btn dark" type="submit">Unlock management console</button></div></form>
   <p id="managerLoginError" class="hidden" role="alert" style="color:#b43e3e;font-size:11px;font-weight:800;margin:10px 0 0">Incorrect PIN. Please try again.</p>
   <div class="gate-note">Restricted to authorised senior management. Keep your access PIN private. This standalone version stores access settings in this browser; use server-side authentication before production deployment.</div>
  </div>
  <div id="managerApp" class="hidden">
   <div class="section-head"><div><div class="eyebrow">Senior management only</div><h2>Hotel operations command centre</h2><p>Review service performance, intervene in exceptions, verify reservations and maintain the official record.</p></div><div class="actions"><button class="btn secondary small" id="managerLock">Lock console</button></div></div>
   <div class="grid four" style="margin-bottom:15px">
    <div class="card kpi"><span class="kpi-icon">✉</span><div class="kpi-label">Total guest cases</div><div class="kpi-value" id="mTotalCases">0</div><div class="kpi-foot">All complaints, requests and feedback</div></div>
    <div class="card kpi"><span class="kpi-icon">⚑</span><div class="kpi-label">Priority attention</div><div class="kpi-value" id="mPriorityCases">0</div><div class="kpi-foot">Urgent / high cases not closed</div></div>
    <div class="card kpi"><span class="kpi-icon">↻</span><div class="kpi-label">Open staff tasks</div><div class="kpi-value" id="mOpenTasks">0</div><div class="kpi-foot">Pending or in progress</div></div>
    <div class="card kpi"><span class="kpi-icon">▣</span><div class="kpi-label">Bookings to review</div><div class="kpi-value" id="mPendingBookings">0</div><div class="kpi-foot">Awaiting management decision</div></div>
   </div>
   <nav class="manager-subnav"><button class="active" data-mpanel="mOverview">Overview &amp; insights</button><button data-mpanel="mCases">Guest case register</button><button data-mpanel="mBookings">Reservation control</button><button data-mpanel="mTasks">Task register</button><button data-mpanel="mRecords">Data &amp; audit records</button><button data-mpanel="mSettings">Access &amp; settings</button></nav>
   <section class="manager-panel active" id="mOverview">
    <div class="grid two">
     <div class="card"><h3>Live operational indicators</h3><p class="desc">Calculated from the records stored in this browser.</p><div id="managerInsights"></div><div class="divider"></div><div id="categoryBars"></div></div>
     <div class="card"><h3>Management action queue</h3><p class="desc">Items that may need senior-level intervention.</p><div id="managerActionQueue" class="list"></div></div>
    </div>
    <div class="grid three" style="margin-top:15px">
     <div class="callout"><div class="big" id="mResolutionRate">0%</div><h3>Guest case closure</h3><p>Share of recorded guest cases marked resolved or closed.</p></div>
     <div class="callout"><div class="big" id="mTaskRate">0%</div><h3>Task completion</h3><p>Share of recorded department tasks marked done.</p></div>
     <div class="callout"><div class="big" id="mBookingRate">0%</div><h3>Booking verification</h3><p>Share of reservation requests receiving a final management decision.</p></div>
    </div>
   </section>
   <section class="manager-panel" id="mCases">
    <div class="card"><div class="section-head" style="margin:0 0 12px"><div><h3>All guest cases</h3><p class="desc" style="margin:0">Management can review every case and change its priority or assigned department.</p></div><div class="toolbar"><input class="search" id="managerCaseSearch" placeholder="Search cases"></div></div><div id="managerCasesTable"></div></div>
   </section>
   <section class="manager-panel" id="mBookings">
    <div class="card"><div class="section-head" style="margin:0 0 12px"><div><h3>Reservation decision register</h3><p class="desc" style="margin:0">Confirm only after checking actual hotel inventory and payment / rate policy in the hotel’s reservation system.</p></div><div class="toolbar"><input class="search" id="managerBookingSearch" placeholder="Search reservations"></div></div><div id="managerBookingsTable"></div></div>
   </section>
   <section class="manager-panel" id="mTasks">
    <div class="card"><div class="section-head" style="margin:0 0 12px"><div><h3>All department tasks</h3><p class="desc" style="margin:0">Review pending work, due times, ownership and handovers.</p></div><div class="toolbar"><input class="search" id="managerTaskSearch" placeholder="Search tasks"></div></div><div id="managerTasksTable"></div></div>
   </section>
   <section class="manager-panel" id="mRecords">
    <div class="grid two">
     <div class="card"><h3>Export and backup</h3><p class="desc">Download records for Excel analysis, reporting or backup. CSV files open in Excel; JSON retains the complete structured dataset.</p>
      <div class="actions"><button class="btn" id="exportAllJson">Download full JSON backup</button><button class="btn secondary" data-export="cases">Guest cases CSV</button><button class="btn secondary" data-export="bookings">Reservations CSV</button><button class="btn secondary" data-export="tasks">Staff tasks CSV</button><button class="btn secondary" data-export="activity">Audit log CSV</button></div>
      <div class="divider"></div><label class="field"><span class="toolbar-label">Import a previous JSON backup</span><input type="file" id="importJson" accept=".json,application/json"></label><p class="hint">Imported records are merged by reference number; matching records are updated.</p>
      <div class="actions"><button class="btn danger" id="clearBusinessRecords">Clear all operational records</button><button class="btn secondary" id="restoreDemo">Restore demonstration data</button></div>
     </div>
     <div class="card"><h3>Record storage status</h3><p class="desc">Current browser storage and record counts.</p><div id="recordStorageInfo"></div><div class="divider"></div><h3>Audit trail</h3><p class="desc">Who changed what and when. Latest 30 events shown here.</p><div id="activityTable"></div></div>
    </div>
   </section>
   <section class="manager-panel" id="mSettings">
    <div class="grid two">
     <div class="card"><h3>Change management PIN</h3><p class="desc">Update the management access PIN for this browser. Keep it private and share it only with authorised managers.</p>
      <form id="changePinForm" class="form-grid"><div class="field"><label for="newManagerPin">New PIN (4–12 characters)</label><input type="password" id="newManagerPin" minlength="4" maxlength="12" required></div><div class="field"><label for="confirmManagerPin">Confirm new PIN</label><input type="password" id="confirmManagerPin" minlength="4" maxlength="12" required></div><div class="field full"><button class="btn" type="submit">Update access PIN</button></div></form>
     </div>
     <div class="card"><h3>Roles and responsibilities</h3>
      <div class="list-item"><strong>Customer</strong><p>Submits complaints, service requests, feedback and reservation enquiries; checks reference status.</p></div>
      <div class="list-item" style="margin-top:8px"><strong>Staff</strong><p>Acknowledges and processes guest cases, assigns departments, records internal notes and handles tasks / handovers.</p></div>
      <div class="list-item" style="margin-top:8px"><strong>Management</strong><p>Reviews all records, monitors performance, resolves exceptions, decides reservation outcomes, exports and analyses data.</p></div>
     </div>
    </div>
   </section>
  </div>
 </section>
 <div class="footer">TEAM 5 · HOTEL INDUSTRY · SECTION T8 · Academic working prototype · Demo records are fictional · No live hotel PMS or payment gateway is connected</div>
</main>
<div class="toast" id="toast" role="status" aria-live="polite"></div>
<script>
'use strict';
const $ = id => document.getElementById(id);
const STORE_KEY = 'hotel_communication_three_portal_v1';
const DEPARTMENTS = ['Front Desk','Housekeeping','Maintenance','Restaurant','Room Service','IT','Security','Accounts / Billing','Management'];
const CATEGORY_DEPT = {
 'Room cleanliness':'Housekeeping','Air conditioning / temperature':'Maintenance','Wi-Fi / connectivity':'IT','Food / restaurant':'Restaurant','Room service':'Room Service','Billing query':'Accounts / Billing','Noise disturbance':'Front Desk','Maintenance / plumbing':'Maintenance','Room amenities':'Housekeeping','Safety / security':'Security','Staff assistance':'Front Desk','Other':'Front Desk'
};
const CASE_STATUSES = ['New','Acknowledged','In progress','Resolved','Closed'];
const TASK_STATUSES = ['Pending','Acknowledged','In progress','Done'];
const BOOKING_STATUSES = ['Pending review','Contacting guest','Confirmed','Modification needed','Cancelled'];
let D, managerUnlocked = false, selectedCaseId = null, memoryOnly = false, bc = null, currentStaff = {name:'',department:'Front Desk'};
const now = () => new Date().toISOString();
const esc = value => String(value ?? '').replace(/[&<>"']/g, ch => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[ch]));
const fmt = value => value ? new Date(value).toLocaleString([], {dateStyle:'medium',timeStyle:'short'}) : '—';
const dateOnly = value => value ? new Date(value+'T00:00:00').toLocaleDateString() : '—';
const minsBetween = (a,b) => Math.max(0,Math.round((Date.parse(b)-Date.parse(a))/60000));
const pct = (a,b) => b ? Math.round(100*a/b) : 0;
const id = prefix => `${prefix}-${new Date().toISOString().slice(0,10).replaceAll('-','')}-${Math.random().toString(36).slice(2,6).toUpperCase()}`;
const ago = mins => new Date(Date.now()-mins*60000).toISOString();
function defaultData(){
 const c1={id:'HC-DEMO-1001',type:'Complaint',guest:'Sample Guest A',room:'412',contact:'',channel:'QR code',category:'Air conditioning / temperature',department:'Maintenance',priority:'High',message:'The room is not cooling properly. Please arrange an inspection.',status:'In progress',createdAt:ago(48),firstResponseAt:ago(40),resolvedAt:null,internalNotes:[{at:ago(22),by:'Demo Staff · Maintenance',text:'Technician visit assigned; awaiting guest confirmation.'}],demo:true};
 const c2={id:'HC-DEMO-1002',type:'Service request',guest:'Sample Guest B',room:'208',contact:'',channel:'Guest web portal',category:'Room amenities',department:'Housekeeping',priority:'Normal',message:'Please provide two extra towels and drinking water.',status:'New',createdAt:ago(12),firstResponseAt:null,resolvedAt:null,internalNotes:[],demo:true};
 const c3={id:'HC-DEMO-1003',type:'Complaint',guest:'Sample Guest C',room:'330',contact:'',channel:'Front desk assisted',category:'Safety / security',department:'Security',priority:'Critical',message:'The balcony door lock needs immediate checking.',status:'Acknowledged',createdAt:ago(18),firstResponseAt:ago(15),resolvedAt:null,internalNotes:[{at:ago(14),by:'Demo Staff · Security',text:'Security team alerted; inspection in progress.'}],demo:true};
 const b1={id:'BK-DEMO-2001',guest:'Sample Guest D',contact:'demo@example.test',action:'New reservation',existingRef:'',guests:2,roomType:'Deluxe',checkIn:new Date(Date.now()+3*86400000).toISOString().slice(0,10),checkOut:new Date(Date.now()+5*86400000).toISOString().slice(0,10),notes:'Late arrival expected.',status:'Pending review',preArrivalChecked:false,createdAt:ago(35),updatedAt:ago(35),demo:true};
 const b2={id:'BK-DEMO-2002',guest:'Sample Guest E',contact:'',action:'Modify existing reservation',existingRef:'BK-OLD-18',guests:3,roomType:'Family',checkIn:new Date(Date.now()+7*86400000).toISOString().slice(0,10),checkOut:new Date(Date.now()+9*86400000).toISOString().slice(0,10),notes:'Change guest count and room preference.',status:'Contacting guest',preArrivalChecked:true,createdAt:ago(100),updatedAt:ago(60),demo:true};
 const t1={id:'TK-DEMO-3001',sourceCaseId:c1.id,from:'Front Desk',to:'Maintenance',area:'412',priority:'High',description:'Inspect air-conditioning unit in room 412.',status:'In progress',acknowledged:true,createdAt:ago(42),dueAt:ago(-18),completedAt:null,notes:[],demo:true};
 const t2={id:'TK-DEMO-3002',sourceCaseId:c2.id,from:'Front Desk',to:'Housekeeping',area:'208',priority:'Normal',description:'Deliver two towels and drinking water to room 208.',status:'Pending',acknowledged:false,createdAt:ago(10),dueAt:ago(-20),completedAt:null,notes:[],demo:true};
 const t3={id:'TK-DEMO-3003',sourceCaseId:c3.id,from:'Front Desk',to:'Security',area:'330',priority:'Critical',description:'Check balcony door lock and confirm room safety.',status:'Acknowledged',acknowledged:true,createdAt:ago(16),dueAt:ago(-14),completedAt:null,notes:[],demo:true};
 return {cases:[c1,c2,c3],bookings:[b1,b2],tasks:[t1,t2,t3],activity:[{id:id('LOG'),at:now(),actor:'System',role:'System',action:'Demo data loaded',entity:'System',detail:'Fictional sample cases, reservation requests and staff tasks loaded.'}],settings:{managerPin:'1793',pinVersion:2},version:1};
}
function validData(x){return x&&Array.isArray(x.cases)&&Array.isArray(x.bookings)&&Array.isArray(x.tasks)&&Array.isArray(x.activity)}
function readStore(){try{const raw=localStorage.getItem(STORE_KEY);if(raw){const x=JSON.parse(raw);if(validData(x))return x}}catch(e){memoryOnly=true}return null}
function persist(broadcast=true){try{localStorage.setItem(STORE_KEY,JSON.stringify(D));memoryOnly=false}catch(e){memoryOnly=true}updateStorageStatus();if(broadcast&&bc){try{bc.postMessage({type:'refresh',at:Date.now()})}catch(e){}}}
function actor(){return currentStaff.name ? `${currentStaff.name} · ${currentStaff.department}` : 'Staff user'}
function log(action,entity,detail,role='System',who=null){D.activity.unshift({id:id('LOG'),at:now(),actor:who|| (role==='Staff'?actor():role==='Manager'?'Authorised manager':role),role,action,entity,detail:String(detail||'')});D.activity=D.activity.slice(0,500)}
function saveAndRender(){persist();renderAll()}
function toast(message){const el=$('toast');el.textContent=message;el.classList.add('show');clearTimeout(toast.timer);toast.timer=setTimeout(()=>el.classList.remove('show'),2600)}
function badge(label){const key=String(label||'').toLowerCase().replace(/[^a-z]+/g,'-').replace(/^-|-$/g,'');return `<span class="status s-${key}">${esc(label||'—')}</span>`}
function isOpenCase(c){return !['Resolved','Closed'].includes(c.status)}
function isOpenTask(t){return t.status!=='Done'}
function dueText(t){if(t.status==='Done')return `Completed ${fmt(t.completedAt)}`;const late=Date.parse(t.dueAt)<Date.now();return late?`Overdue · due ${fmt(t.dueAt)}`:`Due ${fmt(t.dueAt)}`}
function createTaskForCase(c){const dueM=c.priority==='Critical'?10:c.priority==='High'?30:60;const t={id:id('TK'),sourceCaseId:c.id,from:'Front Desk',to:c.department,area:c.room,priority:c.priority,description:`Guest case ${c.id}: ${c.message}`,status:'Pending',acknowledged:false,createdAt:now(),dueAt:new Date(Date.now()+dueM*60000).toISOString(),completedAt:null,notes:[]};D.tasks.unshift(t);return t}
function updateStorageStatus(){const node=$('storageStatus');if(!node)return;node.textContent=memoryOnly?'Browser storage unavailable · export a backup':'Records saved in this browser';node.style.color=memoryOnly?'#b15a3d':''}
function viewSlug(viewId){return ({customerView:'customer',staffView:'staff',managementView:'management'})[viewId]||'customer'}
function showView(viewId,updateAddress=true){if(!['customerView','staffView','managementView'].includes(viewId))viewId='customerView';if(viewId==='managementView'&&!managerUnlocked){$('managerGate').classList.remove('hidden');$('managerApp').classList.add('hidden')}
 document.querySelectorAll('.role-tab').forEach(b=>b.classList.toggle('active',b.dataset.view===viewId));document.querySelectorAll('.view').forEach(v=>v.classList.toggle('active',v.id===viewId));
 if(updateAddress){const hash='#'+viewSlug(viewId);if(location.hash!==hash)history.replaceState(null,'',location.pathname+location.search+hash)}
 window.scrollTo({top:210,behavior:'smooth'});}
function showManagerPanel(panelId){document.querySelectorAll('.manager-subnav button').forEach(b=>b.classList.toggle('active',b.dataset.mpanel===panelId));document.querySelectorAll('.manager-panel').forEach(p=>p.classList.toggle('active',p.id===panelId));}
// Role-specific QR access: QR codes contain a public URL plus a role fragment.
const QR_ROLES=[{slug:'customer',view:'customerView',img:'qrCustomerImg',placeholder:'qrCustomerPlaceholder',link:'qrCustomerLink'},{slug:'staff',view:'staffView',img:'qrStaffImg',placeholder:'qrStaffPlaceholder',link:'qrStaffLink'},{slug:'management',view:'managementView',img:'qrManagementImg',placeholder:'qrManagementPlaceholder',link:'qrManagementLink'}];
function normalisePortalBase(raw){let u;try{u=new URL(String(raw||'').trim())}catch(e){throw new Error('Enter a complete hosted dashboard URL beginning with http:// or https://.')}if(!['http:','https:'].includes(u.protocol))throw new Error('The dashboard must be served over http:// or https://. A file:// path cannot be scanned from another device.');if(['localhost','127.0.0.1','::1'].includes(u.hostname))throw new Error('A localhost URL only works on this computer. Enter a public or reachable local-network address instead.');u.hash='';return u.toString()}
function portalUrl(base,slug){const u=new URL(base);u.hash=slug;return u.toString()}
function generatePortalQrs(){const state=$('qrState');try{const base=normalisePortalBase($('qrBaseUrl').value);QR_ROLES.forEach(role=>{const target=portalUrl(base,role.slug),img=$(role.img),placeholder=$(role.placeholder),link=$(role.link);img.onload=()=>{img.classList.remove('hidden');placeholder.classList.add('hidden')};img.onerror=()=>{img.classList.add('hidden');placeholder.textContent='QR image service unavailable. Check internet access and try again.';placeholder.classList.remove('hidden')};img.src='https://api.qrserver.com/v1/create-qr-code/?size=260x260&margin=12&format=png&data='+encodeURIComponent(target);link.href=target;link.classList.remove('hidden')});$('printQrCards').disabled=false;state.textContent='QR codes requested. Scan each code to open its matching portal. Management still requires the manager PIN.';state.classList.add('ok');}catch(err){state.textContent=err.message;state.classList.remove('ok')}}
$('generatePortalQrs').addEventListener('click',generatePortalQrs);
$('useCurrentPageUrl').addEventListener('click',()=>{if(['http:','https:'].includes(location.protocol)){$('qrBaseUrl').value=location.href.split('#')[0];generatePortalQrs()}else{$('qrBaseUrl').value='';$('qrState').textContent='This file is opened from your computer. First host it online or on a reachable local-network web server, then paste that address here.';$('qrState').classList.remove('ok')}});
$('printQrCards').addEventListener('click',()=>window.print());
function applyRoleFromHash(){const slug=location.hash.replace(/^#/,'').toLowerCase();const target=({customer:'customerView',staff:'staffView',management:'managementView'})[slug];if(target)showView(target,false)}
window.addEventListener('hashchange',applyRoleFromHash);
function renderCustomer(){/* ticket tracking is rendered on demand; current forms stay clear for new guests */}
function renderStaff(){
 const openCases=D.cases.filter(isOpenCase),newCases=D.cases.filter(c=>c.status==='New'),progress=D.cases.filter(c=>c.status==='In progress');
 $('staffNewCases').textContent=newCases.length;$('staffProgressCases').textContent=progress.length;$('staffUrgentCases').textContent=openCases.filter(c=>['Critical','High'].includes(c.priority)).length;$('staffOpenTasks').textContent=D.tasks.filter(isOpenTask).length;
 $('staffSessionLabel').textContent=currentStaff.name?`${currentStaff.name} · ${currentStaff.department}`:'Not set (set your identity before updating records)';
 const q=($('staffCaseSearch')?.value||'').toLowerCase(),filter=$('staffCaseFilter')?.value||'all';
 const cases=D.cases.filter(c=>JSON.stringify(c).toLowerCase().includes(q)).filter(c=>filter==='open'?isOpenCase(c):filter==='urgent'?(['Critical','High'].includes(c.priority)&&isOpenCase(c)):filter==='resolved'?!isOpenCase(c):true);
 $('staffCasesTable').innerHTML=cases.length?`<table><thead><tr><th>Reference / time</th><th>Guest / room</th><th>Issue</th><th>Assigned</th><th>Priority</th><th>Status</th><th>Action</th></tr></thead><tbody>${cases.map(c=>`<tr><td><strong>${esc(c.id)}</strong><span class="muted">${fmt(c.createdAt)}</span></td><td>${esc(c.guest)}<span class="muted">Room / ref: ${esc(c.room||'—')}</span></td><td>${esc(c.type)} · ${esc(c.category)}<span class="muted">${esc(c.message.slice(0,105))}${c.message.length>105?'…':''}</span></td><td>${esc(c.department)}</td><td>${badge(c.priority)}</td><td>${badge(c.status)}</td><td><button class="btn secondary small" data-open-case="${esc(c.id)}">Open case</button></td></tr>`).join('')}</tbody></table>`:'<div class="empty">No cases match this filter.</div>';
 const bookings=D.bookings.slice().sort((a,b)=>Date.parse(b.createdAt)-Date.parse(a.createdAt));
 $('staffBookingsList').innerHTML=bookings.length?bookings.slice(0,8).map(b=>`<div class="list-item"><div class="list-item-top"><strong>${esc(b.id)}</strong>${badge(b.status)}</div><p>${esc(b.guest)} · ${esc(b.action)}<br>${esc(b.roomType)} · ${dateOnly(b.checkIn)} to ${dateOnly(b.checkOut)}</p><small>${b.preArrivalChecked?'Pre-arrival check recorded':'Pre-arrival check pending'} · ${fmt(b.createdAt)}</small><div class="actions"><label class="checkline"><input type="checkbox" data-prearrival="${esc(b.id)}" ${b.preArrivalChecked?'checked':''}> Pre-arrival check complete</label></div></div>`).join(''):'<div class="empty">No reservation requests received.</div>';
 const tasks=D.tasks.slice().sort((a,b)=>Date.parse(a.dueAt)-Date.parse(b.dueAt));
 $('staffTasksList').innerHTML=tasks.length?tasks.slice(0,12).map(t=>`<div class="list-item"><div class="list-item-top"><strong>${esc(t.id)}</strong>${badge(t.status)}</div><p>${esc(t.description)}</p><small>${esc(t.from)} → ${esc(t.to)} · ${esc(t.area||'No room / area')} · ${dueText(t)}</small><div class="actions"><select class="table-select" data-task-status="${esc(t.id)}">${TASK_STATUSES.map(s=>`<option ${s===t.status?'selected':''}>${s}</option>`).join('')}</select><label class="checkline"><input type="checkbox" data-task-ack="${esc(t.id)}" ${t.acknowledged?'checked':''}> Acknowledged</label></div></div>`).join(''):'<div class="empty">No department tasks recorded.</div>';
 if(selectedCaseId){const c=D.cases.find(x=>x.id===selectedCaseId);if(c)renderCaseDetails(c);else{selectedCaseId=null;$('staffCaseDetails').classList.remove('hidden');$('staffCaseDetails').textContent='Selected case is no longer available.';$('staffCaseEditor').classList.add('hidden')}}
}
function renderCaseDetails(c){$('staffCaseDetails').classList.remove('hidden');$('staffCaseDetails').innerHTML=`<div class="list-item"><div class="list-item-top"><strong>${esc(c.id)}</strong>${badge(c.priority)}</div><p><strong>${esc(c.type)} · ${esc(c.category)}</strong><br>${esc(c.message)}</p><small>Guest: ${esc(c.guest)} · Room / ref: ${esc(c.room||'—')} · Contact: ${esc(c.contact||'Not supplied')}<br>Received: ${fmt(c.createdAt)} · First response: ${fmt(c.firstResponseAt)}</small>${c.internalNotes?.length?`<div class="divider"></div><strong style="font-size:10px">Internal notes</strong>${c.internalNotes.slice().reverse().map(n=>`<p><small>${fmt(n.at)} · ${esc(n.by)}</small><br>${esc(n.text)}</p>`).join('')}`:''}</div>`;$('staffCaseEditor').classList.remove('hidden');$('caseStatusUpdate').value=c.status;$('caseDepartmentUpdate').value=c.department;$('caseInternalNote').value=''}
function renderManager(){if(!managerUnlocked)return;
 const open=D.cases.filter(isOpenCase),priority=open.filter(c=>['Critical','High'].includes(c.priority)),openTasks=D.tasks.filter(isOpenTask),pendingBooks=D.bookings.filter(b=>['Pending review','Contacting guest','Modification needed'].includes(b.status));
 $('mTotalCases').textContent=D.cases.length;$('mPriorityCases').textContent=priority.length;$('mOpenTasks').textContent=openTasks.length;$('mPendingBookings').textContent=pendingBooks.length;
 $('mResolutionRate').textContent=pct(D.cases.filter(c=>['Resolved','Closed'].includes(c.status)).length,D.cases.length)+'%';$('mTaskRate').textContent=pct(D.tasks.filter(t=>t.status==='Done').length,D.tasks.length)+'%';$('mBookingRate').textContent=pct(D.bookings.filter(b=>['Confirmed','Cancelled'].includes(b.status)).length,D.bookings.length)+'%';
 const avgResponse=D.cases.filter(c=>c.firstResponseAt).map(c=>minsBetween(c.createdAt,c.firstResponseAt));const response=avgResponse.length?Math.round(avgResponse.reduce((a,b)=>a+b,0)/avgResponse.length)+' min':'No response data yet';
 const avgResolution=D.cases.filter(c=>c.resolvedAt).map(c=>minsBetween(c.createdAt,c.resolvedAt));const resolution=avgResolution.length?Math.round(avgResolution.reduce((a,b)=>a+b,0)/avgResolution.length)+' min':'No closures yet';
 $('managerInsights').innerHTML=`<div class="weight-row">Open guest cases <strong>${open.length}</strong></div><div class="weight-row">Critical / high priority <strong>${priority.length}</strong></div><div class="weight-row">Average first response <strong>${response}</strong></div><div class="weight-row">Average time to resolve <strong>${resolution}</strong></div><div class="weight-row">Overdue department tasks <strong>${openTasks.filter(t=>Date.parse(t.dueAt)<Date.now()).length}</strong></div><div class="weight-row">Reservation requests requiring review <strong>${pendingBooks.length}</strong></div>`;
 const counts={};D.cases.forEach(c=>counts[c.category]=(counts[c.category]||0)+1);const max=Math.max(1,...Object.values(counts));$('categoryBars').innerHTML='<h3 style="margin:0 0 12px">Most reported guest issue categories</h3>'+(Object.entries(counts).sort((a,b)=>b[1]-a[1]).slice(0,7).map(([k,v])=>`<div class="bar-row"><span>${esc(k)}</span><div class="track"><div class="fill" style="width:${Math.round(v/max*100)}%"></div></div><strong>${v}</strong></div>`).join('')||'<div class="empty">No case data available.</div>');
 const actions=[...priority.map(c=>({title:`${c.priority} · ${c.id}`,text:`${c.category} · ${c.department} · ${c.guest}`,ref:c.id,kind:'case'})),...openTasks.filter(t=>Date.parse(t.dueAt)<Date.now()).map(t=>({title:`Overdue · ${t.id}`,text:`${t.to} · ${t.description}`,ref:t.id,kind:'task'})),...pendingBooks.map(b=>({title:`Reservation review · ${b.id}`,text:`${b.guest} · ${b.action} · ${dateOnly(b.checkIn)}`,ref:b.id,kind:'booking'}))].slice(0,12);
 $('managerActionQueue').innerHTML=actions.length?actions.map(a=>`<div class="list-item"><strong>${esc(a.title)}</strong><p>${esc(a.text)}</p><small>${esc(a.kind.toUpperCase())} · ${esc(a.ref)}</small></div>`).join(''):'<div class="empty">No immediate management exceptions. Keep monitoring live records.</div>';
 renderManagerTables();renderRecords();
}
function renderManagerTables(){
 const qc=($('managerCaseSearch')?.value||'').toLowerCase();const cases=D.cases.filter(c=>JSON.stringify(c).toLowerCase().includes(qc));
 $('managerCasesTable').innerHTML=cases.length?`<table><thead><tr><th>Reference / date</th><th>Guest / room</th><th>Type / category</th><th>Priority</th><th>Department</th><th>Status</th><th>Update</th></tr></thead><tbody>${cases.map(c=>`<tr><td><strong>${esc(c.id)}</strong><span class="muted">${fmt(c.createdAt)}</span></td><td>${esc(c.guest)}<span class="muted">${esc(c.room||'—')} · ${esc(c.contact||'No contact')}</span></td><td>${esc(c.type)}<span class="muted">${esc(c.category)} · ${esc(c.message.slice(0,75))}</span></td><td><select class="table-select" data-case-priority="${esc(c.id)}">${['Normal','High','Critical'].map(p=>`<option ${c.priority===p?'selected':''}>${p}</option>`).join('')}</select></td><td><select class="table-select" data-case-dept="${esc(c.id)}">${DEPARTMENTS.map(d=>`<option ${c.department===d?'selected':''}>${d}</option>`).join('')}</select></td><td>${badge(c.status)}</td><td><select class="table-select" data-case-manager-status="${esc(c.id)}">${CASE_STATUSES.map(s=>`<option ${c.status===s?'selected':''}>${s}</option>`).join('')}</select></td></tr>`).join('')}</tbody></table>`:'<div class="empty">No guest cases recorded.</div>';
 const qb=($('managerBookingSearch')?.value||'').toLowerCase();const bookings=D.bookings.filter(b=>JSON.stringify(b).toLowerCase().includes(qb));
 $('managerBookingsTable').innerHTML=bookings.length?`<table><thead><tr><th>Reference / date</th><th>Guest / contact</th><th>Request</th><th>Stay</th><th>Room / guests</th><th>Special request</th><th>Decision</th></tr></thead><tbody>${bookings.map(b=>`<tr><td><strong>${esc(b.id)}</strong><span class="muted">${fmt(b.createdAt)}</span></td><td>${esc(b.guest)}<span class="muted">${esc(b.contact||'—')}</span></td><td>${esc(b.action)}<span class="muted">Existing ref: ${esc(b.existingRef||'—')}</span></td><td>${dateOnly(b.checkIn)} to ${dateOnly(b.checkOut)}</td><td>${esc(b.roomType)} · ${esc(b.guests)} guest(s)</td><td>${esc(b.notes||'—')}<span class="muted">Pre-arrival check: ${b.preArrivalChecked?'Done':'Pending'}</span></td><td><select class="table-select" data-booking-status="${esc(b.id)}">${BOOKING_STATUSES.map(s=>`<option ${b.status===s?'selected':''}>${s}</option>`).join('')}</select></td></tr>`).join('')}</tbody></table>`:'<div class="empty">No reservation requests recorded.</div>';
 const qt=($('managerTaskSearch')?.value||'').toLowerCase();const tasks=D.tasks.filter(t=>JSON.stringify(t).toLowerCase().includes(qt));
 $('managerTasksTable').innerHTML=tasks.length?`<table><thead><tr><th>Task reference</th><th>Raised by</th><th>Assigned to</th><th>Details</th><th>Priority</th><th>Due / status</th></tr></thead><tbody>${tasks.map(t=>`<tr><td><strong>${esc(t.id)}</strong><span class="muted">${fmt(t.createdAt)}</span></td><td>${esc(t.from)}</td><td>${esc(t.to)}<span class="muted">${esc(t.area||'—')}</span></td><td>${esc(t.description)}${t.sourceCaseId?`<span class="muted">Linked case: ${esc(t.sourceCaseId)}</span>`:''}</td><td>${badge(t.priority)}</td><td>${badge(t.status)}<span class="muted">${dueText(t)}</span></td></tr>`).join('')}</tbody></table>`:'<div class="empty">No tasks recorded.</div>';
}
function renderRecords(){
 $('recordStorageInfo').innerHTML=`<div class="weight-row">Storage mode <strong>${memoryOnly?'Temporary memory':'Browser local storage'}</strong></div><div class="weight-row">Guest cases <strong>${D.cases.length}</strong></div><div class="weight-row">Reservation requests <strong>${D.bookings.length}</strong></div><div class="weight-row">Staff tasks <strong>${D.tasks.length}</strong></div><div class="weight-row">Audit events <strong>${D.activity.length}</strong></div><p class="hint">The file stores records in the browser profile used to open it. Export JSON backups regularly. Clearing browser data can remove local records.</p>`;
 const logs=D.activity.slice(0,30);$('activityTable').innerHTML=logs.length?`<div class="table-wrap"><table style="min-width:500px"><thead><tr><th>When</th><th>Actor / role</th><th>Action</th><th>Record</th></tr></thead><tbody>${logs.map(a=>`<tr><td>${fmt(a.at)}</td><td>${esc(a.actor)}<span class="muted">${esc(a.role)}</span></td><td>${esc(a.action)}<span class="muted">${esc(a.detail)}</span></td><td>${esc(a.entity)}</td></tr>`).join('')}</tbody></table></div>`:'<div class="empty">No activity recorded.</div>';
}
function renderAll(){renderCustomer();renderStaff();renderManager();updateStorageStatus()}
function casePriority(category){return category==='Safety / security'?'Critical':(['Maintenance / plumbing','Air conditioning / temperature'].includes(category)?'High':'Normal')}
function lookupRecord(ref,name){const needle=ref.trim().toLowerCase(),guest=name.trim().toLowerCase();const c=D.cases.find(x=>x.id.toLowerCase()===needle&&x.guest.toLowerCase()===guest);if(c)return{kind:'case',record:c};const b=D.bookings.find(x=>x.id.toLowerCase()===needle&&x.guest.toLowerCase()===guest);if(b)return{kind:'booking',record:b};return null}
function outputHTML(title,body,ref){return `<strong>${esc(title)}</strong><div>${body}</div>${ref?`<div style="margin-top:8px"><strong>Reference number: ${esc(ref)}</strong></div>`:''}`}
// Customer case submission
$('customerCaseForm').addEventListener('submit',e=>{e.preventDefault();const category=$('guestCategory').value;const c={id:id('HC'),type:$('guestCaseType').value,guest:$('guestName').value.trim(),room:$('guestRoom').value.trim(),contact:$('guestContact').value.trim(),channel:$('guestChannel').value,category,department:CATEGORY_DEPT[category]||'Front Desk',priority:casePriority(category),message:$('guestMessage').value.trim(),status:'New',createdAt:now(),firstResponseAt:null,resolvedAt:null,internalNotes:[]};D.cases.unshift(c);const t=createTaskForCase(c);log('Guest submission received',c.id,`${c.type} · ${c.category} · auto-routed to ${c.department}`,'Customer',c.guest);log('Department task created',t.id,`Linked to ${c.id} · assigned to ${t.to}`,'System');saveAndRender();$('customerCaseOutput').innerHTML=outputHTML('Your request has been recorded',`Thank you. The hotel team has received your ${esc(c.type.toLowerCase())}. It has been routed to ${esc(c.department)}. Use the reference number below and your name in “Track a request” to check its status.`,c.id);e.target.reset();toast('Request saved: '+c.id)});
// Customer reservation submission
$('customerBookingForm').addEventListener('submit',e=>{e.preventDefault();const action=$('bookAction').value,existing=$('bookExistingRef').value.trim();if(action!=='New reservation'&&!existing){alert('Please enter the existing booking reference for a modification or cancellation request.');return}const checkIn=$('bookCheckIn').value,checkOut=$('bookCheckOut').value;if(checkOut<=checkIn){alert('Check-out must be after check-in.');return}const b={id:id('BK'),guest:$('bookGuest').value.trim(),contact:$('bookContact').value.trim(),action,existingRef:existing,guests:+$('bookGuests').value,roomType:$('bookRoomType').value,checkIn,checkOut,notes:$('bookNotes').value.trim(),status:'Pending review',preArrivalChecked:false,createdAt:now(),updatedAt:now()};D.bookings.unshift(b);log('Reservation request received',b.id,`${b.action} · ${b.roomType} · ${b.checkIn} to ${b.checkOut}`,'Customer',b.guest);saveAndRender();$('customerBookingOutput').innerHTML=outputHTML('Reservation request received',`Your request is now in the management review queue. This is not a confirmed booking. The hotel team must verify room availability and contact you.`,b.id);e.target.reset();toast('Reservation request saved: '+b.id)});
$('lookupForm').addEventListener('submit',e=>{e.preventDefault();const result=lookupRecord($('lookupRef').value,$('lookupName').value);if(!result){$('lookupResult').innerHTML='<div class="output">No matching request was found. Check the reference number and guest name, then try again.</div>';return}const r=result.record;if(result.kind==='case'){$('lookupResult').innerHTML=`<div class="output"><strong>Guest request · ${esc(r.id)}</strong><p>${badge(r.status)} ${badge(r.priority)}</p><p><b>Type:</b> ${esc(r.type)} · <b>Category:</b> ${esc(r.category)}</p><p><b>Assigned team:</b> ${esc(r.department)}</p><p><b>Last updated:</b> ${fmt(r.resolvedAt||r.firstResponseAt||r.createdAt)}</p><p>${['Resolved','Closed'].includes(r.status)?'The hotel team has marked this request as complete.':'Your request is on the hotel service desk. Please contact the front desk directly for urgent assistance.'}</p></div>`}else{$('lookupResult').innerHTML=`<div class="output"><strong>Reservation request · ${esc(r.id)}</strong><p>${badge(r.status)}</p><p><b>Request:</b> ${esc(r.action)} · <b>Stay:</b> ${dateOnly(r.checkIn)} to ${dateOnly(r.checkOut)}</p><p><b>Room preference:</b> ${esc(r.roomType)} · ${esc(r.guests)} guest(s)</p><p><b>Last updated:</b> ${fmt(r.updatedAt||r.createdAt)}</p><p>${r.status==='Confirmed'?'The hotel has marked this reservation request as confirmed.':r.status==='Cancelled'?'This request is marked cancelled.':'The hotel is reviewing this request. It is not confirmed until the hotel completes its checks.'}</p></div>`}});
// Staff identity/session
$('editStaffSession').addEventListener('click',()=>$('staffSessionEditor').classList.toggle('hidden'));
$('staffLogout').addEventListener('click',()=>{currentStaff={name:'',department:'Front Desk'};renderStaff();toast('Staff session cleared')});
$('staffSessionForm').addEventListener('submit',e=>{e.preventDefault();currentStaff={name:$('staffName').value.trim(),department:$('staffDepartment').value};$('staffSessionEditor').classList.add('hidden');log('Staff session started','Session',`${currentStaff.name} · ${currentStaff.department}`,'Staff');saveAndRender();toast('Staff identity saved')});
$('staffCaseSearch').addEventListener('input',renderStaff);$('staffCaseFilter').addEventListener('change',renderStaff);
$('staffCasesTable').addEventListener('click',e=>{const b=e.target.closest('[data-open-case]');if(!b)return;selectedCaseId=b.dataset.openCase;const c=D.cases.find(x=>x.id===selectedCaseId);if(c)renderCaseDetails(c)});
$('saveCaseUpdate').addEventListener('click',()=>{const c=D.cases.find(x=>x.id===selectedCaseId);if(!c)return;const old=c.status,newStatus=$('caseStatusUpdate').value,newDept=$('caseDepartmentUpdate').value;c.status=newStatus;c.department=newDept;if(!c.firstResponseAt&&newStatus!=='New')c.firstResponseAt=now();if(['Resolved','Closed'].includes(newStatus))c.resolvedAt=c.resolvedAt||now();else c.resolvedAt=null;const linked=D.tasks.filter(t=>t.sourceCaseId===c.id);if(['Resolved','Closed'].includes(newStatus))linked.forEach(t=>{if(t.status!=='Done'){t.status='Done';t.completedAt=now()}});log('Guest case updated',c.id,`Status ${old} → ${newStatus}; department ${newDept}`,'Staff');saveAndRender();toast('Case updated')});
$('saveCaseNote').addEventListener('click',()=>{const c=D.cases.find(x=>x.id===selectedCaseId),note=$('caseInternalNote').value.trim();if(!c||!note){toast('Enter an internal note first');return}c.internalNotes=c.internalNotes||[];c.internalNotes.push({at:now(),by:actor(),text:note});log('Internal note added',c.id,note,'Staff');saveAndRender();toast('Internal note saved')});
$('staffBookingsList').addEventListener('change',e=>{const ref=e.target.dataset.prearrival;if(!ref)return;const b=D.bookings.find(x=>x.id===ref);if(!b)return;b.preArrivalChecked=e.target.checked;b.updatedAt=now();log('Pre-arrival check updated',b.id,b.preArrivalChecked?'Check completed':'Check reopened','Staff');saveAndRender()});
$('staffTasksList').addEventListener('change',e=>{const statusId=e.target.dataset.taskStatus,ackId=e.target.dataset.taskAck;if(statusId){const t=D.tasks.find(x=>x.id===statusId);if(!t)return;const previous=t.status;t.status=e.target.value;t.completedAt=t.status==='Done'?now():null;if(t.status!=='Pending')t.acknowledged=true;log('Task status updated',t.id,`${previous} → ${t.status}`,'Staff');saveAndRender()}else if(ackId){const t=D.tasks.find(x=>x.id===ackId);if(!t)return;t.acknowledged=e.target.checked;if(t.acknowledged&&t.status==='Pending')t.status='Acknowledged';log('Task acknowledgement updated',t.id,t.acknowledged?'Acknowledged':'Acknowledgement removed','Staff');saveAndRender()}});
$('staffTaskForm').addEventListener('submit',e=>{e.preventDefault();const mins=+$('taskDue').value,t={id:id('TK'),sourceCaseId:null,from:currentStaff.department,to:$('taskTo').value,area:$('taskArea').value.trim(),priority:$('taskPriority').value,description:$('taskDescription').value.trim(),status:'Pending',acknowledged:false,createdAt:now(),dueAt:new Date(Date.now()+mins*60000).toISOString(),completedAt:null,notes:[]};D.tasks.unshift(t);log('Department task created',t.id,`${t.from} → ${t.to} · ${t.description}`,'Staff');saveAndRender();e.target.reset();toast('Task created: '+t.id)});
// Manager login and role gate
$('managerLoginForm').addEventListener('submit',e=>{e.preventDefault();
 const pin=String($('managerPin').value||'').trim();
 const configuredPin=String(D?.settings?.managerPin||'1793');
 const errorNode=$('managerLoginError');
 if(pin!==configuredPin){if(errorNode){errorNode.textContent='Incorrect PIN. Please try again.';errorNode.classList.remove('hidden')}$('managerPin').focus();$('managerPin').select();return}
 if(errorNode){errorNode.textContent='';errorNode.classList.add('hidden')}
 managerUnlocked=true;
 $('managerGate').classList.add('hidden');
 $('managerApp').classList.remove('hidden');
 $('managerPin').value='';
 showView('managementView');
 log('Management console unlocked','Management','Authorised manager opened the management console.','Manager');
 renderAll();persist();toast('Management console unlocked')
});
$('managerLock').addEventListener('click',()=>{managerUnlocked=false;$('managerApp').classList.add('hidden');$('managerGate').classList.remove('hidden');$('managerLoginError').classList.add('hidden');showView('managementView');toast('Management console locked')});
$('managerCaseSearch').addEventListener('input',renderManagerTables);$('managerBookingSearch').addEventListener('input',renderManagerTables);$('managerTaskSearch').addEventListener('input',renderManagerTables);
$('managerCasesTable').addEventListener('change',e=>{const p=e.target.dataset.casePriority,dep=e.target.dataset.caseDept,st=e.target.dataset.caseManagerStatus;if(!p&&!dep&&!st)return;const ref=p||dep||st,c=D.cases.find(x=>x.id===ref);if(!c)return;if(p){c.priority=e.target.value;log('Case priority changed',c.id,c.priority,'Manager')}if(dep){c.department=e.target.value;log('Case department reassigned',c.id,c.department,'Manager');const task=D.tasks.find(t=>t.sourceCaseId===c.id&&isOpenTask(t));if(task)task.to=c.department}if(st){const prev=c.status;c.status=e.target.value;if(!c.firstResponseAt&&c.status!=='New')c.firstResponseAt=now();c.resolvedAt=['Resolved','Closed'].includes(c.status)?(c.resolvedAt||now()):null;if(['Resolved','Closed'].includes(c.status))D.tasks.filter(t=>t.sourceCaseId===c.id).forEach(t=>{t.status='Done';t.completedAt=now()});log('Case status changed',c.id,`${prev} → ${c.status}`,'Manager')}saveAndRender()});
$('managerBookingsTable').addEventListener('change',e=>{const ref=e.target.dataset.bookingStatus;if(!ref)return;const b=D.bookings.find(x=>x.id===ref);if(!b)return;const previous=b.status;b.status=e.target.value;b.updatedAt=now();log('Reservation decision updated',b.id,`${previous} → ${b.status}`,'Manager');saveAndRender()});
// Manager export, import and data controls
function downloadFile(filename,content,mime){const blob=new Blob([content],{type:mime});const url=URL.createObjectURL(blob);const a=document.createElement('a');a.href=url;a.download=filename;document.body.appendChild(a);a.click();a.remove();setTimeout(()=>URL.revokeObjectURL(url),1000)}
function csvValue(v){if(v===null||v===undefined)return '""';const text=typeof v==='object'?JSON.stringify(v):String(v);return '"'+text.replace(/"/g,'""')+'"'}
function exportCSV(collection){const rows=D[collection]||[];if(!rows.length){toast('No records to export');return}const keys=[...new Set(rows.flatMap(x=>Object.keys(x)))];const csv='\ufeff'+[keys.map(csvValue).join(','),...rows.map(r=>keys.map(k=>csvValue(r[k])).join(','))].join('\r\n');log('CSV exported',collection,`${rows.length} records downloaded`,'Manager');persist();renderRecords();downloadFile(`hotel_${collection}_${new Date().toISOString().slice(0,10)}.csv`,csv,'text/csv;charset=utf-8');toast('CSV export prepared')}
document.querySelectorAll('[data-export]').forEach(b=>b.addEventListener('click',()=>exportCSV(b.dataset.export)));
$('exportAllJson').addEventListener('click',()=>{log('Full backup exported','All records','JSON backup downloaded','Manager');persist();renderRecords();downloadFile(`hotel_communication_backup_${new Date().toISOString().slice(0,10)}.json`,JSON.stringify(D,null,2),'application/json');toast('Full JSON backup prepared')});
$('importJson').addEventListener('change',e=>{const file=e.target.files?.[0];if(!file)return;const reader=new FileReader();reader.onload=()=>{try{const x=JSON.parse(reader.result);if(!validData(x))throw new Error('Missing required record collections');['cases','bookings','tasks'].forEach(k=>{x[k].forEach(item=>{if(!item.id)throw new Error('A record is missing its ID');const i=D[k].findIndex(old=>old.id===item.id);if(i<0)D[k].push(item);else D[k][i]=item});D[k].sort((a,b)=>Date.parse(b.createdAt||0)-Date.parse(a.createdAt||0))});if(Array.isArray(x.activity))D.activity=[...x.activity,...D.activity].slice(0,500);log('Backup imported','All records',`Imported / merged ${x.cases.length} cases, ${x.bookings.length} bookings and ${x.tasks.length} tasks`,'Manager');saveAndRender();toast('Backup imported and merged')}catch(err){alert('Could not import this file: '+err.message)}};reader.readAsText(file);e.target.value=''});
$('clearBusinessRecords').addEventListener('click',()=>{if(!confirm('This will permanently clear all guest cases, reservation requests and staff tasks in this browser. Export a backup first. Continue?'))return;D.cases=[];D.bookings=[];D.tasks=[];selectedCaseId=null;log('Operational records cleared','All records','Manager cleared all guest cases, reservation requests and staff tasks.','Manager');saveAndRender();toast('Operational records cleared')});
$('restoreDemo').addEventListener('click',()=>{if(!confirm('Replace current operational records with the original fictional demonstration records? Export your current data first if needed.'))return;const fresh=defaultData();D.cases=fresh.cases;D.bookings=fresh.bookings;D.tasks=fresh.tasks;log('Demo records restored','All records','Fictional example dataset restored.','Manager');saveAndRender();toast('Demonstration records restored')});
$('changePinForm').addEventListener('submit',e=>{e.preventDefault();const a=$('newManagerPin').value.trim(),b=$('confirmManagerPin').value.trim();if(a.length<4||a.length>12||a!==b){alert('PINs must match and contain 4–12 characters.');return}D.settings.managerPin=a;D.settings.pinVersion=2;log('Management access PIN changed','Access settings','The management access PIN was updated.','Manager');saveAndRender();e.target.reset();toast('Access PIN updated')});
// Role and management section navigation
document.querySelectorAll('.role-tab').forEach(b=>b.addEventListener('click',()=>showView(b.dataset.view)));
document.querySelectorAll('[data-mpanel]').forEach(b=>b.addEventListener('click',()=>showManagerPanel(b.dataset.mpanel)));
// Cross-tab refresh; does not provide server/network sync across devices.
try{if('BroadcastChannel' in window){bc=new BroadcastChannel('hotel_communication_three_portal_channel');bc.onmessage=event=>{if(event.data?.type==='refresh'){const fresh=readStore();if(fresh){D=fresh;renderAll()}}}}}catch(e){bc=null}
window.addEventListener('storage',e=>{if(e.key===STORE_KEY&&e.newValue){try{const fresh=JSON.parse(e.newValue);if(validData(fresh)){D=fresh;renderAll()}}catch(err){}}});
// Initialise using saved records, otherwise load a clearly labelled fictional data set.
D=readStore()||defaultData();
// One-time migration: replace the old classroom PIN with the requested manager PIN.
D.settings=D.settings&&typeof D.settings==='object'?D.settings:{};
if(D.settings.pinVersion!==2){D.settings.managerPin='1793';D.settings.pinVersion=2;}
if(!D.settings.managerPin)D.settings.managerPin='1793';
persist(false);renderAll();
// QR deep links open the requested portal directly. Management links stop at the PIN gate.
applyRoleFromHash();
if(['http:','https:'].includes(location.protocol))$('qrBaseUrl').value=location.href.split('#')[0];
// Keep booking dates sensible on first use.
const today=new Date();const tomorrow=new Date(today.getTime()+86400000);const dayAfter=new Date(today.getTime()+2*86400000);const isoDate=d=>d.toISOString().slice(0,10);$('bookCheckIn').min=isoDate(today);$('bookCheckOut').min=isoDate(tomorrow);$('bookCheckIn').addEventListener('change',()=>{const d=new Date($('bookCheckIn').value+'T00:00:00');d.setDate(d.getDate()+1);$('bookCheckOut').min=isoDate(d);if($('bookCheckOut').value<isoDate(d))$('bookCheckOut').value=isoDate(d)});
</script>
</body>
</html>

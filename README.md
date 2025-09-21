<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Unboxi — Early Access</title>
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600&display=swap" rel="stylesheet">
  <style>
    :root{
      --main:#d990b6;   /* softer pink */
      --accent:#7b4fa3;
      --bg:#f7f5f9;
      --card:#ffffff;
      --muted:#666;
      --success:#2ecc71;
    }
    *{box-sizing:border-box}
    body{font-family:'Poppins',sans-serif;margin:0;background:linear-gradient(135deg,var(--bg),#f0e6f7);color:#111;display:flex;align-items:center;justify-content:center;height:100vh}
    .wrap{width:100%;max-width:480px;padding:28px;background:var(--card);border-radius:14px;box-shadow:0 12px 40px rgba(0,0,0,0.08);text-align:center}
    .logo{width:110px;margin:0 auto 10px;display:block}
    h1{margin:6px 0 4px;color:var(--main);font-size:1.6rem}
    p.lead{color:var(--muted);margin:0 0 18px}
    input[type="email"]{width:100%;padding:12px;border-radius:10px;border:1px solid #eaeaea;margin-bottom:12px;font-size:1rem}
    button.btn{width:100%;padding:12px;border-radius:10px;border:none;background:linear-gradient(90deg,var(--main),var(--accent));color:#fff;font-weight:700;cursor:pointer}
    button.btn:disabled{opacity:.6;cursor:default}
    .footer{margin-top:12px;font-size:.9rem;color:var(--muted)}
    /* modal */
    .modal{position:fixed;inset:0;display:flex;align-items:center;justify-content:center;visibility:hidden;opacity:0;transition:all .18s}
    .modal.visible{visibility:visible;opacity:1}
    .modal .box{background:#fff;padding:18px;border-radius:12px;max-width:420px;text-align:center;box-shadow:0 20px 50px rgba(0,0,0,0.2)}
    .tick{width:64px;height:64px;border-radius:50%;display:inline-flex;align-items:center;justify-content:center;margin:0 auto 8px;background:linear-gradient(90deg,var(--success),#27ae60);color:#fff}
    .modal .actions{margin-top:12px;display:flex;gap:10px;justify-content:center;flex-wrap:wrap}
    .modal .actions a{padding:10px 14px;border-radius:10px;color:#fff;text-decoration:none;font-weight:700}
    .pay-paypal{background:linear-gradient(90deg,var(--main),var(--accent))}
    .pay-revolut{background:linear-gradient(90deg,var(--accent),var(--main))}
    .follow{margin-top:10px;color:var(--muted)}
    @media(max-width:420px){.wrap{padding:18px}}
  </style>
</head>
<body>
  <div class="wrap" role="main">
    <img class="logo" src="unn.png" alt="Unboxi logo">
    <h1>Unboxi — Early Access</h1>
    <p class="lead">Enter your email to be notified when we launch. No spam — just early access.</p>

    <form id="earlyAccessForm" autocomplete="off">
      <input id="ea-email" type="email" name="user_email" placeholder="your@email.com" required>
      <button id="ea-submit" class="btn" type="submit">Notify Me</button>
    </form>

    <div class="footer">© 2025 Unboxi — We’ll keep you posted 🚀</div>
  </div>

  <!-- modal -->
  <div id="modal" class="modal" role="dialog" aria-hidden="true">
    <div class="box" role="document">
      <div id="modal-icon" class="tick" aria-hidden="true">✓</div>
      <h3 id="modal-title">Thanks — you're in!</h3>
      <p id="modal-body" style="color:var(--muted)">We'll notify you when Unboxi launches.</p>

      <div id="modal-extras" class="actions" aria-hidden="true" style="margin-top:12px;"></div>

      <div class="follow" style="margin-top:10px">
        Follow us:
        <a href="https://instagram.com" target="_blank" rel="noopener" style="color:var(--main);margin-left:8px">Instagram</a>
        <a href="https://tiktok.com" target="_blank" rel="noopener" style="color:var(--main);margin-left:8px">TikTok</a>
      </div>

      <div style="margin-top:12px"><button id="modal-close" style="margin-top:8px;padding:8px 12px;border-radius:8px;border:none;background:#eee;cursor:pointer">Close</button></div>
    </div>
  </div>

  <!-- EmailJS -->
  <script src="https://cdn.jsdelivr.net/npm/@emailjs/browser@3/dist/email.min.js"></script>
  <script>
    // ========== CONFIG ==========
    // Put your real keys/IDs here (they must match exactly what's in your EmailJS account)
    const EMAILJS_PUBLIC_KEY = "FvGT2bIpP94jRioxT";
    const EMAILJS_SERVICE_ID = "service_x292ikq";
    const EMAILJS_TEMPLATE_ID = "template_hsgidj7";
    // ============================

    // init
    (function(){ try{ emailjs.init(EMAILJS_PUBLIC_KEY); }catch(e){ console.error('EmailJS init error', e);} })();

    // DOM
    const form = document.getElementById('earlyAccessForm');
    const submitBtn = document.getElementById('ea-submit');
    const modal = document.getElementById('modal');
    const modalTitle = document.getElementById('modal-title');
    const modalBody = document.getElementById('modal-body');
    const modalExtras = document.getElementById('modal-extras');
    const modalClose = document.getElementById('modal-close');

    function showModal({title, body, extrasHTML}) {
      modalTitle.textContent = title || '';
      modalBody.textContent = body || '';
      modalExtras.innerHTML = extrasHTML || '';
      modal.classList.add('visible');
      modal.setAttribute('aria-hidden','false');
    }
    function hideModal(){ modal.classList.remove('visible'); modal.setAttribute('aria-hidden','true'); setTimeout(()=> modalExtras.innerHTML = '', 220); }

    modalClose.addEventListener('click', hideModal);

    // submit handler
    form.addEventListener('submit', function(e){
      e.preventDefault();
      const email = (document.getElementById('ea-email').value || '').trim();
      if(!email || !/^\S+@\S+\.\S+$/.test(email)){ alert('Please enter a valid email.'); return; }

      submitBtn.disabled = true;
      submitBtn.textContent = 'Sending...';

      // payload including multiple keys so template matches (if it expects user_email or email or from_name)
      const payload = {
        user_email: email,
        email: email,
        from_name: email,
        // you can add extra vars if needed by the template
      };

      // 1) send to EmailJS
      emailjs.send(EMAILJS_SERVICE_ID, EMAILJS_TEMPLATE_ID, payload)
        .then(function(resp){
          console.log('EmailJS success', resp);

          // extras: show quick links (no auto redirect)
          const extras = `
            <a class="pay-paypal" href="https://www.paypal.me/LenaSwthriadh" target="_blank" rel="noopener">Pay with PayPal</a>
            <a class="pay-revolut" href="https://revolut.me/ioanniseirinaios07" target="_blank" rel="noopener">Pay with Revolut</a>
          `;

          showModal({
            title: 'Thanks — you’re on the list!',
            body: 'We will notify you by email when Unboxi launches.',
            extrasHTML: extras
          });

          form.reset();
          submitBtn.disabled = false;
          submitBtn.textContent = 'Notify Me';

        }, function(err){
          console.error('EmailJS error', err);
          // nicer error message with instructions
          showModal({
            title: 'Send failed',
            body: 'Could not submit your email. Please try again later or contact us at unboxiforall@gmail.com',
            extrasHTML: ''
          });
          submitBtn.disabled = false;
          submitBtn.textContent = 'Notify Me';
        });
    });

    // close modal on ESC
    document.addEventListener('keydown', function(e){ if(e.key === 'Escape'){ hideModal(); }});
  </script>
</body>
</html>

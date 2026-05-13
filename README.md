<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>Next Step Marketing BD</title>
<style>
  *{margin:0;padding:0;box-sizing:border-box;}
  :root{
    --navy:#1B3D5C;
    --cyan:#00AEEF;
    --light:#F4F8FB;
    --text:#333;
    --gray:#666;
    --border:#E0ECF4;
  }
  html{scroll-behavior:smooth;}
  body{font-family:'Segoe UI',sans-serif;color:var(--text);background:#fff;}

  /* NAV */
  nav{position:fixed;top:0;width:100%;background:#fff;border-bottom:1px solid var(--border);z-index:100;padding:0 6%;}
  .nav-inner{display:flex;align-items:center;justify-content:space-between;height:68px;}
  .logo{display:flex;flex-direction:column;line-height:1.1;}
  .logo-main{font-size:1.35rem;font-weight:800;color:var(--navy);letter-spacing:1px;}
  .logo-main span{color:var(--cyan);}
  .logo-sub{font-size:0.65rem;color:var(--gray);letter-spacing:2px;text-transform:uppercase;}
  .nav-links{display:flex;gap:32px;list-style:none;}
  .nav-links a{text-decoration:none;color:var(--navy);font-size:0.9rem;font-weight:500;transition:color .2s;}
  .nav-links a:hover{color:var(--cyan);}
  .nav-cta{background:var(--cyan);color:#fff;padding:9px 22px;border-radius:6px;font-size:0.88rem;font-weight:600;text-decoration:none;transition:background .2s;}
  .nav-cta:hover{background:#0098d4;}

  /* HERO */
  .hero{min-height:100vh;display:flex;align-items:center;background:linear-gradient(135deg,#f4f8fb 60%,#e0f3fd);padding:110px 6% 60px;}
  .hero-inner{display:flex;align-items:center;justify-content:space-between;gap:40px;max-width:1100px;margin:auto;width:100%;}
  .hero-text{flex:1;}
  .hero-badge{display:inline-block;background:#e0f3fd;color:var(--cyan);font-size:0.78rem;font-weight:700;letter-spacing:1.5px;text-transform:uppercase;padding:6px 14px;border-radius:20px;margin-bottom:20px;}
  .hero h1{font-size:2.9rem;font-weight:800;color:var(--navy);line-height:1.2;margin-bottom:18px;}
  .hero h1 span{color:var(--cyan);}
  .hero p{font-size:1.05rem;color:var(--gray);max-width:480px;line-height:1.7;margin-bottom:32px;}
  .hero-btns{display:flex;gap:14px;flex-wrap:wrap;}
  .btn-primary{background:var(--cyan);color:#fff;padding:13px 28px;border-radius:7px;font-weight:700;text-decoration:none;font-size:0.95rem;transition:background .2s;}
  .btn-primary:hover{background:#0098d4;}
  .btn-outline{border:2px solid var(--navy);color:var(--navy);padding:11px 26px;border-radius:7px;font-weight:700;text-decoration:none;font-size:0.95rem;transition:all .2s;}
  .btn-outline:hover{background:var(--navy);color:#fff;}
  .hero-visual{flex:1;display:flex;justify-content:center;}
  .hero-card{background:#fff;border-radius:16px;box-shadow:0 8px 40px rgba(0,0,0,0.1);padding:32px;width:320px;}
  .hero-card h3{color:var(--navy);font-size:1rem;margin-bottom:16px;}
  .stat-row{display:flex;align-items:center;gap:12px;margin-bottom:14px;}
  .stat-icon{width:36px;height:36px;border-radius:8px;background:var(--cyan);display:flex;align-items:center;justify-content:center;color:#fff;font-size:1rem;}
  .stat-info p{font-size:0.75rem;color:var(--gray);}
  .stat-info strong{font-size:1rem;color:var(--navy);}
  .bar-wrap{background:#E0ECF4;border-radius:10px;height:6px;margin-top:4px;}
  .bar{height:6px;border-radius:10px;background:var(--cyan);}
  .hero-tags{display:flex;gap:8px;flex-wrap:wrap;margin-top:16px;}
  .tag{font-size:0.72rem;background:#f4f8fb;color:var(--navy);border:1px solid var(--border);padding:4px 10px;border-radius:20px;}

  /* SECTION BASE */
  section{padding:80px 6%;}
  .section-label{font-size:0.75rem;font-weight:700;letter-spacing:2px;text-transform:uppercase;color:var(--cyan);margin-bottom:10px;}
  .section-title{font-size:2rem;font-weight:800;color:var(--navy);margin-bottom:14px;}
  .section-sub{color:var(--gray);font-size:1rem;max-width:520px;line-height:1.7;margin-bottom:48px;}

  /* SERVICES */
  #services{background:var(--light);}
  .services-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:24px;}
  .service-card{background:#fff;border-radius:12px;padding:28px;border:1px solid var(--border);transition:box-shadow .2s,transform .2s;}
  .service-card:hover{box-shadow:0 8px 32px rgba(0,174,239,0.13);transform:translateY(-4px);}
  .service-icon{width:48px;height:48px;border-radius:10px;background:linear-gradient(135deg,#00AEEF22,#00AEEF44);display:flex;align-items:center;justify-content:center;font-size:1.4rem;margin-bottom:16px;}
  .service-card h3{font-size:1rem;font-weight:700;color:var(--navy);margin-bottom:8px;}
  .service-card p{font-size:0.88rem;color:var(--gray);line-height:1.6;}

  /* PRICING */
  #pricing{background:#fff;}
  .pricing-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:24px;max-width:900px;}
  .price-card{border:1.5px solid var(--border);border-radius:14px;padding:32px;position:relative;transition:box-shadow .2s;}
  .price-card:hover{box-shadow:0 8px 32px rgba(0,0,0,0.09);}
  .price-card.popular{border-color:var(--cyan);box-shadow:0 8px 32px rgba(0,174,239,0.15);}
  .popular-badge{position:absolute;top:-13px;left:50%;transform:translateX(-50%);background:var(--cyan);color:#fff;font-size:0.7rem;font-weight:700;padding:4px 14px;border-radius:20px;letter-spacing:1px;white-space:nowrap;}
  .price-plan{font-size:0.8rem;font-weight:700;letter-spacing:1.5px;text-transform:uppercase;color:var(--cyan);margin-bottom:8px;}
  .price-amount{font-size:2.2rem;font-weight:800;color:var(--navy);}
  .price-amount span{font-size:1rem;font-weight:500;color:var(--gray);}
  .price-desc{font-size:0.85rem;color:var(--gray);margin:8px 0 20px;}
  .price-features{list-style:none;margin-bottom:28px;}
  .price-features li{font-size:0.88rem;color:var(--text);padding:7px 0;border-bottom:1px solid var(--border);display:flex;align-items:center;gap:8px;}
  .price-features li::before{content:"✓";color:var(--cyan);font-weight:700;}
  .price-btn{display:block;text-align:center;padding:12px;border-radius:7px;font-weight:700;font-size:0.9rem;text-decoration:none;transition:all .2s;}
  .price-btn-outline{border:2px solid var(--navy);color:var(--navy);}
  .price-btn-outline:hover{background:var(--navy);color:#fff;}
  .price-btn-filled{background:var(--cyan);color:#fff;}
  .price-btn-filled:hover{background:#0098d4;}

  /* CONTACT */
  #contact{background:var(--light);}
  .contact-inner{display:flex;gap:60px;align-items:flex-start;flex-wrap:wrap;}
  .contact-info{flex:1;min-width:240px;}
  .contact-info h2{font-size:1.8rem;font-weight:800;color:var(--navy);margin-bottom:14px;}
  .contact-info p{color:var(--gray);line-height:1.7;margin-bottom:24px;}
  .contact-detail{display:flex;align-items:center;gap:12px;margin-bottom:12px;}
  .contact-detail .icon{width:36px;height:36px;background:var(--cyan);border-radius:8px;display:flex;align-items:center;justify-content:center;color:#fff;font-size:1rem;}
  .contact-detail span{font-size:0.9rem;color:var(--navy);font-weight:500;}
  .contact-form{flex:1.4;min-width:280px;background:#fff;border-radius:14px;padding:36px;border:1px solid var(--border);}
  .form-row{display:flex;gap:16px;}
  .form-group{display:flex;flex-direction:column;margin-bottom:16px;flex:1;}
  .form-group label{font-size:0.8rem;font-weight:600;color:var(--navy);margin-bottom:6px;}
  .form-group input,.form-group select,.form-group textarea{border:1.5px solid var(--border);border-radius:7px;padding:10px 14px;font-size:0.9rem;color:var(--text);outline:none;transition:border .2s;font-family:inherit;}
  .form-group input:focus,.form-group select:focus,.form-group textarea:focus{border-color:var(--cyan);}
  .form-group textarea{resize:vertical;min-height:100px;}
  .form-submit{width:100%;background:var(--cyan);color:#fff;border:none;padding:13px;border-radius:7px;font-size:0.95rem;font-weight:700;cursor:pointer;transition:background .2s;}
  .form-submit:hover{background:#0098d4;}
  .success-msg{display:none;text-align:center;color:#27ae60;font-weight:600;margin-top:12px;font-size:0.95rem;}

  /* FOOTER */
  footer{background:var(--navy);color:#fff;text-align:center;padding:28px 6%;}
  footer p{font-size:0.85rem;opacity:0.7;}
  footer span{color:var(--cyan);}

  /* RESPONSIVE */
  @media(max-width:768px){
    .hero-inner{flex-direction:column;}
    .hero h1{font-size:2rem;}
    .hero-visual{display:none;}
    .nav-links{display:none;}
    .contact-inner{flex-direction:column;}
    .form-row{flex-direction:column;}
  }
</style>
</head>
<body>

<!-- NAV -->
<nav>
  <div class="nav-inner">
    <div class="logo">
      <div class="logo-main">NEXT<span>STEP</span></div>
      <div class="logo-sub">Marketing BD</div>
    </div>
    <ul class="nav-links">
      <li><a href="#services">Services</a></li>
      <li><a href="#pricing">Pricing</a></li>
      <li><a href="#contact">Contact</a></li>
    </ul>
    <a href="#contact" class="nav-cta">Get Started</a>
  </div>
</nav>

<!-- HERO -->
<section class="hero" id="home">
  <div class="hero-inner">
    <div class="hero-text">
      <div class="hero-badge">🚀 Social Media Marketing for Small Businesses</div>
      <h1>Grow Your Business on <span>Social Media</span> — The Smart Way</h1>
      <p>Next Step Marketing BD helps small business owners build a powerful online presence, attract more customers, and scale faster through strategic social media marketing.</p>
      <div class="hero-btns">
        <a href="#contact" class="btn-primary">Get a Free Consultation</a>
        <a href="#services" class="btn-outline">See Our Services</a>
      </div>
    </div>
    <div class="hero-visual">
      <div class="hero-card">
        <h3>📈 Your Growth Dashboard</h3>
        <div class="stat-row">
          <div class="stat-icon">👥</div>
          <div class="stat-info"><p>Followers Growth</p><strong>+3,420</strong><div class="bar-wrap"><div class="bar" style="width:82%"></div></div></div>
        </div>
        <div class="stat-row">
          <div class="stat-icon">❤️</div>
          <div class="stat-info"><p>Engagement Rate</p><strong>7.4%</strong><div class="bar-wrap"><div class="bar" style="width:74%"></div></div></div>
        </div>
        <div class="stat-row">
          <div class="stat-icon">🛒</div>
          <div class="stat-info"><p>Leads Generated</p><strong>284</strong><div class="bar-wrap"><div class="bar" style="width:60%"></div></div></div>
        </div>
        <div class="hero-tags">
          <span class="tag">Facebook</span>
          <span class="tag">Instagram</span>
          <span class="tag">TikTok</span>
          <span class="tag">YouTube</span>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- SERVICES -->
<section id="services">
  <div class="section-label">What We Do</div>
  <div class="section-title">Services Built for Small Businesses</div>
  <div class="section-sub">Everything you need to stand out on social media — handled by our expert team so you can focus on running your business.</div>
  <div class="services-grid">
    <div class="service-card">
      <div class="service-icon">📱</div>
      <h3>Social Media Management</h3>
      <p>We manage your Facebook, Instagram, and other pages daily — posting, responding, and keeping your audience engaged.</p>
    </div>
    <div class="service-card">
      <div class="service-icon">🎨</div>
      <h3>Content Creation</h3>
      <p>Eye-catching graphics, captions, and short-form videos tailored to your brand that stop the scroll and drive action.</p>
    </div>
    <div class="service-card">
      <div class="service-icon">📣</div>
      <h3>Paid Ads & Campaigns</h3>
      <p>Targeted Facebook & Instagram ad campaigns designed to reach your ideal customers and maximise your return on investment.</p>
    </div>
    <div class="service-card">
      <div class="service-icon">📊</div>
      <h3>Page Growth & Engagement</h3>
      <p>Organic growth strategies to build a loyal community around your brand and increase real, meaningful engagement.</p>
    </div>
    <div class="service-card">
      <div class="service-icon">📈</div>
      <h3>Analytics & Reporting</h3>
      <p>Clear monthly reports showing exactly how your pages are growing, what's working, and where to improve.</p>
    </div>
    <div class="service-card">
      <div class="service-icon">💬</div>
      <h3>Brand Strategy</h3>
      <p>We help you define your voice, tone, and visual identity so your brand looks professional and consistent everywhere.</p>
    </div>
  </div>
</section>

<!-- PRICING -->
<section id="pricing">
  <div class="section-label">Pricing Plans</div>
  <div class="section-title">Simple, Transparent Pricing</div>
  <div class="section-sub">Affordable plans built for small business owners. No hidden fees. Cancel anytime.</div>
  <div class="pricing-grid">
    <div class="price-card">
      <div class="price-plan">Starter</div>
      <div class="price-amount">৳9,999<span>/mo</span></div>
      <div class="price-desc">Perfect for businesses just getting started on social media.</div>
      <ul class="price-features">
        <li>1 Social Media Platform</li>
        <li>12 Posts per Month</li>
        <li>Basic Graphic Design</li>
        <li>Page Monitoring</li>
        <li>Monthly Report</li>
      </ul>
      <a href="#contact" class="price-btn price-btn-outline">Get Started</a>
    </div>
    <div class="price-card popular">
      <div class="popular-badge">⭐ MOST POPULAR</div>
      <div class="price-plan">Growth</div>
      <div class="price-amount">৳19,999<span>/mo</span></div>
      <div class="price-desc">For growing businesses ready to scale their social presence.</div>
      <ul class="price-features">
        <li>2 Social Media Platforms</li>
        <li>20 Posts per Month</li>
        <li>Premium Content Creation</li>
        <li>Paid Ad Management</li>
        <li>Engagement & Community</li>
        <li>Bi-weekly Reports</li>
      </ul>
      <a href="#contact" class="price-btn price-btn-filled">Get Started</a>
    </div>
    <div class="price-card">
      <div class="price-plan">Pro</div>
      <div class="price-amount">৳34,999<span>/mo</span></div>
      <div class="price-desc">Full-service management for serious business growth.</div>
      <ul class="price-features">
        <li>4 Social Media Platforms</li>
        <li>Unlimited Posts</li>
        <li>Video & Reel Production</li>
        <li>Advanced Paid Campaigns</li>
        <li>Dedicated Account Manager</li>
        <li>Weekly Reports & Strategy</li>
      </ul>
      <a href="#contact" class="price-btn price-btn-outline">Get Started</a>
    </div>
  </div>
</section>

<!-- CONTACT -->
<section id="contact">
  <div class="section-label">Contact Us</div>
  <div class="contact-inner">
    <div class="contact-info">
      <h2>Let's Grow Your Business Together</h2>
      <p>Ready to take your business to the next level? Fill in the form and our team will reach out within 24 hours with a free consultation.</p>
      <div class="contact-detail">
        <div class="icon">📧</div>
        <span>hello@nextstepmarketingbd.com</span>
      </div>
      <div class="contact-detail">
        <div class="icon">📞</div>
        <span>+880 1XXX-XXXXXX</span>
      </div>
      <div class="contact-detail">
        <div class="icon">📍</div>
        <span>Dhaka, Bangladesh</span>
      </div>
    </div>
    <div class="contact-form">
      <div class="form-row">
        <div class="form-group">
          <label>Your Name</label>
          <input type="text" id="name" placeholder="e.g. Rahim Uddin"/>
        </div>
        <div class="form-group">
          <label>Email Address</label>
          <input type="email" id="email" placeholder="you@example.com"/>
        </div>
      </div>
      <div class="form-group">
        <label>Business Name</label>
        <input type="text" id="business" placeholder="Your business or page name"/>
      </div>
      <div class="form-group">
        <label>Which platform are you on?</label>
        <select id="platform">
          <option value="">Select a platform</option>
          <option>Facebook</option>
          <option>Instagram</option>
          <option>TikTok</option>
          <option>YouTube</option>
          <option>Multiple Platforms</option>
          <option>Not yet on social media</option>
        </select>
      </div>
      <div class="form-group">
        <label>Message</label>
        <textarea id="message" placeholder="Tell us a bit about your business and your goals..."></textarea>
      </div>
      <button class="form-submit" onclick="submitForm()">Send Message →</button>
      <div class="success-msg" id="successMsg">✅ Message sent! We'll get back to you within 24 hours.</div>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <p>© 2025 <span>Next Step Marketing BD</span>. All rights reserved. · Built with ❤️ for small businesses in Bangladesh.</p>
</footer>

<script>
function submitForm(){
  const n=document.getElementById('name').value;
  const e=document.getElementById('email').value;
  const b=document.getElementById('business').value;
  if(!n||!e||!b){alert('Please fill in your name, email, and business name.');return;}
  document.getElementById('successMsg').style.display='block';
  document.getElementById('name').value='';
  document.getElementById('email').value='';
  document.getElementById('business').value='';
  document.getElementById('platform').value='';
  document.getElementById('message').value='';
}
</script>
</body>
</html>

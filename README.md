# Rozgar-with-Pawan
from pathlib import Path
import zipfile

root = Path("/mnt/data/job_website")
root.mkdir(exist_ok=True)

html = r'''<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Rozgar Jobs - Latest Jobs</title>
<style>
*{box-sizing:border-box;margin:0;padding:0;font-family:Arial,sans-serif}
body{background:#f5f7fb;color:#172033}
header{background:linear-gradient(135deg,#155eef,#6b4eff);color:#fff;padding:18px 6%;display:flex;justify-content:space-between;align-items:center;gap:20px}
.logo{font-size:25px;font-weight:800}.nav a{color:#fff;text-decoration:none;margin-left:20px;font-size:14px}
.hero{padding:55px 6%;text-align:center;background:#fff}.hero h1{font-size:38px;margin-bottom:12px}.hero p{color:#667085;margin-bottom:25px}
.search{max-width:850px;margin:auto;display:flex;gap:10px;flex-wrap:wrap}.search input,.search select{flex:1;min-width:180px;padding:15px;border:1px solid #d0d5dd;border-radius:10px}.btn{background:#155eef;color:#fff;border:0;border-radius:10px;padding:15px 24px;font-weight:700;cursor:pointer}
.container{padding:35px 6%;max-width:1200px;margin:auto}.section-title{font-size:26px;margin-bottom:20px}
.categories{display:grid;grid-template-columns:repeat(4,1fr);gap:15px;margin-bottom:40px}.cat{background:#fff;padding:22px;border-radius:14px;text-align:center;box-shadow:0 3px 15px #00000008}.cat b{display:block;margin-top:8px}
.jobs{display:grid;grid-template-columns:repeat(2,1fr);gap:18px}.job{background:#fff;padding:22px;border-radius:14px;box-shadow:0 3px 15px #0000000a;border:1px solid #eef0f5}.job h3{margin-bottom:8px}.meta{color:#667085;font-size:14px;line-height:1.8}.salary{color:#087443;font-weight:700;margin:10px 0}.job .btn{padding:10px 16px}
footer{background:#101828;color:#fff;text-align:center;padding:30px;margin-top:50px}
@media(max-width:700px){header{padding:16px 5%}.nav{display:none}.hero h1{font-size:30px}.categories{grid-template-columns:repeat(2,1fr)}.jobs{grid-template-columns:1fr}.search{flex-direction:column}.search input,.search select,.search .btn{width:100%}}
</style>
</head>
<body>
<header>
  <div class="logo">Rozgar Jobs</div>
  <nav class="nav"><a href="#jobs">Jobs</a><a href="#categories">Categories</a><a href="#contact">Contact</a></nav>
</header>

<section class="hero">
  <h1>Apni Pasand Ki Job Dhundho</h1>
  <p>Latest Private, Government aur Work From Home Jobs ek jagah.</p>
  <div class="search">
    <input id="keyword" placeholder="Job title ya company">
    <input id="location" placeholder="Location">
    <select id="type"><option value="">Job Type</option><option>Full Time</option><option>Part Time</option><option>Work From Home</option></select>
    <button class="btn" onclick="searchJobs()">Search Jobs</button>
  </div>
</section>

<main class="container">
<section id="categories">
  <h2 class="section-title">Job Categories</h2>
  <div class="categories">
    <div class="cat">🏢<b>Private Jobs</b></div>
    <div class="cat">🏛️<b>Government Jobs</b></div>
    <div class="cat">💻<b>Work From Home</b></div>
    <div class="cat">🚚<b>Driver & Logistics</b></div>
  </div>
</section>

<section id="jobs">
  <h2 class="section-title">Latest Jobs</h2>
  <div class="jobs" id="jobList">
    <article class="job" data-key="driver logistics maruti gurgaon" data-location="gurgaon" data-type="Full Time">
      <h3>Driver / Logistics Executive</h3>
      <div class="meta">📍 Gurgaon &nbsp; | &nbsp; 🎓 10th / 12th</div>
      <div class="salary">₹20,000 – ₹25,000 / month</div>
      <div class="meta">Experience: 0–3 years</div><br>
      <button class="btn" onclick="apply('Driver / Logistics Executive')">Apply Now</button>
    </article>
    <article class="job" data-key="warehouse loading unloading" data-location="manesar" data-type="Full Time">
      <h3>Warehouse / Loading Staff</h3>
      <div class="meta">📍 Manesar &nbsp; | &nbsp; 🎓 10th Pass</div>
      <div class="salary">₹16,000 – ₹22,000 / month</div>
      <div class="meta">Experience: Freshers can apply</div><br>
      <button class="btn" onclick="apply('Warehouse / Loading Staff')">Apply Now</button>
    </article>
    <article class="job" data-key="computer operator data entry" data-location="gurgaon" data-type="Full Time">
      <h3>Computer Operator / Data Entry</h3>
      <div class="meta">📍 Gurgaon &nbsp; | &nbsp; 🎓 12th Pass</div>
      <div class="salary">₹15,000 – ₹22,000 / month</div>
      <div class="meta">Basic computer knowledge required</div><br>
      <button class="btn" onclick="apply('Computer Operator / Data Entry')">Apply Now</button>
    </article>
    <article class="job" data-key="work from home customer support" data-location="india" data-type="Work From Home">
      <h3>Customer Support - WFH</h3>
      <div class="meta">📍 Work From Home &nbsp; | &nbsp; 🎓 12th Pass</div>
      <div class="salary">₹14,000 – ₹20,000 / month</div>
      <div class="meta">Good communication skills</div><br>
      <button class="btn" onclick="apply('Customer Support - WFH')">Apply Now</button>
    </article>
  </div>
</section>
</main>

<footer id="contact">
  <h3>Rozgar Jobs</h3><p style="margin-top:8px;color:#98a2b3">Job seekers ke liye simple aur useful job portal.</p>
  <p style="margin-top:15px">Contact: your@email.com | WhatsApp: +91 XXXXX XXXXX</p>
</footer>

<script>
function searchJobs(){
 const k=document.getElementById('keyword').value.toLowerCase();
 const l=document.getElementById('location').value.toLowerCase();
 const t=document.getElementById('type').value;
 document.querySelectorAll('.job').forEach(j=>{
   const okK=!k||j.dataset.key.includes(k), okL=!l||j.dataset.location.includes(l)||j.dataset.key.includes(l), okT=!t||j.dataset.type===t;
   j.style.display=(okK&&okL&&okT)?'block':'none';
 });
}
function apply(job){
 alert('Apply Now: '+job+'\\n\\nIs demo website mein application form abhi connect nahi hai. Aap WhatsApp/Google Form/Database add kar sakte hain.');
}
</script>
</body>
</html>'''

(root/"index.html").write_text(html, encoding="utf-8")

zip_path = Path("/mnt/data/Rozgar_Jobs_Website.zip")
with zipfile.ZipFile(zip_path, "w", zipfile.ZIP_DEFLATED) as z:
    z.write(root/"index.html", "index.html")

print(f"Website ready: {root/'index.html'}")
print(f"ZIP ready: {zip_path}")

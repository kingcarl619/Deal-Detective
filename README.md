
!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Deal Detective — Vehicle Investigator</title>
<style>
:root{font-family:Inter,system-ui,-apple-system,Segoe UI,Roboto,Arial,sans-serif;color:#f4f7fb;background:#0b1220}
*{box-sizing:border-box}body{margin:0;background:radial-gradient(circle at 15% 0,#182b49 0,transparent 36%),#0b1220}
main{max-width:760px;margin:auto;padding:24px 16px 60px}
header{display:flex;align-items:center;gap:14px;margin-bottom:22px}
.logo{width:52px;height:52px;border-radius:16px;background:linear-gradient(135deg,#36a3ff,#1760d2);display:grid;place-items:center;font-size:27px;box-shadow:0 8px 28px #1675dc55}
h1{font-size:25px;line-height:1.1;margin:0;letter-spacing:.03em} .tag{color:#9bb2d0;font-size:12px;letter-spacing:.14em;margin-top:5px}
.panel{background:#111d30;border:1px solid #263b58;border-radius:18px;padding:18px;margin:14px 0;box-shadow:0 12px 30px #0002}
h2{font-size:17px;margin:0 0 14px}.muted{color:#9eb0c8;font-size:13px;line-height:1.5}
label{display:block;font-size:13px;color:#c6d4e6;margin:12px 0 6px}
input,select,textarea{width:100%;padding:12px;border-radius:10px;border:1px solid #38506f;background:#0b1627;color:#fff;font:inherit}
input[type=file]{padding:10px}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:12px}
button{border:0;border-radius:11px;background:#2387f4;color:white;padding:13px 16px;font-weight:700;font-size:14px;cursor:pointer;width:100%;margin-top:14px}
button.secondary{background:#243650;border:1px solid #405675}
button:disabled{opacity:.55;cursor:wait}
.preview{display:none;max-width:100%;max-height:300px;border-radius:12px;margin-top:12px;object-fit:contain;background:#07101d}
.result{display:none;border-radius:14px;padding:15px;background:#0b1627;border:1px solid #38506f;margin-top:14px;line-height:1.55}
.good{color:#62dfa0}.warn{color:#ffc86b}.bad{color:#ff8585}
ul{padding-left:19px;color:#c4d2e4;line-height:1.65}
footer{color:#8194ae;text-align:center;font-size:12px;margin-top:22px}
@media(max-width:520px){.grid{grid-template-columns:1fr}main{padding:18px 12px 42px}}
</style>
</head>
<body>
<main>
<header><div class="logo">🔎</div><div><h1>DEAL DETECTIVE</h1><div class="tag">INVESTIGATE BEFORE YOU BUY</div></div></header>
<div class="panel">
<h2>1 · Add a vehicle listing</h2>
<p class="muted">Upload a screenshot or vehicle photo as a reference. This early build previews the image; listing details are entered below. Automatic text extraction will be added in a later version.</p>
<label for="photo">Listing photo or screenshot</label>
<input id="photo" type="file" accept="image/*">
<img id="preview" class="preview" alt="Selected listing preview">
<div class="grid">
<div><label for="year">Year</label><input id="year" inputmode="numeric" placeholder="2012"></div>
<div><label for="make">Make</label><input id="make" placeholder="Ford"></div>
<div><label for="model">Model</label><input id="model" placeholder="F-150"></div>
<div><label for="mileage">Mileage</label><input id="mileage" inputmode="numeric" placeholder="150000"></div>
<div><label for="asking">Asking price ($)</label><input id="asking" inputmode="decimal" placeholder="4500"></div>
<div><label for="condition">Condition</label><select id="condition"><option>Good</option><option>Excellent</option><option>Fair</option><option>Poor</option></select></div>
</div>
</div>
<div class="panel">
<h2>2 · Investigate the VIN</h2>
<p class="muted">Enter the 17-character Vehicle Identification Number. Deal Detective will query the U.S. National Highway Traffic Safety Administration's public VIN decoder when you press the button. A VIN decode does not provide accident, ownership, lien, or complete title history.</p>
<label for="vin">Vehicle Identification Number (VIN)</label>
<input id="vin" maxlength="17" autocapitalize="characters" placeholder="Enter 17-character VIN">
<button id="decode">Decode VIN</button>
<div id="vinResult" class="result" aria-live="polite"></div>
</div>
<div class="panel">
<h2>3 · Build your investigation checklist</h2>
<div class="muted">Before paying, verify these items independently:</div>
<ul>
<li>Match the VIN on the dashboard, door label, and title.</li>
<li>Check title status and any brand (salvage, rebuilt, flood).</li>
<li>Review a vehicle-history report and open recalls.</li>
<li>Arrange an independent pre-purchase inspection.</li>
<li>Test drive the vehicle and verify the seller has authority to sell it.</li>
</ul>
<button id="report">Create my buyer checklist</button>
<div id="checkResult" class="result"></div>
</div>
<footer>DEAL DETECTIVE · EARLY MVP BUILD · Not an appraisal or vehicle-history report</footer>
</main>
<script>
const photo=document.getElementById('photo'),preview=document.getElementById('preview');
let imageUrl=null;
photo.addEventListener('change',()=>{
 if(imageUrl) URL.revokeObjectURL(imageUrl);
 const file=photo.files&&photo.files[0];
 if(!file){preview.style.display='none';return;}
 imageUrl=URL.createObjectURL(file);preview.src=imageUrl;preview.style.display='block';
});
const vinInput=document.getElementById('vin');
vinInput.addEventListener('input',()=>{vinInput.value=vinInput.value.toUpperCase().replace(/[^A-HJ-NPR-Z0-9]/g,'').slice(0,17)});
document.getElementById('decode').addEventListener('click',async()=>{
 const vin=vinInput.value.trim(),out=document.getElementById('vinResult'),btn=document.getElementById('decode');
 out.style.display='block';
 if(!/^[A-HJ-NPR-Z0-9]{17}$/.test(vin)){out.innerHTML='<span class="warn">Please enter a valid 17-character VIN. The letters I, O and Q are not used.</span>';return;}
 btn.disabled=true;btn.textContent='Decoding…';out.textContent='Contacting the public NHTSA VIN decoder…';
 try{
  const res=await fetch('https://vpic.nhtsa.dot.gov/api/vehicles/DecodeVinValuesExtended/'+encodeURIComponent(vin)+'?format=json');
  if(!res.ok) throw new Error('The VIN service did not respond.');
  const data=await res.json(),v=data.Results&&data.Results[0];
  if(!v) throw new Error('No decode result was returned.');
  const fields=[['Year',v.ModelYear],['Make',v.Make],['Model',v.Model],['Body style',v.BodyClass],['Vehicle type',v.VehicleType],['Engine', [v.DisplacementL,v.EngineCylinders,v.FuelTypePrimary].filter(Boolean).join(' · ')],['Plant',v.PlantCity&&v.PlantState? v.PlantCity+', '+v.PlantState : v.PlantCountry]];
  const rows=fields.filter(x=>x[1]).map(x=>`<div><b>${x[0]}:</b> ${String(x[1]).replace(/[&<>"]/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]))}</div>`).join('');
  out.innerHTML='<div class="good"><b>VIN decoded</b></div>'+rows+'<p class="muted">This is manufacturer-reported decode information, not proof of ownership, title status, mileage, accident history, or condition. Confirm all details against the physical vehicle and documents.</p>';
 }catch(e){out.innerHTML='<span class="warn">Could not complete the online VIN lookup: '+String(e.message).replace(/[&<>"]/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]))+'. Check your internet connection and try again.</span>';}
 finally{btn.disabled=false;btn.textContent='Decode VIN';}
});
document.getElementById('report').addEventListener('click',()=>{
 const val=id=>document.getElementById(id).value.trim();
 const out=document.getElementById('checkResult');
 out.style.display='block';
 const lines=[['Vehicle',[val('year'),val('make'),val('model')].filter(Boolean).join(' ')||'Not entered'],['Mileage',val('mileage')||'Not entered'],['Asking price',val('asking')?'$'+val('asking'):'Not entered'],['Photo attached',photo.files&&photo.files[0]?'Yes':'No']];
 out.innerHTML='<b>Buyer checklist</b>'+lines.map(x=>`<div>${x[0]}: ${x[1].replace(/[&<>"]/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]))}</div>`).join('')+'<p class="muted">Next: verify title, history, recalls, seller identity, and independent inspection before purchase.</p>';
});
</script>
</body>
</html>
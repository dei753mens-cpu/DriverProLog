<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Driver Pro Log | Pro Edition</title>
    <style>
        :root { 
            --primary: #1e293b; --accent: #2563eb; --ot: #ea580c; --warning: #dc2626; --bg: #f1f5f9; 
            --card-bg: white; --text-main: #334155; --text-label: #64748b; --border: #cbd5e1; --input-bg: white;
        }
        [data-theme="dark"] {
            --primary: #0f172a; --accent: #3b82f6; --bg: #020617; --card-bg: #1e293b; 
            --text-main: #f1f5f9; --text-label: #94a3b8; --border: #334155; --input-bg: #0f172a;
        }

        * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
        html, body { width: 100%; overflow-x: hidden; margin: 0; padding: 0; background: var(--bg); font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; color: var(--text-main); transition: background 0.3s ease; }
        .container { width: 95%; max-width: 1100px; margin: 0 auto; padding: 10px 0; }

        /* CARDS */
        .card { background: var(--card-bg); padding: 15px; border-radius: 12px; box-shadow: 0 2px 4px rgba(0,0,0,0.05); margin-bottom: 15px; border: 1px solid var(--border); }
        h2 { margin: 0 0 15px 0; font-size: 1rem; color: var(--accent); text-transform: uppercase; letter-spacing: 0.5px; }
        label { display: block; font-size: 0.65rem; font-weight: 800; margin-bottom: 4px; color: var(--text-label); text-transform: uppercase; }
        input, textarea { width: 100%; padding: 10px; border: 1px solid var(--border); border-radius: 8px; background: var(--input-bg); color: var(--text-main); margin-bottom: 10px; font-size: 16px; }
        .row-flex { display: flex; gap: 8px; margin-bottom: 8px; }
        .btn-plus { background: var(--border); width: 40px; color: var(--accent); font-weight: bold; border-radius: 8px; border: none; cursor: pointer; }
        .filter-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(140px, 1fr)); gap: 10px; margin-bottom: 10px; }

        /* BUTTONS */
        .btn { border: none; border-radius: 8px; padding: 12px; font-weight: bold; cursor: pointer; display: inline-flex; align-items: center; justify-content: center; transition: 0.2s; text-decoration: none; }
        .btn-main { background: var(--accent); color: white; width: 100%; font-size: 1rem; }
        .btn-alt { background: var(--primary); color: white; font-size: 0.7rem; padding: 6px 10px; min-width: 70px; }

        /* STATS */
        .stats-grid { display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 8px; margin-bottom: 15px; position: sticky; top: 0; z-index: 10; background: var(--bg); padding: 5px 0; }
        .stat-card { background: var(--card-bg); border-bottom: 3px solid var(--accent); padding: 10px; border-radius: 8px; text-align: center; box-shadow: 0 2px 4px rgba(0,0,0,0.1); }
        .stat-card small { font-size: 0.6rem; text-transform: uppercase; color: var(--text-label); display: block; }
        .stat-card b { font-size: 0.9rem; color: var(--text-main); }

        /* TABLES & THEME FIXES */
        .table-wrap { width: 100%; overflow-x: auto; }
        table { width: 100%; border-collapse: collapse; font-size: 0.85rem; color: var(--text-main); }
        th { background: var(--card-bg); padding: 12px; text-align: left; color: var(--text-label); font-size: 0.7rem; text-transform: uppercase; border-bottom: 2px solid var(--border); }
        td { padding: 12px; border-bottom: 1px solid var(--border); vertical-align: top; }
        
        /* TAGS & INDICATORS */
        .note-indicator { display: inline-flex; align-items: center; justify-content: center; background: #fef08a; color: #854d0e; font-size: 0.7rem; padding: 2px 4px; border-radius: 4px; margin-left: 6px; border: 1px solid #facc15; }
        [data-theme="dark"] .note-indicator { background: #422006; color: #fde047; border-color: #713f12; }
        
        .ot-tag { color: var(--ot); font-weight: bold; font-size: 0.7rem; background: #fff7ed; padding: 2px 5px; border-radius: 4px; }
        [data-theme="dark"] .ot-tag { background: #2d1606; }

        .asset-tag { display: inline-block; padding: 2px 6px; border-radius: 4px; font-family: monospace; font-size: 0.7rem; margin: 2px 2px 0 0; border: 1px solid var(--border); font-weight: bold; }
        .v-tag { background: #e0f2fe; color: #0369a1; }
        .t-tag { background: #fef3c7; color: #92400e; }
        .l-tag { background: #f1f5f9; color: #475569; }
        
        [data-theme="dark"] .v-tag { background: #0c4a6e; color: #e0f2fe; }
        [data-theme="dark"] .t-tag { background: #78350f; color: #fef3c7; }
        [data-theme="dark"] .l-tag { background: #334155; color: #f1f5f9; }

        /* MOBILE OVERRIDES */
        @media (max-width: 768px) {
            thead { display: none; }
            tr { display: block; background: var(--card-bg); border: 1px solid var(--border); border-radius: 10px; margin-bottom: 10px; padding: 12px; }
            td { display: block; border: none; padding: 4px 0; text-align: left; width: 100%; }
            td:last-child { text-align: right; border-top: 1px solid var(--border); margin-top: 8px; padding-top: 8px; font-size: 1.1rem; }
            td:before { content: attr(data-label); font-weight: 800; color: var(--text-label); font-size: 0.65rem; text-transform: uppercase; display: block; }
        }
        .hidden { display: none; }
    </style>
</head>
<body>
<div class="container">
    <!-- HEADER -->
    <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 10px;">
        <h1 style="font-size: 1.1rem; margin:0;">DriverPro<span style="color: var(--accent);">Log</span></h1>
        <div style="display:flex; gap:5px;">
            <button onclick="exportData()" class="btn btn-alt">💾 SAVE</button>
            <button onclick="document.getElementById('fileIn').click()" class="btn btn-alt">📂 LOAD</button>
            <input type="file" id="fileIn" class="hidden" onchange="importData(this)">
            <button onclick="toggleTheme()" style="background:none; border:none; font-size:1.2rem; cursor:pointer;" id="themeBtn">🌙</button>
        </div>
    </div>

    <!-- ENTRY FORM -->
    <div class="card">
        <h2 id="formTitle">Add Shift</h2>
        <input type="hidden" id="editIndex" value="-1">
        <div class="filter-grid">
            <div><label>Date</label><input type="date" id="date"></div>
            <div><label>Start</label><input type="time" id="start" value="06:00"></div>
            <div><label>End</label><input type="time" id="end"></div>
        </div>
        <div class="filter-grid">
            <div id="vGroup"><label>Vehicles</label><div class="row-flex"><input type="text" class="v-in" placeholder="Reg"><button class="btn-plus" onclick="addIn('vGroup','v-in')">+</button></div></div>
            <div id="tGroup"><label>Trailers</label><div class="row-flex"><input type="text" class="t-in" placeholder="No."><button class="btn-plus" onclick="addIn('tGroup','t-in')">+</button></div></div>
        </div>
        <div id="lGroup"><label>Route</label><div class="row-flex"><input type="text" class="l-in" placeholder="Site"><button class="btn-plus" onclick="addIn('lGroup','l-in')">+</button></div></div>
        <textarea id="notes" rows="1" placeholder="Notes (Add 'BH' for Bank Hol)"></textarea>
        <button class="btn btn-main" id="saveBtn" onclick="save()">Save Entry</button>
        <button class="btn hidden" id="cancelBtn" onclick="resetForm()" style="width:100%; margin-top:8px; background:var(--border);">Cancel Edit</button>
    </div>

    <!-- NAV -->
    <div style="background: var(--primary); color: white; padding: 12px; border-radius: 12px; margin-bottom: 15px;">
        <div style="display: flex; justify-content: space-between; align-items: center;">
            <button class="btn" style="background:rgba(255,255,255,0.1); color:white; padding:5px 15px;" onclick="changeWeek(-1)">◀</button>
            <div onclick="toggleRangeBox()" style="text-align: center; cursor: pointer; flex-grow: 1; display: flex; align-items: center; justify-content: center; gap: 8px;">
                <b id="weekDisplay" style="font-size: 0.85rem; border-bottom: 1px dashed rgba(255,255,255,0.5);">Tap to Search</b>
                <span style="font-size: 0.9rem;">🔍</span>
            </div>
            <button class="btn" style="background:rgba(255,255,255,0.1); color:white; padding:5px 15px;" onclick="changeWeek(1)">▶</button>
        </div>
        <div id="customRangeBox" class="hidden" style="background: rgba(255,255,255,0.05); padding: 10px; border-radius: 8px; margin-top: 10px; border: 1px dashed rgba(255,255,255,0.3);">
            <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-bottom: 10px;">
                <div><label style="color:white">From</label><input type="date" id="searchFrom" style="margin:0"></div>
                <div><label style="color:white">To</label><input type="date" id="searchTo" style="margin:0"></div>
            </div>
            <div style="display: flex; gap: 5px;">
                <button onclick="applySearchRange()" style="background: var(--accent); color:white; border:none; border-radius:5px; padding:8px; flex:1; font-weight:bold;">Search</button>
                <button onclick="resetToWeek()" style="background: rgba(255,255,255,0.2); color:white; border:none; border-radius:5px; padding:8px; flex:1; font-weight:bold;">Reset</button>
            </div>
        </div>
        <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-top:12px;">
            <button onclick="emailSummary()" style="background: var(--accent); border:none; color:white; padding:8px; border-radius:6px; font-size:0.75rem; font-weight:bold;">📧 Email</button>
            <button onclick="downloadCSV()" style="background: #10b981; border:none; color:white; padding:8px; border-radius:6px; font-size:0.75rem; font-weight:bold;">📊 CSV</button>
        </div>
    </div>
    
    <!-- STATS -->
    <div class="stats-grid">
        <div class="stat-card"><small>Hrs</small><b id="viewHrs">0.00</b></div>
        <div class="stat-card" style="border-color: var(--ot);"><small>OT</small><b id="viewOT">0.00</b></div>
        <div class="stat-card" style="border-color: #10b981;"><small>Pay</small><b id="viewPay" style="color:#10b981">£0</b></div>
    </div>

    <!-- LOG BODY -->
    <div class="table-wrap">
        <table>
            <thead>
                <tr>
                    <th>Date</th><th>Duty</th><th>Hours</th><th>Assets</th><th>Actions</th><th style="text-align:right">Pay</th>
                </tr>
            </thead>
            <tbody id="logBody"></tbody>
        </table>
    </div>
</div>

<script>
    let shifts = JSON.parse(localStorage.getItem('proLogs')) || [];
    let weekOffset = 0;
    let customRange = null;

    function calculatePay(s, weeklyHrsBefore) {
        const isBH = (s.n || "").toUpperCase().includes("BH");
        const start = new Date(`${s.d}T${s.s}`);
        let end = new Date(`${s.d}T${s.e}`);
        if (end <= start) end.setDate(end.getDate() + 1);
        let totalPay = 0, otMin = 0, current = new Date(start), shiftHrs = 0;
        const DAILY_OT_LIMIT = 9.25; const WEEKLY_OT_LIMIT = 46.25;
        while (current < end) {
            const day = current.getDay(); const hour = current.getHours();
            const isWknd = (day === 0 || day === 6); const isNight = (hour >= 22 || hour < 6);
            const isOT = (shiftHrs >= DAILY_OT_LIMIT) || (weeklyHrsBefore + shiftHrs >= WEEKLY_OT_LIMIT);
            if (isOT) otMin++;
            let rate = 19.42;
            if (isBH) { rate = isNight ? 33.99 : 29.13; }
            else if (isWknd) { rate = isOT ? 35.54 : 25.83; }
            else { rate = isOT ? (isNight ? 33.99 : 29.13) : (isNight ? 24.28 : 19.42); }
            totalPay += (rate / 60); current.setMinutes(current.getMinutes() + 1); shiftHrs += (1/60);
        }
        return { pay: totalPay, ot: otMin / 60 };
    }

    function save() {
        const d = document.getElementById('date').value, s = document.getElementById('start').value, e = document.getElementById('end').value;
        if(!d || !s || !e) return alert("Fill required fields.");
        const shift = { d, s, e, n: document.getElementById('notes').value,
            v: Array.from(document.querySelectorAll('.v-in')).map(i=>i.value).filter(x=>x),
            t: Array.from(document.querySelectorAll('.t-in')).map(i=>i.value).filter(x=>x),
            l: Array.from(document.querySelectorAll('.l-in')).map(i=>i.value).filter(x=>x)
        };
        let d1 = new Date(`${shift.d}T${shift.s}`), d2 = new Date(`${shift.d}T${shift.e}`);
        if(d2 <= d1) d2.setDate(d2.getDate()+1);
        shift.h = ((d2-d1)/3600000).toFixed(2);
        const idx = document.getElementById('editIndex').value;
        if(idx === "-1") shifts.push(shift); else shifts[idx] = shift;
        localStorage.setItem('proLogs', JSON.stringify(shifts));
        resetForm(); updateUI();
    }

    function updateUI() {
        const body = document.getElementById('logBody'); body.innerHTML = "";
        shifts.sort((a,b) => new Date(a.d) - new Date(b.d));
        let runningWkHrs = 0, lastMon = "", wkPay = 0, wkHrs = 0, wkOT = 0;
        const range = customRange || getWeekRange(weekOffset);
        document.getElementById('weekDisplay').innerText = `${range.start.toLocaleDateString('en-GB')} - ${range.end.toLocaleDateString('en-GB')}`;
        
        shifts.forEach((s, i) => {
            const sDate = new Date(s.d);
            const mon = getMon(sDate).toDateString();
            if(mon !== lastMon) { runningWkHrs = 0; lastMon = mon; }
            const m = calculatePay(s, runningWkHrs);
            runningWkHrs += parseFloat(s.h);

            if(sDate >= range.start && sDate <= range.end) {
                wkPay += m.pay; wkHrs += parseFloat(s.h); wkOT += m.ot;
                const r = body.insertRow(0);
                let assets = '';
                if(s.v.length) assets += `<div><b>V:</b> ${s.v.map(v => `<span class="asset-tag v-tag">${v}</span>`).join('')}</div>`;
                if(s.t.length) assets += `<div><b>T:</b> ${s.t.map(t => `<span class="asset-tag t-tag">${t}</span>`).join('')}</div>`;
                if(s.l.length) assets += `<div><b>R:</b> ${s.l.map(l => `<span class="asset-tag l-tag">${l}</span>`).join(' > ')}</div>`;
                const noteIcon = s.n ? `<span class="note-indicator" title="${s.n}">📝</span>` : '';
                r.innerHTML = `
                    <td data-label="Date"><b>${s.d.split('-').reverse().join('/')}</b>${noteIcon}</td>
                    <td data-label="Duty">${s.s}-${s.e}</td>
                    <td data-label="Hours">${s.h}h ${m.ot > 0 ? '<span class="ot-tag">OT: '+m.ot.toFixed(2)+'</span>' : ''}</td>
                    <td data-label="Assets">${assets}</td>
                    <td data-label="Actions">
                        <button class="btn" style="background:var(--bg); color:var(--accent); padding:5px 10px; font-size:0.7rem;" onclick="editShift(${i})">✏️</button>
                        <button class="btn" style="background:#fee2e2; color:var(--warning); padding:5px 10px; font-size:0.7rem;" onclick="deleteShift(${i})">🗑️</button>
                    </td>
                    <td style="color:#10b981; font-weight:bold; text-align:right;">£${m.pay.toFixed(2)}</td>`;
            }
        });
        document.getElementById('viewHrs').innerText = wkHrs.toFixed(2);
        document.getElementById('viewOT').innerText = wkOT.toFixed(2);
        document.getElementById('viewPay').innerText = "£" + wkPay.toFixed(2);
    }

    function toggleRangeBox() { document.getElementById('customRangeBox').classList.toggle('hidden'); }
    function applySearchRange() {
        const from = document.getElementById('searchFrom').value, to = document.getElementById('searchTo').value;
        if(!from || !to) return alert("Select both dates");
        customRange = { start: new Date(from), end: new Date(to) };
        customRange.start.setHours(0,0,0,0); customRange.end.setHours(23,59,59);
        updateUI();
    }
    function resetToWeek() { customRange = null; weekOffset = 0; toggleRangeBox(); updateUI(); }
    function getMon(d) { d = new Date(d); let day = d.getDay(), diff = d.getDate() - day + (day == 0 ? -6:1); return new Date(d.setDate(diff)); }
    function getWeekRange(off) {
        let d = new Date(); d.setDate(d.getDate() + (off * 7));
        let start = getMon(d); start.setHours(0,0,0,0);
        let end = new Date(start); end.setDate(end.getDate()+6); end.setHours(23,59,59);
        return {start, end};
    }
    function changeWeek(v) { customRange = null; weekOffset += v; updateUI(); }
    function deleteShift(i) { if(confirm("Delete?")) { shifts.splice(i,1); localStorage.setItem('proLogs', JSON.stringify(shifts)); updateUI(); } }
    function addIn(gid, cls, val='') {
        const group = document.getElementById(gid); const d = document.createElement('div'); d.className = 'row-flex';
        d.innerHTML = `<input type="text" class="${cls}" value="${val}"><button class="btn-plus" onclick="this.parentElement.remove()">-</button>`;
        group.appendChild(d);
    }
    function resetForm() {
        document.getElementById('editIndex').value = "-1";
        document.getElementById('date').value = new Date().toISOString().split('T')[0];
        document.getElementById('notes').value = "";
        document.getElementById('formTitle').innerText = "Add Shift";
        document.getElementById('cancelBtn').classList.add('hidden');
        ['vGroup','tGroup','lGroup'].forEach(id => {
            const l = id === 'vGroup' ? 'Vehicles' : id === 'tGroup' ? 'Trailers' : 'Route';
            document.getElementById(id).innerHTML = `<label>${l}</label><div class="row-flex"><input type="text" class="${id[0]+'-in'}" placeholder="..."><button class="btn-plus" onclick="addIn('${id}','${id[0]+'-in'}')">+</button></div>`;
        });
    }
    function editShift(i) {
        const s = shifts[i]; document.getElementById('editIndex').value = i;
        document.getElementById('date').value = s.d; document.getElementById('start').value = s.s; document.getElementById('end').value = s.e;
        document.getElementById('notes').value = s.n || "";
        document.getElementById('formTitle').innerText = "Edit Entry";
        ['vGroup','tGroup','lGroup'].forEach(id => {
            const key = id[0]; document.getElementById(id).innerHTML = `<label>${id==='vGroup'?'Vehicles':id==='tGroup'?'Trailers':'Route'}</label>`;
            if(s[key]?.length) s[key].forEach(val => addIn(id, key+'-in', val)); else addIn(id, key+'-in');
        });
        document.getElementById('cancelBtn').classList.remove('hidden');
        window.scrollTo({top: 0, behavior: 'smooth'});
    }
    function exportData() {
        const blob = new Blob([JSON.stringify(shifts)], {type: 'application/json'});
        const a = document.createElement('a'); a.href = URL.createObjectURL(blob); a.download = 'driver_logs.json'; a.click();
    }
    function importData(input) {
        const reader = new FileReader();
        reader.onload = () => { shifts = JSON.parse(reader.result); localStorage.setItem('proLogs', JSON.stringify(shifts)); updateUI(); };
        reader.readAsText(input.files[0]);
    }
    function toggleTheme() {
        const isDark = document.body.getAttribute('data-theme') === 'dark';
        document.body.setAttribute('data-theme', isDark ? '' : 'dark');
        localStorage.setItem('theme', isDark ? 'light' : 'dark');
        document.getElementById('themeBtn').innerText = isDark ? '🌙' : '☀️';
    }
    function downloadCSV() {
        const range = customRange || getWeekRange(weekOffset);
        let csv = "Date,Start,End,Duration,OT,Gross,Vehicles,Trailers,Route,Notes\n";
        let runningWkHrs = 0, lastMon = "";
        shifts.sort((a,b) => new Date(a.d) - new Date(b.d)).forEach(s => {
            const sDate = new Date(s.d); const mon = getMon(sDate).toDateString();
            if(mon !== lastMon) { runningWkHrs = 0; lastMon = mon; }
            const m = calculatePay(s, runningWkHrs); runningWkHrs += parseFloat(s.h);
            if(sDate >= range.start && sDate <= range.end) {
                csv += `${s.d},${s.s},${s.e},${s.h},${m.ot.toFixed(2)},${m.pay.toFixed(2)},"${s.v.join('|')}","${s.t.join('|')}","${s.l.join(' > ')}","${s.n || ''}"\n`;
            }
        });
        const blob = new Blob([csv], { type: 'text/csv' });
        const a = document.createElement('a'); a.href = URL.createObjectURL(blob); a.download = `DriverLog.csv`; a.click();
    }
    function emailSummary() {
        const range = customRange || getWeekRange(weekOffset);
        let body = `REPORT: ${range.start.toLocaleDateString('en-GB')} to ${range.end.toLocaleDateString('en-GB')}\n\n`;
        let runningWkHrs = 0, lastMon = "";
        shifts.sort((a,b) => new Date(a.d) - new Date(b.d)).forEach(s => {
            const sDate = new Date(s.d); const mon = getMon(sDate).toDateString();
            if(mon !== lastMon) { runningWkHrs = 0; lastMon = mon; }
            const m = calculatePay(s, runningWkHrs); runningWkHrs += parseFloat(s.h);
            if(sDate >= range.start && sDate <= range.end) {
                body += `${s.d.split('-').reverse().join('/')} | ${s.s}-${s.e} | Pay: £${m.pay.toFixed(2)}\n`;
            }
        });
        window.location.href = `mailto:?subject=Driver Log Report&body=${encodeURIComponent(body)}`;
    }
    window.onload = () => {
        if(localStorage.getItem('theme') === 'dark') {
            document.body.setAttribute('data-theme', 'dark');
            document.getElementById('themeBtn').innerText = '☀️';
        }
        resetForm(); updateUI();
    };
</script>
</body>
</html>

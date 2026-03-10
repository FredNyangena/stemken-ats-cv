import os, io, zipfile, uuid
from flask import Flask, render_template_string, request, session, jsonify, send_file
from docx import Document

app = Flask(__name__)
app.secret_key = os.getenv('SECRET_KEY', 'stemken-ats-2026')

# --- CONFIG ---
ADMIN_PASSWORD = os.getenv('ADMIN_PASSWORD', 'admin123') 
WHATSAPP_NUMBER = "254700000000" 
PAYBILL, ACCOUNT = "303030", "2045566121"
PRICING = {1: 700, 2: 1200, 3: 2000, 5: 3500}
TEMPLATES = [{"id": i, "name": n} for i, n in enumerate(["Classic", "Modern", "Technical", "Compact", "Executive"])]
manual_db = {}

# --- HTML ---
LAYOUT = """
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8"><meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ATS Compliant CVs | Stemken Logistics</title>
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css">
    <style>body{background:#f8f9fa;} .hero{background:#004a99;color:white;padding:40px 0;}</style>
</head>
<body>
    <div class="hero text-center"><h1>ATS COMPLIANT CVs</h1></div>
    <div class="container mt-4">{{ content | safe }}</div>
</body>
</html>
"""

INDEX_HTML = """
<div class="card p-4 mx-auto" style="max-width: 600px;">
    <form method="POST">
        <input type="text" name="name" class="form-control mb-2" placeholder="Full Name" required>
        <input type="email" name="email" class="form-control mb-2" placeholder="Email" required>
        <textarea name="summary" class="form-control mb-2" placeholder="Professional Summary"></textarea>
        <button type="submit" class="btn btn-primary w-100">Next: Pick Templates</button>
    </form>
</div>
"""

PREVIEW_HTML = """
<div class="text-center">
    <div class="row row-cols-2 g-2">
        {% for t in templates %}
        <div class="col"><div class="card p-2"><small>{{ t.name }}</small><input type="checkbox" class="template-select mx-auto" value="{{ t.id }}"></div></div>
        {% endfor %}
    </div>
    <div class="card p-4 mt-4 border-primary shadow mx-auto" style="max-width: 450px;">
        <h4 class="text-primary">Total: KES <span id="total">0</span></h4>
        <p>Pay to Paybill: <b>303030</b> | Acc: <b>2045566121</b></p>
        <input type="text" id="m_code" class="form-control mb-2 text-center" placeholder="Paste M-PESA Code">
        <button onclick="submitCode()" class="btn btn-success w-100">Verify & Download</button>
    </div>
</div>
<script>
    const pr = {1: 700, 2: 1200, 3: 2000, 5: 3500};
    document.querySelectorAll('.template-select').forEach(i => i.onchange = () => {
        const count = document.querySelectorAll('.template-select:checked').length;
        document.getElementById('total').innerText = pr[count] || 0;
    });
    function submitCode() {
        const code = document.getElementById('m_code').value;
        const selected = Array.from(document.querySelectorAll('.template-select:checked')).map(c => c.value);
        if(!pr[selected.length]) return alert("Select templates!");
        fetch('/submit-code', {
            method: 'POST',
            headers: {'Content-Type': 'application/json'},
            body: JSON.stringify({code: code.toUpperCase(), selected: selected})
        }).then(r => r.json()).then(data => { window.location.href = '/waiting/' + data.id; });
    }
</script>
"""

@app.route('/', methods=['GET', 'POST'])
def index():
    if request.method == 'POST':
        session['cv_data'] = request.form.to_dict()
        return render_template_string(LAYOUT, content=render_template_string(PREVIEW_HTML, templates=TEMPLATES))
    return render_template_string(LAYOUT, content=INDEX_HTML)

@app.route('/submit-code', methods=['POST'])
def submit_code():
    data = request.get_json(); uid = str(uuid.uuid4())
    manual_db[uid] = {'code': data['code'], 'status': 'pending', 'data': session.get('cv_data'), 'selected': data['selected']}
    return jsonify({'id': uid})

@app.route('/waiting/<uid>')
def waiting(uid):
    item = manual_db.get(uid)
    html = f'<div class="text-center mt-5"><h3>Verifying {item["code"]}</h3><p>Please wait for staff approval...</p></div>'
    html += f'<script>setInterval(()=>{{fetch("/check-status/{uid}").then(r=>r.json()).then(s=>{{if(s.status==="completed")window.location.href="/download/{uid}";}});}},5000);</script>'
    return render_template_string(LAYOUT, content=html)

@app.route('/check-status/<uid>')
def check_status(uid): return jsonify({'status': manual_db.get(uid, {}).get('status')})

@app.route('/admin')
def admin():
    if request.args.get('pw') != ADMIN_PASSWORD: return 'Unauthorized', 401
    html = '<h3>Admin Approval</h3><table class="table">{% for id, i in db.items() if i.status=="pending" %}<tr><td>{{i.code}}</td><td><a href="/approve/{{id}}?pw={{pw}}" class="btn btn-success">Approve</a></td></tr>{% endfor %}</table>'
    return render_template_string(LAYOUT, content=render_template_string(html, db=manual_db, pw=request.args.get('pw')))

@app.route('/approve/<uid>')
def approve(uid):
    if request.args.get('pw') == ADMIN_PASSWORD: manual_db[uid]['status'] = 'completed'
    return f'<script>window.location.href="/admin?pw={ADMIN_PASSWORD}";</script>'

@app.route('/download/<uid>')
def download(uid):
    item = manual_db.get(uid)
    if not item or item['status'] != 'completed': return "Unauthorized", 403
    doc = Document(); doc.add_heading(item['data']['name'], 0)
    buf = io.BytesIO(); doc.save(buf); buf.seek(0)
    return send_file(buf, as_attachment=True, download_name="CV.docx")

if __name__ == '__main__':
    app.run(debug=True)
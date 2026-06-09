import os, sqlite3, secrets
from datetime import date, datetime, timedelta
from functools import wraps
from flask import Flask, render_template, request, redirect, url_for, session, flash, send_file, abort
from werkzeug.security import generate_password_hash, check_password_hash

APP_NAME = "Containercare timeregistrering"
COMPANY = "Container Care"
DATA_DIR = os.environ.get("DATA_DIR", "/var/data")
os.makedirs(DATA_DIR, exist_ok=True)
DB_PATH = os.path.join(DATA_DIR, "containercare.sqlite3")

app = Flask(__name__)
app.secret_key = os.environ.get("SECRET_KEY", secrets.token_hex(32))


def db():
    con = sqlite3.connect(DB_PATH)
    con.row_factory = sqlite3.Row
    return con


def init_db():
    con = db(); cur = con.cursor()
    cur.executescript('''
    CREATE TABLE IF NOT EXISTS users (
      id INTEGER PRIMARY KEY AUTOINCREMENT,
      username TEXT UNIQUE NOT NULL,
      name TEXT NOT NULL,
      password_hash TEXT NOT NULL,
      role TEXT NOT NULL DEFAULT 'user',
      active INTEGER NOT NULL DEFAULT 1,
      must_change_password INTEGER NOT NULL DEFAULT 1,
      created_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP
    );
    CREATE TABLE IF NOT EXISTS time_entries (
      id INTEGER PRIMARY KEY AUTOINCREMENT,
      user_id INTEGER NOT NULL,
      work_date TEXT NOT NULL,
      clock_in TEXT,
      clock_out TEXT,
      break_minutes INTEGER NOT NULL DEFAULT 0,
      overtime50_start TEXT,
      overtime50_end TEXT,
      overtime100_start TEXT,
      overtime100_end TEXT,
      note TEXT,
      created_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP,
      updated_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP,
      UNIQUE(user_id, work_date),
      FOREIGN KEY(user_id) REFERENCES users(id)
    );
    ''')
    cur.execute("SELECT COUNT(*) FROM users WHERE role='admin'")
    if cur.fetchone()[0] == 0:
        cur.execute("INSERT INTO users(username,name,password_hash,role,must_change_password) VALUES(?,?,?,?,0)",
                    ("admin", "Administrator", generate_password_hash(os.environ.get("ADMIN_PASSWORD", "admin1234")), "admin"))
    con.commit(); con.close()


def current_user():
    if 'user_id' not in session: return None
    con = db(); u = con.execute("SELECT * FROM users WHERE id=? AND active=1", (session['user_id'],)).fetchone(); con.close()
    return u


def login_required(f):
    @wraps(f)
    def wrap(*args, **kwargs):
        if not current_user(): return redirect(url_for('login'))
        return f(*args, **kwargs)
    return wrap


def admin_required(f):
    @wraps(f)
    def wrap(*args, **kwargs):
        u = current_user()
        if not u or u['role'] != 'admin': abort(403)
        return f(*args, **kwargs)
    return wrap


def parse_time(t):
    if not t: return None
    return datetime.strptime(t, "%H:%M")


def duration_hours(start, end):
    s, e = parse_time(start), parse_time(end)
    if not s or not e or e <= s: return 0.0
    return (e-s).seconds / 3600


def period_for(d: date):
    if d.day >= 21:
        start = date(d.year, d.month, 21)
        y, m = (d.year + (d.month == 12), 1 if d.month == 12 else d.month + 1)
        end = date(y, m, 20)
    else:
        y, m = (d.year - 1, 12) if d.month == 1 else (d.year, d.month - 1)
        start = date(y, m, 21)
        end = date(d.year, d.month, 20)
    return start, end


def dates_between(start, end):
    days=[]; d=start
    while d <= end:
        days.append(d); d += timedelta(days=1)
    return days


def entries_for(user_id, start, end):
    con=db()
    rows=con.execute("SELECT * FROM time_entries WHERE user_id=? AND work_date BETWEEN ? AND ? ORDER BY work_date", (user_id, start.isoformat(), end.isoformat())).fetchall()
    con.close()
    return {r['work_date']: r for r in rows}


def totals(entries):
    normal=ot50=ot100=breaks=0.0
    for e in entries.values():
        work = duration_hours(e['clock_in'], e['clock_out'])
        br = (e['break_minutes'] or 0)/60
        o50 = duration_hours(e['overtime50_start'], e['overtime50_end'])
        o100 = duration_hours(e['overtime100_start'], e['overtime100_end'])
        normal += max(work - br, 0)
        breaks += br; ot50 += o50; ot100 += o100
    return {"normal": round(normal,2), "breaks": round(breaks,2), "ot50": round(ot50,2), "ot100": round(ot100,2), "weighted": round(normal + ot50*1.5 + ot100*2,2)}

@app.context_processor
def ctx(): return dict(app_name=APP_NAME, company=COMPANY, user=current_user())

@app.route('/', methods=['GET','POST'])
def login():
    if request.method == 'POST':
        con=db(); u=con.execute("SELECT * FROM users WHERE username=? AND active=1", (request.form['username'].strip(),)).fetchone(); con.close()
        if u and check_password_hash(u['password_hash'], request.form['password']):
            session['user_id']=u['id']; return redirect(url_for('dashboard'))
        flash('Forkert brugernavn eller kodeord')
    return render_template('login.html')

@app.route('/logout')
def logout(): session.clear(); return redirect(url_for('login'))

@app.route('/dashboard')
@login_required
def dashboard():
    today=date.today(); start,end=period_for(today)
    uid = int(request.args.get('user_id', session['user_id'])) if current_user()['role']=='admin' else session['user_id']
    con=db(); selected=con.execute("SELECT * FROM users WHERE id=?", (uid,)).fetchone(); users=con.execute("SELECT * FROM users ORDER BY role DESC,name").fetchall(); con.close()
    ent=entries_for(uid,start,end)
    return render_template('dashboard.html', start=start, end=end, days=dates_between(start,end), entries=ent, totals=totals(ent), users=users, selected=selected)

@app.route('/day/<work_date>', methods=['GET','POST'])
@login_required
def day_form(work_date):
    uid = int(request.args.get('user_id', session['user_id'])) if current_user()['role']=='admin' else session['user_id']
    if request.method == 'POST':
        con=db(); cur=con.cursor()
        vals=(uid, work_date, request.form.get('clock_in') or None, request.form.get('clock_out') or None, int(request.form.get('break_minutes') or 0), request.form.get('overtime50_start') or None, request.form.get('overtime50_end') or None, request.form.get('overtime100_start') or None, request.form.get('overtime100_end') or None, request.form.get('note') or None)
        cur.execute('''INSERT INTO time_entries(user_id,work_date,clock_in,clock_out,break_minutes,overtime50_start,overtime50_end,overtime100_start,overtime100_end,note)
        VALUES(?,?,?,?,?,?,?,?,?,?) ON CONFLICT(user_id,work_date) DO UPDATE SET clock_in=excluded.clock_in, clock_out=excluded.clock_out, break_minutes=excluded.break_minutes, overtime50_start=excluded.overtime50_start, overtime50_end=excluded.overtime50_end, overtime100_start=excluded.overtime100_start, overtime100_end=excluded.overtime100_end, note=excluded.note, updated_at=CURRENT_TIMESTAMP''', vals)
        con.commit(); con.close(); flash('Dagen er gemt')
        return redirect(url_for('dashboard', user_id=uid))
    con=db(); e=con.execute("SELECT * FROM time_entries WHERE user_id=? AND work_date=?", (uid,work_date)).fetchone(); con.close()
    return render_template('day_form.html', e=e, work_date=work_date, uid=uid)

@app.route('/timesheet')
@login_required
def timesheet():
    y=int(request.args.get('year', date.today().year)); m=int(request.args.get('month', date.today().month)); uid=int(request.args.get('user_id', session['user_id'])) if current_user()['role']=='admin' else session['user_id']
    start,end=period_for(date(y,m,21))
    con=db(); selected=con.execute("SELECT * FROM users WHERE id=?", (uid,)).fetchone(); con.close()
    ent=entries_for(uid,start,end)
    return render_template('timesheet.html', selected=selected, start=start, end=end, days=dates_between(start,end), entries=ent, totals=totals(ent))

@app.route('/history')
@login_required
def history():
    uid=int(request.args.get('user_id', session['user_id'])) if current_user()['role']=='admin' else session['user_id']
    con=db(); rows=con.execute("SELECT MIN(work_date) mn, MAX(work_date) mx FROM time_entries WHERE user_id=?", (uid,)).fetchone(); selected=con.execute("SELECT * FROM users WHERE id=?", (uid,)).fetchone(); users=con.execute("SELECT * FROM users ORDER BY name").fetchall(); con.close()
    periods=[]
    if rows['mn']:
        d=datetime.strptime(rows['mn'], '%Y-%m-%d').date(); last=datetime.strptime(rows['mx'], '%Y-%m-%d').date()
        d=period_for(d)[0]
        while d <= last:
            periods.append(period_for(d)); d=period_for(d)[1]+timedelta(days=1)
    return render_template('history.html', periods=periods, selected=selected, users=users)

@app.route('/admin')
@admin_required
def admin():
    con=db(); users=con.execute("SELECT * FROM users ORDER BY active DESC, role DESC, name").fetchall(); con.close()
    return render_template('admin.html', users=users)

@app.route('/admin/user/new', methods=['GET','POST'])
@admin_required
def user_new(): return save_user(None)

@app.route('/admin/user/<int:uid>', methods=['GET','POST'])
@admin_required
def user_edit(uid): return save_user(uid)

def save_user(uid):
    con=db(); existing=con.execute("SELECT * FROM users WHERE id=?", (uid,)).fetchone() if uid else None
    if request.method == 'POST':
        name=request.form['name'].strip(); username=request.form['username'].strip(); role=request.form['role']; active=1 if request.form.get('active') else 0; pw=request.form.get('password','').strip()
        cur=con.cursor()
        if uid:
            cur.execute("UPDATE users SET name=?,username=?,role=?,active=? WHERE id=?", (name,username,role,active,uid))
            if pw: cur.execute("UPDATE users SET password_hash=?,must_change_password=1 WHERE id=?", (generate_password_hash(pw), uid))
        else:
            cur.execute("INSERT INTO users(username,name,password_hash,role,active,must_change_password) VALUES(?,?,?,?,1,1)", (username,name,generate_password_hash(pw or 'temp1234'),role))
        con.commit(); con.close(); return redirect(url_for('admin'))
    con.close(); return render_template('user_form.html', existing=existing)

@app.route('/admin/user/<int:uid>/delete', methods=['POST'])
@admin_required
def user_delete(uid):
    if uid == session['user_id']: flash('Admin kan ikke slette sig selv')
    else:
        con=db(); con.execute("DELETE FROM users WHERE id=?", (uid,)); con.commit(); con.close(); flash('Bruger slettet')
    return redirect(url_for('admin'))

if __name__ == '__main__':
    init_db(); app.run(host='0.0.0.0', port=int(os.environ.get('PORT', 5000)))
else:
    init_db()

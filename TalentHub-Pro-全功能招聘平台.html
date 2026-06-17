<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>TalentHub Pro+ 全功能招聘平台</title>
    <style>
        :root {
            --primary: #6366f1; --primary-hover: #4f46e5; --primary-light: #eef2ff;
            --bg: #f8fafc; --card: #fff; --text: #0f172a; --text-secondary: #475569;
            --border: #e2e8f0; --success: #10b981; --warning: #f59e0b; --danger: #ef4444;
            --radius: 14px; --shadow: 0 4px 16px rgba(0,0,0,0.05);
        }
        .dark { --bg: #0f172a; --card: #1e293b; --text: #f1f5f9; --text-secondary: #cbd5e1; --border: #334155; --primary-light: #312e81; }
        * { box-sizing: border-box; margin: 0; padding: 0; }
        body { font-family: system-ui, sans-serif; background: var(--bg); color: var(--text); min-height: 100vh; transition: 0.3s; }
        .navbar { background: var(--card); box-shadow: var(--shadow); padding: 0 20px; display: flex; align-items: center; height: 64px; justify-content: space-between; position: sticky; top: 0; z-index: 100; }
        .nav-left { display: flex; align-items: center; gap: 20px; }
        .brand { font-size: 24px; font-weight: 700; color: var(--primary); }
        .nav-links { display: flex; gap: 4px; }
        .nav-item { padding: 8px 16px; border-radius: 8px; cursor: pointer; font-weight: 500; font-size: 14px; color: var(--text-secondary); transition: all 0.2s; }
        .nav-item.active, .nav-item:hover { background: var(--primary-light); color: var(--primary); }
        .nav-right { display: flex; align-items: center; gap: 12px; }
        .btn { padding: 10px 20px; border: none; border-radius: 10px; font-weight: 600; cursor: pointer; font-size: 14px; display: inline-flex; align-items: center; gap: 6px; transition: all 0.2s; white-space: nowrap; }
        .btn-primary { background: var(--primary); color: white; } .btn-primary:hover { background: var(--primary-hover); }
        .btn-outline { background: transparent; border: 1px solid var(--border); color: var(--text); }
        .btn-sm { padding: 6px 12px; font-size: 13px; }
        .btn-success { background: var(--success); color: white; }
        .btn-danger { background: var(--danger); color: white; }
        .container { max-width: 1200px; margin: 20px auto; padding: 0 20px; }
        .card { background: var(--card); border-radius: var(--radius); padding: 24px; box-shadow: var(--shadow); border: 1px solid var(--border); margin-bottom: 20px; }
        .job-list { display: flex; flex-direction: column; gap: 16px; }
        .job-item { display: flex; justify-content: space-between; align-items: center; padding: 18px; border: 1px solid var(--border); border-radius: var(--radius); background: var(--card); flex-wrap: wrap; gap: 12px; }
        .badge { padding: 4px 10px; border-radius: 20px; font-size: 12px; font-weight: 600; display: inline-block; margin-right: 4px; }
        .badge-success { background: #d1fae5; color: #065f46; } .badge-info { background: #dbeafe; color: #1e40af; } .badge-danger { background: #fee2e2; color: #991b1b; }
        .form-group { margin-bottom: 16px; }
        .form-group label { display: block; font-weight: 600; font-size: 14px; margin-bottom: 6px; }
        .form-group input, .form-group textarea, .form-group select { width: 100%; padding: 10px; border: 1px solid var(--border); border-radius: 10px; font-size: 14px; background: var(--bg); color: var(--text); }
        .modal-overlay { position: fixed; top: 0; left: 0; right: 0; bottom: 0; background: rgba(0,0,0,0.5); display: none; align-items: center; justify-content: center; z-index: 200; }
        .modal-overlay.show { display: flex; }
        .modal { background: var(--card); color: var(--text); border-radius: 16px; padding: 30px; max-width: 800px; width: 95%; max-height: 85vh; overflow-y: auto; box-shadow: 0 20px 40px rgba(0,0,0,0.2); }
        .tabs { display: flex; gap: 8px; border-bottom: 1px solid var(--border); margin-bottom: 20px; }
        .tab-item { padding: 8px 16px; cursor: pointer; color: var(--text-secondary); border-bottom: 2px solid transparent; }
        .tab-item.active { color: var(--primary); border-bottom-color: var(--primary); }
        .toast { position: fixed; bottom: 24px; right: 24px; background: var(--primary); color: white; padding: 12px 24px; border-radius: 10px; z-index: 999; opacity: 0; transition: opacity 0.3s; pointer-events: none; }
        .toast.show { opacity: 1; }
        .dashboard-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 16px; }
        .stat-card { background: var(--card); border-radius: var(--radius); padding: 24px; text-align: center; border: 1px solid var(--border); }
        .stat-value { font-size: 32px; font-weight: 700; color: var(--primary); }
        .chart-bar { display: flex; align-items: flex-end; gap: 8px; height: 120px; margin: 16px 0; border-bottom: 2px solid var(--border); }
        .chart-bar-item { flex: 1; background: var(--primary); border-radius: 4px 4px 0 0; min-width: 30px; }
        .compare-table th, .compare-table td { padding: 8px; border: 1px solid var(--border); }
        .resume-template-preview { border: 1px solid var(--border); padding: 20px; border-radius: 10px; margin: 10px 0; }
    </style>
</head>
<body>
<div class="navbar">
    <div class="nav-left"><div class="brand">🧠 TalentHub Pro+</div><div class="nav-links" id="navLinks"></div></div>
    <div class="nav-right" id="authArea">
        <button class="btn btn-sm btn-outline" onclick="showLogin()">登录</button>
        <button class="btn btn-sm btn-primary" onclick="showRegister()">注册</button>
        <button class="btn btn-sm btn-outline" onclick="toggleDark()">🌓</button>
    </div>
</div>
<div class="toast" id="toast"></div>
<div class="container" id="pageContainer"></div>

<script>
// ========== 数据存储 ==========
const DB = {
    users: 'th_users', curr: 'th_curr', jobs: 'th_jobs', candidates: 'th_cands',
    resumes: 'th_resumes', apps: 'th_apps', favs: 'th_favs', notifs: 'th_notifs',
    chats: 'th_chats', interviews: 'th_ivs', subs: 'th_subs', reviews: 'th_reviews',
    companies: 'th_companies', talentPool: 'th_talent', forum: 'th_forum',
    skillCerts: 'th_certs', blockedCompanies: 'th_blocked',
    interviewTemplates: 'th_interview_tpl', teamMembers: 'th_team'
};
const getDB = k => JSON.parse(localStorage.getItem(k) || 'null');
const setDB = (k, v) => localStorage.setItem(k, JSON.stringify(v));

// Toast
const toast = msg => {
    const t = document.getElementById('toast');
    t.textContent = msg; t.classList.add('show');
    setTimeout(() => t.classList.remove('show'), 3000);
};

// 初始化数据
function initData() {
    if (!getDB(DB.users)) setDB(DB.users, [
        { email:'hr@test.com', password:'123456', role:'hr' },
        { email:'seeker@test.com', password:'123456', role:'jobseeker' }
    ]);
    if (!getDB(DB.jobs)) setDB(DB.jobs, [
        { id:1, title:'高级Python工程师', location:'上海', salary:'25K-40K', tags:'Python,FastAPI', companyId:1, desc:'核心后端', type:'全职', hot:true, urgent:true, requirements:'3年经验', channel:'官网' },
        { id:2, title:'产品经理(B端)', location:'北京', salary:'20K-35K', tags:'SaaS', companyId:2, desc:'企业级产品', type:'全职', hot:false, urgent:false, requirements:'2年', channel:'拉勾' },
        { id:3, title:'前端开发', location:'杭州', salary:'18K-30K', tags:'React', companyId:1, desc:'开发后台', type:'全职', hot:false, urgent:false, requirements:'1年', channel:'Boss' }
    ]);
    if (!getDB(DB.candidates)) setDB(DB.candidates, {
        '高级Python工程师': [
            { name:'张三', years:5, edu:'本科', keywords:'Python', resume:'熟练Python', score:92, status:'待查看', tags:[], attachment:null }
        ],
        '产品经理(B端)': []
    });
    if (!getDB(DB.companies)) setDB(DB.companies, [
        { id:1, name:'创新科技', industry:'互联网', size:'500-999人', desc:'AI驱动', founded:'2018', score:4.5 },
        { id:2, name:'未来软件', industry:'企业服务', size:'1000人', desc:'SaaS领导者', founded:'2015', score:4.2 }
    ]);
    if (!getDB(DB.resumes)) setDB(DB.resumes, {});
    if (!getDB(DB.apps)) setDB(DB.apps, []);
    if (!getDB(DB.favs)) setDB(DB.favs, {});
    if (!getDB(DB.notifs)) setDB(DB.notifs, {});
    if (!getDB(DB.chats)) setDB(DB.chats, {});
    if (!getDB(DB.interviews)) setDB(DB.interviews, []);
    if (!getDB(DB.subs)) setDB(DB.subs, {});
    if (!getDB(DB.reviews)) setDB(DB.reviews, {});
    if (!getDB(DB.talentPool)) setDB(DB.talentPool, []);
    if (!getDB(DB.forum)) setDB(DB.forum, []);
    if (!getDB(DB.skillCerts)) setDB(DB.skillCerts, {});
    if (!getDB(DB.blockedCompanies)) setDB(DB.blockedCompanies, {});
    if (!getDB(DB.interviewTemplates)) setDB(DB.interviewTemplates, []);
    if (!getDB(DB.teamMembers)) setDB(DB.teamMembers, []);
}
initData();

// ========== 用户与权限 ==========
function curUser() {
    const email = getDB(DB.curr);
    return email ? (getDB(DB.users) || []).find(u => u.email === email) : null;
}
function curRole() { return curUser()?.role; }
function requireLogin(fn) { curUser() ? fn() : (toast('请先登录'), showLogin()); }

// ========== 导航构建 ==========
function buildNav() {
    const role = curRole();
    let html = '';
    if (role === 'hr') {
        html = `<div class="nav-item active" data-page="hr-jobs">📋 职位管理</div>
                <div class="nav-item" data-page="hr-talent">👥 人才库</div>
                <div class="nav-item" data-page="hr-messages">💬 消息</div>
                <div class="nav-item" data-page="hr-dashboard">📊 驾驶舱</div>
                <div class="nav-item" data-page="hr-settings">⚙️ 设置</div>`;
    } else if (role === 'jobseeker') {
        html = `<div class="nav-item active" data-page="js-jobs">🔍 找工作</div>
                <div class="nav-item" data-page="js-companies">🏢 公司</div>
                <div class="nav-item" data-page="js-community">👥 社区</div>
                <div class="nav-item" data-page="js-tools">🧰 工具箱</div>
                <div class="nav-item" data-page="js-profile">👤 我的</div>`;
    } else {
        html = `<div class="nav-item active" data-page="js-jobs">🔍 找工作</div>
                <div class="nav-item" data-page="js-companies">🏢 公司</div>
                <div class="nav-item" data-page="js-community">👥 社区</div>`;
    }
    document.getElementById('navLinks').innerHTML = html;
    document.querySelectorAll('.nav-item').forEach(item => {
        item.onclick = () => {
            const page = item.dataset.page;
            if (!curUser() && (page.includes('hr') || page === 'js-profile' || page === 'js-tools')) {
                toast('请先登录'); showLogin(); return;
            }
            document.querySelectorAll('.nav-item').forEach(n => n.classList.remove('active'));
            item.classList.add('active');
            renderPage(page);
        };
    });
    updateAuthUI();
}

function updateAuthUI() {
    const user = curUser();
    const notifCount = user ? (getDB(DB.notifs)?.[user.email] || []).length : 0;
    document.getElementById('authArea').innerHTML = user ? `
        <div style="position:relative; cursor:pointer;" onclick="showNotifs()">
            🔔 ${notifCount ? `<span style="position:absolute;top:-8px;right:-8px;background:var(--danger);color:white;border-radius:50%;width:18px;height:18px;font-size:12px;text-align:center;line-height:18px;">${notifCount}</span>` : ''}
        </div>
        <span style="color:var(--text-secondary);">👤 ${user.email} (${user.role==='hr'?'HR':'求职者'})</span>
        <button class="btn btn-sm btn-outline" onclick="logout()">退出</button>
        <button class="btn btn-sm btn-outline" onclick="toggleDark()">🌓</button>
    ` : `
        <button class="btn btn-sm btn-outline" onclick="showLogin()">登录</button>
        <button class="btn btn-sm btn-primary" onclick="showRegister()">注册</button>
        <button class="btn btn-sm btn-outline" onclick="toggleDark()">🌓</button>
    `;
}
function toggleDark() { document.body.classList.toggle('dark'); }

// ========== 页面路由 ==========
function renderPage(page) {
    const container = document.getElementById('pageContainer');
    const pages = {
        'js-jobs': renderJobSeekerJobs,
        'js-companies': renderCompanies,
        'js-community': renderCommunity,
        'js-tools': renderJobSeekerTools,
        'js-profile': renderProfile,
        'hr-jobs': renderHRJobs,
        'hr-talent': renderHRTalent,
        'hr-messages': renderHRMessages,
        'hr-dashboard': renderHRDashboard,
        'hr-settings': renderHRSettings
    };
    if (pages[page]) pages[page]();
}

// ===================== 求职者：找工作页 =====================
function renderJobSeekerJobs() {
    document.getElementById('pageContainer').innerHTML = `
    <div class="card">
        <h2>🔍 发现理想职位</h2>
        <div style="display:flex; gap:12px; flex-wrap:wrap; margin-bottom:15px;">
            <input id="kw" placeholder="职位/技能" style="flex:2;">
            <input id="loc" placeholder="城市" style="flex:1;">
            <select id="type"><option value="">全部类型</option><option>全职</option><option>远程</option></select>
            <button class="btn btn-primary" onclick="searchJobs()">搜索</button>
        </div>
        <div style="display:flex; gap:8px; flex-wrap:wrap;">
            <button class="btn btn-outline btn-sm" onclick="filterUrgentJobs()">🚀 急聘</button>
            <button class="btn btn-outline btn-sm" onclick="filterNearbyJobs()">📍 附近</button>
            <button class="btn btn-outline btn-sm" onclick="requireLogin(aiRecommend)">🤖 AI推荐</button>
            <button class="btn btn-outline btn-sm" onclick="requireLogin(openSubscribe)">🔔 订阅</button>
            <button class="btn btn-outline btn-sm" onclick="requireLogin(openCompareList)">⚖️ 对比</button>
        </div>
    </div>
    <div id="jobList" class="job-list"></div>`;
    renderJobs(getDB(DB.jobs));
}

function renderJobs(jobs) {
    const c = document.getElementById('jobList');
    if (!c) return;
    const favs = curUser() ? (getDB(DB.favs)?.[curUser().email] || []) : [];
    const blocked = curUser() ? (getDB(DB.blockedCompanies)?.[curUser().email] || []) : [];
    const filtered = jobs.filter(j => !blocked.includes(j.companyId));
    c.innerHTML = filtered.length ? filtered.map(j => {
        const comp = getDB(DB.companies).find(cc => cc.id === j.companyId) || { name: '未知' };
        const isFav = favs.includes(j.id);
        return `<div class="job-item">
            <div style="flex:1;">
                <h3 style="cursor:pointer;" onclick="viewJobDetail(${j.id})">${j.title} ${j.urgent ? '<span class="badge badge-danger">急聘</span>' : ''} <small>${comp.name}</small></h3>
                <div>📍 ${j.location} | 💰 ${j.salary} | 🏷️ ${j.tags}</div>
                <p style="font-size:14px; color:var(--text-secondary);">${j.desc?.substring(0,60)||''}...</p>
            </div>
            <div style="display:flex; gap:8px;">
                <button class="btn btn-sm btn-outline" onclick="toggleFav(${j.id})">${isFav?'★':'☆'}</button>
                <button class="btn btn-sm btn-outline" onclick="requireLogin(()=>openChat('${j.title}'))">💬</button>
                <button class="btn btn-sm btn-primary" onclick="requireLogin(()=>applyJob('${j.title}'))">投递</button>
                <button class="btn btn-sm btn-outline" onclick="blockCompany(${j.companyId})">🚫</button>
            </div>
        </div>`;
    }).join('') : '<p>暂无职位</p>';
}

function viewJobDetail(jobId) {
    const job = getDB(DB.jobs).find(j => j.id === jobId);
    if (!job) return;
    const company = getDB(DB.companies).find(c => c.id === job.companyId) || {};
    showModal(`📋 ${job.title}`, `
        <p><strong>公司：</strong>${company.name||'未知'}</p>
        <p><strong>地点：</strong>${job.location} | <strong>薪资：</strong>${job.salary} | <strong>类型：</strong>${job.type}</p>
        <p><strong>标签：</strong>${job.tags}</p>
        <p><strong>描述：</strong>${job.desc}</p>
        <p><strong>要求：</strong>${job.requirements||'不限'}</p>
    `);
}

function searchJobs() {
    const kw = document.getElementById('kw').value.toLowerCase();
    const loc = document.getElementById('loc').value.toLowerCase();
    const type = document.getElementById('type').value;
    let jobs = getDB(DB.jobs);
    if (kw) jobs = jobs.filter(j => j.title.toLowerCase().includes(kw) || j.tags.toLowerCase().includes(kw) || j.desc?.toLowerCase().includes(kw));
    if (loc) jobs = jobs.filter(j => j.location.toLowerCase().includes(loc));
    if (type) jobs = jobs.filter(j => j.type === type);
    renderJobs(jobs);
}

function filterUrgentJobs() { renderJobs(getDB(DB.jobs).filter(j => j.urgent)); }
function filterNearbyJobs() { toast('模拟定位：显示上海附近职位'); renderJobs(getDB(DB.jobs).filter(j => j.location.includes('上海'))); }
function blockCompany(companyId) {
    const email = curUser().email;
    const blocked = getDB(DB.blockedCompanies) || {};
    if (!blocked[email]) blocked[email] = [];
    if (!blocked[email].includes(companyId)) {
        blocked[email].push(companyId);
        setDB(DB.blockedCompanies, blocked);
        toast('已屏蔽该公司职位');
        renderJobs(getDB(DB.jobs));
    }
}

// 职位对比
let compareIds = [];
function openCompareList() {
    const jobs = getDB(DB.jobs);
    showModal('⚖️ 职位对比 (选择2-4个)', `
        <div>${jobs.map(j => `<label><input type="checkbox" value="${j.id}" onchange="window.toggleCompare(${j.id})"> ${j.title} - ${j.location}</label><br>`).join('')}</div>
        <button class="btn btn-primary" onclick="showCompareResult()">开始对比</button>
    `);
}
window.toggleCompare = function(id) {
    if (compareIds.includes(id)) compareIds = compareIds.filter(i => i !== id);
    else if (compareIds.length < 4) compareIds.push(id);
};
function showCompareResult() {
    const jobs = getDB(DB.jobs).filter(j => compareIds.includes(j.id));
    if (jobs.length < 2) return toast('至少选择2个职位');
    let html = '<table class="compare-table"><tr><th>项目</th>' + jobs.map(j => `<th>${j.title}</th>`).join('') + '</tr>';
    ['location', 'salary', 'tags', 'type', 'requirements'].forEach(key => {
        html += `<tr><td>${key}</td>` + jobs.map(j => `<td>${j[key] || '-'}</td>`).join('') + '</tr>';
    });
    html += '</table>';
    showModal('职位对比', html);
}

function applyJob(title) {
    const email = curUser().email;
    const apps = getDB(DB.apps);
    apps.push({ email, jobTitle: title, time: new Date().toLocaleString(), status: '待查看' });
    setDB(DB.apps, apps);
    const cands = getDB(DB.candidates) || {};
    if (!cands[title]) cands[title] = [];
    const resume = getDB(DB.resumes)?.[email] || {};
    cands[title].push({
        name: resume.name || email.split('@')[0], years: 2, edu: resume.education || '本科',
        keywords: resume.skills || '', resume: resume.experience || '', score: 60, status: '待查看', tags: [], attachment: resume.attachmentName || null
    });
    setDB(DB.candidates, cands);
    toast('投递成功！');
}

function toggleFav(jobId) {
    const email = curUser().email;
    const favs = getDB(DB.favs) || {};
    if (!favs[email]) favs[email] = [];
    const idx = favs[email].indexOf(jobId);
    idx > -1 ? favs[email].splice(idx, 1) : favs[email].push(jobId);
    setDB(DB.favs, favs);
    renderJobs(getDB(DB.jobs));
}

function aiRecommend() {
    const email = curUser().email;
    const skills = (getDB(DB.resumes)?.[email]?.skills || '').toLowerCase().split(/[,\s]+/).filter(Boolean);
    if (!skills.length) return toast('请先填写技能标签');
    const jobs = getDB(DB.jobs).map(j => ({...j, match: skills.filter(s => j.tags.toLowerCase().includes(s)).length}))
        .sort((a, b) => b.match - a.match).slice(0, 5);
    renderJobs(jobs);
}

// ===================== 求职者：公司库 =====================
function renderCompanies() {
    const companies = getDB(DB.companies);
    document.getElementById('pageContainer').innerHTML = `
    <div class="card"><h2>🏢 公司库</h2>
      <div style="display:grid; grid-template-columns:repeat(auto-fill, minmax(200px,1fr)); gap:16px;">
        ${companies.map(c => `<div class="card" style="cursor:pointer; text-align:center;" onclick="viewCompany(${c.id})">
            <h3>${c.name}</h3><p>${c.industry} · ⭐ ${c.score||'-'}</p>
        </div>`).join('')}
      </div>
    </div>
    <div id="companyDetail"></div>`;
}
function viewCompany(id) {
    const c = getDB(DB.companies).find(cc => cc.id === id);
    if (!c) return;
    const jobs = getDB(DB.jobs).filter(j => j.companyId === id);
    const reviews = getDB(DB.reviews)?.[c.name] || [];
    document.getElementById('companyDetail').innerHTML = `
    <div class="card">
        <h2>${c.name}</h2><p>${c.industry} · ${c.size} · 成立${c.founded}</p><p>${c.desc}</p>
        <h3>在招职位</h3>${jobs.map(j => `<div>${j.title} ${j.salary}</div>`).join('') || '暂无'}
        <h3>评价</h3>${reviews.map(r => `<div><strong>${r.author}</strong> ⭐${r.rating} ${r.comment}</div>`).join('') || '暂无'}
        <button class="btn btn-outline" onclick="requireLogin(()=>openReviewModal('${c.name}'))">写评价</button>
    </div>`;
}
function openReviewModal(companyName) {
    showModal('⭐ 评价 ' + companyName, `
        <input id="reviewRating" type="number" min="1" max="5" value="5" style="width:100%;"><br><br>
        <textarea id="reviewComment" placeholder="评论..."></textarea>
        <button class="btn btn-primary" onclick="submitReview('${companyName}')">提交</button>
    `);
}
function submitReview(name) {
    const rating = parseInt(document.getElementById('reviewRating').value);
    const comment = document.getElementById('reviewComment').value;
    if (!rating || rating < 1 || rating > 5) return toast('评分1-5');
    const reviews = getDB(DB.reviews) || {};
    if (!reviews[name]) reviews[name] = [];
    reviews[name].push({ author: curUser().email, rating, comment, date: new Date().toLocaleString() });
    setDB(DB.reviews, reviews);
    toast('已评价');
    closeModal();
    viewCompany(getDB(DB.companies).find(c => c.name === name).id);
}

// ===================== 求职者：社区 =====================
function renderCommunity() {
    const posts = getDB(DB.forum) || [];
    document.getElementById('pageContainer').innerHTML = `
    <div class="card">
        <h2>👥 求职社区</h2>
        <button class="btn btn-primary" onclick="requireLogin(()=>openNewPost())">发帖</button>
        <div>${posts.map((p, i) => `<div class="card"><strong>${p.title}</strong> by ${p.author} | ${p.replies?.length || 0}回复 <button onclick="viewPost(${i})">查看</button></div>`).join('') || '暂无帖子'}</div>
    </div>`;
}
function openNewPost() {
    showModal('发帖', `<input id="postTitle" placeholder="标题"><br><textarea id="postContent" placeholder="内容"></textarea><button onclick="submitPost()">发布</button>`);
}
function submitPost() {
    const title = document.getElementById('postTitle').value;
    const content = document.getElementById('postContent').value;
    if (!title || !content) return toast('请填写标题和内容');
    const posts = getDB(DB.forum) || [];
    posts.push({ title, content, author: curUser().email, replies: [] });
    setDB(DB.forum, posts);
    closeModal();
    renderCommunity();
}
function viewPost(index) {
    const post = getDB(DB.forum)[index];
    showModal(post.title, `
        <p>${post.content}</p>
        <h4>回复</h4>${post.replies.map(r => `<p><strong>${r.author}:</strong> ${r.text}</p>`).join('')}
        <input id="replyText" placeholder="写下回复..."><button onclick="addReply(${index})">回复</button>
    `);
}
function addReply(index) {
    const text = document.getElementById('replyText').value;
    if (!text) return toast('回复不能为空');
    const posts = getDB(DB.forum);
    posts[index].replies.push({ author: curUser().email, text });
    setDB(DB.forum, posts);
    closeModal();
    renderCommunity();
}

// ===================== 求职者：工具箱 =====================
function renderJobSeekerTools() {
    document.getElementById('pageContainer').innerHTML = `
    <div class="card">
        <h2>🧰 求职工具箱</h2>
        <button class="btn btn-outline" onclick="openAIMockInterview()">🤖 AI模拟面试</button>
        <button class="btn btn-outline" onclick="openSalaryQuery()">💰 薪资查询</button>
        <button class="btn btn-outline" onclick="openSkillCert()">🏅 技能认证</button>
    </div>`;
}
function openAIMockInterview() {
    const jobs = getDB(DB.jobs);
    let options = jobs.map(j => `<option>${j.title}</option>`).join('');
    showModal('AI模拟面试', `
        <select id="interviewJob">${options}</select>
        <button class="btn btn-primary" onclick="startMockInterview()">开始面试</button>
        <div id="mockQuestion"></div>
    `);
}
function startMockInterview() {
    const questions = ['请简单自我介绍', '你为什么适合这个职位？', '描述一个你解决过的技术难题', '你期望的薪资是多少？'];
    const q = questions[Math.floor(Math.random() * questions.length)];
    document.getElementById('mockQuestion').innerHTML = `<p>🤖 ${q}</p><textarea id="answer" rows="3"></textarea><button onclick="toast('模拟：回答已记录，AI评分85')">提交</button>`;
}
function openSalaryQuery() {
    showModal('薪资查询', `
        <input id="queryJob" placeholder="职位"><input id="queryCity" placeholder="城市">
        <button onclick="document.getElementById('salaryResult').innerText='模拟结果：25K-40K（平台统计数据）'">查询</button>
        <p id="salaryResult"></p>
    `);
}
function openSkillCert() {
    const certs = getDB(DB.skillCerts)?.[curUser().email] || [];
    showModal('技能认证', `
        <div>${certs.map(c => `<span class="badge badge-info">${c}</span>`).join('')}</div>
        <input id="newCert" placeholder="证书/技能名"><button onclick="addCert()">添加</button>
    `);
}
function addCert() {
    const email = curUser().email;
    const certs = getDB(DB.skillCerts) || {};
    if (!certs[email]) certs[email] = [];
    const newCert = document.getElementById('newCert').value.trim();
    if (newCert) certs[email].push(newCert);
    setDB(DB.skillCerts, certs);
    closeModal();
    openSkillCert();
}

// ===================== 个人中心（简历模板、头像、视频简历） =====================
function renderProfile() {
    document.getElementById('pageContainer').innerHTML = `
    <div class="tabs">
        <div class="tab-item active" data-tab="resume">📄 简历</div>
        <div class="tab-item" data-tab="apps">📨 投递</div>
        <div class="tab-item" data-tab="favs">⭐ 收藏</div>
        <div class="tab-item" data-tab="chats">💬 聊天</div>
        <div class="tab-item" data-tab="interviews">📅 面试</div>
        <div class="tab-item" data-tab="settings">⚙️ 设置</div>
    </div>
    <div id="profileContent"></div>`;
    document.querySelectorAll('.tab-item').forEach(t => t.onclick = function() {
        document.querySelectorAll('.tab-item').forEach(i => i.classList.remove('active'));
        this.classList.add('active');
        loadProfileTab(this.dataset.tab);
    });
    loadProfileTab('resume');
}

function loadProfileTab(tab) {
    const email = curUser().email;
    const cont = document.getElementById('profileContent');
    if (tab === 'resume') {
        const r = getDB(DB.resumes)?.[email] || {};
        const template = r.template || 'classic';
        cont.innerHTML = `<div class="card">
            <h3>个人简历</h3>
            <div class="form-group"><label>模板</label><select onchange="changeResumeTemplate(this.value)">
                <option value="classic" ${template==='classic'?'selected':''}>经典</option>
                <option value="modern" ${template==='modern'?'selected':''}>现代</option>
                <option value="minimal" ${template==='minimal'?'selected':''}>极简</option>
            </select></div>
            <div class="form-group"><label>姓名</label><input id="rName" value="${r.name||''}"></div>
            <div class="form-group"><label>电话</label><input id="rPhone" value="${r.phone||''}"></div>
            <div class="form-group"><label>工作经历</label><textarea id="rExp">${r.experience||''}</textarea></div>
            <div class="form-group"><label>学历</label><input id="rEdu" value="${r.education||''}"></div>
            <div class="form-group"><label>技能</label><input id="rSkills" value="${r.skills||''}"></div>
            <div class="form-group"><label>头像</label><button class="btn btn-sm btn-outline" onclick="uploadAvatar()">📷 上传</button> <span id="avatarShow">${r.avatar?`<img src="${r.avatar}" width="40" height="40" style="border-radius:50%;">`:''}</span></div>
            <div class="form-group"><label>视频简历</label><button class="btn btn-sm btn-outline" onclick="uploadVideoResume()">📹 上传</button> ${r.video?`<span class="badge badge-info">已上传</span>`:''}</div>
            <div class="resume-template-preview" id="resumePreview">预览区</div>
            <button class="btn btn-primary" onclick="saveResume()">💾 保存</button>
            <button class="btn btn-outline" onclick="openResumeParseModal()">📄 智能解析</button>
            <button class="btn btn-outline" onclick="aiResumeTips()">✨ AI建议</button>
        </div>`;
        updateResumePreview();
    } else if (tab === 'apps') {
        const apps = getDB(DB.apps).filter(a => a.email === email);
        cont.innerHTML = `<div class="card"><h3>投递记录</h3>
            <table><thead><tr><th>职位</th><th>时间</th><th>状态</th><th>操作</th></tr></thead>
            <tbody>${apps.map((a, i) => `<tr>
                <td>${a.jobTitle}</td><td>${a.time}</td>
                <td><span class="badge ${a.status==='面试邀请'?'badge-success':'badge-info'}">${a.status}</span></td>
                <td>${a.status==='待查看'?`<button class="btn btn-sm btn-danger" onclick="cancelApplication(${i})">取消投递</button>`:''}</td>
            </tr>`).join('') || '<tr><td colspan="4">暂无记录</td></tr>'}</tbody></table>
        </div>`;
    } else if (tab === 'favs') {
        const favIds = getDB(DB.favs)?.[email] || [];
        const jobs = getDB(DB.jobs).filter(j => favIds.includes(j.id));
        cont.innerHTML = `<div class="card"><h3>收藏职位</h3>${jobs.map(j => `<div class="job-item"><div>${j.title} - ${j.salary}</div><button class="btn btn-sm btn-outline" onclick="toggleFav(${j.id}); loadProfileTab('favs')">取消</button></div>`).join('') || '<p>暂无</p>'}</div>`;
    } else if (tab === 'chats') {
        const chats = getDB(DB.chats) || {};
        const threads = Object.keys(chats).filter(k => k.startsWith(email));
        cont.innerHTML = `<div class="card"><h3>对话</h3>${threads.map(k => `<div style="cursor:pointer; padding:8px;" onclick="openChat('${k.split('_')[1]}')">💬 ${k.split('_')[1]} (${chats[k].length}条)</div>`).join('') || '<p>暂无</p>'}</div>`;
    } else if (tab === 'interviews') {
        const ivs = getDB(DB.interviews).filter(i => i.candidateEmail === email);
        cont.innerHTML = `<div class="card"><h3>面试日程</h3>${ivs.map(i => `<p>📅 ${i.date} - ${i.jobTitle}</p>`).join('') || '<p>暂无</p>'}</div>`;
    } else if (tab === 'settings') {
        cont.innerHTML = `<div class="card"><h3>设置</h3>
            <div class="form-group"><label>原密码</label><input type="password" id="oldPwd"></div>
            <div class="form-group"><label>新密码</label><input type="password" id="newPwd"></div>
            <button class="btn btn-primary" onclick="changePwd()">修改密码</button>
            <button class="btn btn-danger" onclick="if(confirm('注销？')) deleteAccount()">注销</button>
        </div>`;
    }
}

function changeResumeTemplate(tpl) {
    const email = curUser().email;
    const resumes = getDB(DB.resumes) || {};
    if (!resumes[email]) resumes[email] = {};
    resumes[email].template = tpl;
    setDB(DB.resumes, resumes);
    updateResumePreview();
}

function updateResumePreview() {
    const email = curUser().email;
    const r = getDB(DB.resumes)?.[email] || {};
    const tpl = r.template || 'classic';
    let html = '';
    if (tpl === 'classic') html = `<h1>${r.name || '未命名'}</h1><hr><p>${r.experience || ''}</p>`;
    else if (tpl === 'modern') html = `<div style="text-align:center;"><h2>${r.name || '未命名'}</h2><p>${r.skills || ''}</p></div>`;
    else html = `<div style="font-family:monospace;"><h3>${r.name || '未命名'}</h3><p>${r.phone || ''}</p></div>`;
    const previewEl = document.getElementById('resumePreview');
    if (previewEl) previewEl.innerHTML = html;
}

function saveResume() {
    const email = curUser().email;
    const resumes = getDB(DB.resumes) || {};
    if (!resumes[email]) resumes[email] = {};
    resumes[email] = {
        ...resumes[email],
        name: document.getElementById('rName').value,
        phone: document.getElementById('rPhone').value,
        experience: document.getElementById('rExp').value,
        education: document.getElementById('rEdu').value,
        skills: document.getElementById('rSkills').value
    };
    setDB(DB.resumes, resumes);
    toast('简历已保存');
    updateResumePreview();
}

function uploadAvatar() {
    const email = curUser().email;
    const resumes = getDB(DB.resumes) || {};
    if (!resumes[email]) resumes[email] = {};
    // 模拟SVG头像
    resumes[email].avatar = 'data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" width="40" height="40"><circle cx="20" cy="20" r="20" fill="%236366f1"/><text x="50%" y="55%" dominant-baseline="middle" text-anchor="middle" fill="white" font-size="16">U</text></svg>';
    setDB(DB.resumes, resumes);
    document.getElementById('avatarShow').innerHTML = `<img src="${resumes[email].avatar}" width="40" height="40" style="border-radius:50%;">`;
    toast('头像已更新（模拟）');
}

function uploadVideoResume() {
    const email = curUser().email;
    const resumes = getDB(DB.resumes) || {};
    if (!resumes[email]) resumes[email] = {};
    resumes[email].video = true;
    setDB(DB.resumes, resumes);
    toast('视频简历模拟上传成功');
    loadProfileTab('resume');
}

function openResumeParseModal() {
    showModal('简历智能解析', `<textarea id="parseText" rows="5" placeholder="粘贴简历"></textarea><button onclick="parseResumeText()">解析</button><div id="parseResult"></div>`);
}
function parseResumeText() {
    const text = document.getElementById('parseText').value;
    const name = text.match(/姓名[:：]\s*(\S+)/)?.[1] || '未知';
    const skills = ['Python', 'Java', 'React'].filter(s => text.includes(s));
    document.getElementById('parseResult').innerHTML = `<p>姓名：${name}</p><p>技能：${skills.join(',')||'无'}</p><button onclick="applyParsed('${name}','${skills.join(',')}')">应用</button>`;
}
function applyParsed(name, skills) {
    document.getElementById('rName').value = name;
    document.getElementById('rSkills').value = skills;
    closeModal();
    toast('已填充');
}
function aiResumeTips() {
    const r = getDB(DB.resumes)?.[curUser().email] || {};
    const tips = [];
    if (!r.skills) tips.push('添加技能标签');
    if (!r.experience || r.experience.length < 20) tips.push('丰富工作经历');
    if (!r.phone) tips.push('提供联系电话');
    showModal('AI简历优化建议', tips.length ? tips.map(t => `<p>⚠️ ${t}</p>`).join('') : '<p>✅ 简历完善</p>');
}
function cancelApplication(index) {
    const email = curUser().email;
    const apps = getDB(DB.apps).filter(a => a.email === email);
    const app = apps[index];
    if (!app || app.status !== '待查看') return toast('无法取消');
    if (!confirm(`取消投递【${app.jobTitle}】？`)) return;
    apps.splice(index, 1);
    setDB(DB.apps, apps);
    const cands = getDB(DB.candidates);
    if (cands[app.jobTitle]) {
        cands[app.jobTitle] = cands[app.jobTitle].filter(c => c.name !== (getDB(DB.resumes)?.[email]?.name || email.split('@')[0]));
        setDB(DB.candidates, cands);
    }
    toast('已取消投递');
    loadProfileTab('apps');
}

// ===================== 聊天系统 =====================
let currentChatKey = '';
function openChat(jobTitle, key) {
    currentChatKey = key || `${curUser().email}_${jobTitle}`;
    const msgs = getDB(DB.chats)?.[currentChatKey] || [];
    let html = msgs.map(m => {
        const isMe = m.sender === curUser().email;
        return `<div style="text-align:${isMe?'right':'left'};"><span style="display:inline-block; padding:6px 10px; border-radius:12px; background:${isMe?'var(--success)':'var(--primary-light)'}; color:${isMe?'white':'inherit'};">${m.text}</span></div>`;
    }).join('');
    showModal('💬 聊天', `
        <div style="height:250px; overflow-y:auto; border:1px solid var(--border); padding:10px;">${html||'<p>开始聊天</p>'}</div>
        <div style="display:flex; gap:8px; margin-top:10px;">
            <input id="chatInput" style="flex:1; padding:8px;">
            <button class="btn btn-primary" onclick="sendChat()">发送</button>
        </div>
    `);
}
function sendChat() {
    const text = document.getElementById('chatInput').value.trim();
    if (!text) return;
    const chats = getDB(DB.chats) || {};
    if (!chats[currentChatKey]) chats[currentChatKey] = [];
    chats[currentChatKey].push({ sender: curUser().email, text, time: new Date().toLocaleTimeString() });
    setDB(DB.chats, chats);
    openChat('', currentChatKey);
}

// ===================== 通知 & 订阅 =====================
function addNotification(email, text) {
    const notifs = getDB(DB.notifs) || {};
    if (!notifs[email]) notifs[email] = [];
    notifs[email].push({ text, time: new Date().toLocaleString() });
    setDB(DB.notifs, notifs);
    updateAuthUI();
}
function showNotifs() {
    const list = getDB(DB.notifs)?.[curUser().email] || [];
    showModal('🔔 通知', list.length ? list.map(n => `<p>📩 ${n.text} <small>${n.time}</small></p>`).join('') : '<p>暂无</p>');
    if (list.length) {
        getDB(DB.notifs)[curUser().email] = [];
        setDB(DB.notifs, getDB(DB.notifs));
        updateAuthUI();
    }
}
function openSubscribe() {
    const subs = getDB(DB.subs)?.[curUser().email] || [];
    showModal('🔔 职位订阅', `
        <input id="subKeywords" value="${subs.join(',')}" style="width:100%;"><br><br>
        <button class="btn btn-primary" onclick="saveSubs()">保存</button>
    `);
}
function saveSubs() {
    const keywords = document.getElementById('subKeywords').value.split(',').map(s => s.trim()).filter(Boolean);
    const subs = getDB(DB.subs) || {};
    subs[curUser().email] = keywords;
    setDB(DB.subs, subs);
    toast('订阅已保存'); closeModal();
}

// ===================== HR 职位管理 =====================
function renderHRJobs() {
    document.getElementById('pageContainer').innerHTML = `
    <div class="card">
        <div style="display:flex; justify-content:space-between;"><h2>📋 职位管理</h2><button class="btn btn-primary" onclick="openPostJobModal()">+ 发布</button></div>
        <table id="hrJobTable"><thead><tr><th>职位</th><th>地点</th><th>投递数</th><th>急聘</th><th>操作</th></tr></thead><tbody></tbody></table>
    </div>`;
    renderHRJobTable();
}
function renderHRJobTable() {
    const jobs = getDB(DB.jobs);
    const cands = getDB(DB.candidates);
    document.querySelector('#hrJobTable tbody').innerHTML = jobs.map(j => `
        <tr>
            <td>${j.title} ${j.urgent ? '<span class="badge badge-danger">急聘</span>' : ''}</td>
            <td>${j.location}</td>
            <td>${(cands[j.title] || []).length}</td>
            <td><button class="btn btn-sm btn-outline" onclick="toggleUrgent(${j.id})">${j.urgent ? '取消' : '设为'}</button></td>
            <td>
                <button class="btn btn-sm btn-outline" onclick="openCandidates('${j.title}')">候选人</button>
                <button class="btn btn-sm btn-outline" onclick="editJob(${j.id})">✏️</button>
                <button class="btn btn-sm btn-danger" onclick="deleteJob(${j.id})">🗑️</button>
            </td>
        </tr>
    `).join('');
}
function toggleUrgent(id) {
    const jobs = getDB(DB.jobs);
    const job = jobs.find(j => j.id === id);
    if (job) {
        job.urgent = !job.urgent;
        setDB(DB.jobs, jobs);
        renderHRJobTable();
    }
}
function openPostJobModal() {
    showModal('发布职位', `
        <div class="form-group"><label>名称</label><input id="njTitle"></div>
        <div class="form-group"><label>地点</label><input id="njLoc"></div>
        <div class="form-group"><label>薪资</label><input id="njSal"></div>
        <div class="form-group"><label>标签</label><input id="njTags"></div>
        <div class="form-group"><label>类型</label><select id="njType"><option>全职</option><option>远程</option></select></div>
        <div class="form-group"><label>来源</label><select id="njChannel"><option>官网</option><option>拉勾</option><option>Boss</option></select></div>
        <div class="form-group"><label>描述</label><textarea id="njDesc"></textarea></div>
        <div class="form-group"><label>要求</label><input id="njReq"></div>
        <button class="btn btn-primary" onclick="postNewJob()">发布</button>
    `);
}
function postNewJob() {
    const title = document.getElementById('njTitle').value.trim();
    if (!title) return toast('名称必填');
    const jobs = getDB(DB.jobs) || [];
    const newId = jobs.length ? Math.max(...jobs.map(j => j.id)) + 1 : 1;
    jobs.push({
        id: newId, title,
        location: document.getElementById('njLoc').value || '未指定',
        salary: document.getElementById('njSal').value || '面议',
        tags: document.getElementById('njTags').value,
        type: document.getElementById('njType').value,
        channel: document.getElementById('njChannel').value,
        desc: document.getElementById('njDesc').value,
        requirements: document.getElementById('njReq').value,
        companyId: 1, hot: false, urgent: false
    });
    setDB(DB.jobs, jobs);
    closeModal();
    renderHRJobTable();
    toast('发布成功');
}
function editJob(id) {
    const job = getDB(DB.jobs).find(j => j.id === id);
    if (!job) return;
    showModal('编辑职位', `
        <div class="form-group"><label>名称</label><input id="eTitle" value="${job.title}"></div>
        <div class="form-group"><label>地点</label><input id="eLoc" value="${job.location}"></div>
        <div class="form-group"><label>薪资</label><input id="eSal" value="${job.salary}"></div>
        <div class="form-group"><label>标签</label><input id="eTags" value="${job.tags}"></div>
        <div class="form-group"><label>要求</label><input id="eReq" value="${job.requirements||''}"></div>
        <button class="btn btn-primary" onclick="saveJobEdit(${id})">保存</button>
    `);
}
function saveJobEdit(id) {
    const jobs = getDB(DB.jobs);
    const job = jobs.find(j => j.id === id);
    if (!job) return;
    job.title = document.getElementById('eTitle').value;
    job.location = document.getElementById('eLoc').value;
    job.salary = document.getElementById('eSal').value;
    job.tags = document.getElementById('eTags').value;
    job.requirements = document.getElementById('eReq').value;
    setDB(DB.jobs, jobs);
    closeModal();
    renderHRJobTable();
    toast('职位已更新');
}
function deleteJob(id) {
    const jobs = getDB(DB.jobs);
    const job = jobs.find(j => j.id === id);
    if (!job) return;
    if (!confirm(`删除职位【${job.title}】？`)) return;
    const title = job.title;
    const newJobs = jobs.filter(j => j.id !== id);
    setDB(DB.jobs, newJobs);
    const cands = getDB(DB.candidates);
    if (cands[title]) { delete cands[title]; setDB(DB.candidates, cands); }
    const apps = getDB(DB.apps).filter(a => a.jobTitle !== title);
    setDB(DB.apps, apps);
    toast('职位已删除');
    renderHRJobTable();
}

// 候选人管理
function openCandidates(jobTitle) {
    const cands = getDB(DB.candidates)[jobTitle] || [];
    let html = `<h3>${jobTitle} 候选人 (${cands.length})</h3>
        <div class="filter-bar">
            <input id="cSearch" placeholder="搜索姓名" style="width:150px;">
            <select id="fScore"><option value="0">全部分数</option><option value="80">80+</option><option value="60">60+</option></select>
            <select id="fStatus"><option value="">全部状态</option><option>待查看</option><option>通过</option><option>面试邀请</option><option>不合适</option></select>
            <button class="btn btn-sm btn-outline" onclick="updateCandidateTable('${jobTitle}')">筛选</button>
            <button class="btn btn-sm btn-success" onclick="batchPass('${jobTitle}')">批量通过</button>
        </div>
        <table><thead><tr><th>姓名</th><th>年限</th><th>AI分</th><th>附件</th><th>状态</th><th>操作</th></tr></thead><tbody id="candBody"></tbody></table>
        <button class="btn btn-primary" onclick="exportCandidates('${jobTitle}')">📥 导出CSV</button>`;
    showModal('候选人管理', html);
    updateCandidateTable(jobTitle);
}
function updateCandidateTable(jobTitle) {
    const cands = getDB(DB.candidates)[jobTitle] || [];
    const search = document.getElementById('cSearch')?.value.toLowerCase() || '';
    const scoreFilter = parseInt(document.getElementById('fScore')?.value || '0');
    const statusFilter = document.getElementById('fStatus')?.value || '';
    let filtered = cands.filter(c => {
        if (search && !c.name.toLowerCase().includes(search)) return false;
        if (scoreFilter > 0 && c.score < scoreFilter) return false;
        if (statusFilter && c.status !== statusFilter) return false;
        return true;
    });
    const tbody = document.getElementById('candBody');
    if (!tbody) return;
    tbody.innerHTML = filtered.map(c => `
        <tr>
            <td>${c.name}</td><td>${c.years}年</td>
            <td><span class="badge ${c.score>=80?'badge-success':'badge-info'}">${c.score}分</span></td>
            <td>${c.attachment ? `<a href="#" onclick="downloadAttachment('${c.attachment}')" class="badge badge-info">📎 下载</a>` : '-'}</td>
            <td><span class="badge ${c.status==='通过'?'badge-success':c.status==='面试邀请'?'badge-info':'badge-danger'}">${c.status}</span></td>
            <td style="display:flex; gap:4px; flex-wrap:wrap;">
                <button class="btn btn-sm btn-outline" onclick="viewResumeDetail('${jobTitle}','${c.name}')">查看</button>
                <button class="btn btn-sm btn-outline" onclick="aiEvaluate('${jobTitle}','${c.name}')">AI</button>
                <button class="btn btn-sm btn-success" onclick="updateCandidateStatus('${jobTitle}','${c.name}','通过')">✓</button>
                <button class="btn btn-sm btn-primary" onclick="sendInterviewInvite('${jobTitle}','${c.name}')">💬面试</button>
                <button class="btn btn-sm btn-danger" onclick="updateCandidateStatus('${jobTitle}','${c.name}','不合适')">✗</button>
                <button class="btn btn-sm btn-danger" onclick="deleteCandidate('${jobTitle}','${c.name}')">🗑️</button>
                <button class="btn btn-sm btn-outline" onclick="addToTalentPool('${jobTitle}','${c.name}')">⭐</button>
            </td>
        </tr>
    `).join('');
}
function downloadAttachment(fileName) {
    const content = `这是模拟的简历附件：${fileName}`;
    const blob = new Blob([content], { type: 'text/plain' });
    const a = document.createElement('a');
    a.href = URL.createObjectURL(blob);
    a.download = fileName;
    a.click();
    toast('模拟下载：' + fileName);
}
function viewResumeDetail(jobTitle, name) {
    const cand = getDB(DB.candidates)[jobTitle].find(c => c.name === name);
    if (!cand) return;
    showModal(`📄 ${name} 的简历`, `
        <p><strong>姓名：</strong>${cand.name}</p>
        <p><strong>工作年限：</strong>${cand.years}年 | <strong>学历：</strong>${cand.edu}</p>
        <p><strong>技能标签：</strong>${cand.keywords}</p>
        <p><strong>简历内容：</strong></p>
        <div style="background:var(--bg); padding:12px;">${cand.resume || '无'}</div>
        ${cand.attachment ? `<p><strong>附件：</strong><a href="#" onclick="downloadAttachment('${cand.attachment}')">📎 ${cand.attachment}</a></p>` : ''}
    `);
}
function deleteCandidate(jobTitle, name) {
    if (!confirm(`删除候选人 ${name}？`)) return;
    const cands = getDB(DB.candidates);
    if (cands[jobTitle]) {
        cands[jobTitle] = cands[jobTitle].filter(c => c.name !== name);
        setDB(DB.candidates, cands);
        toast(`已删除候选人 ${name}`);
        updateCandidateTable(jobTitle);
    }
}
function batchPass(jobTitle) {
    const cands = getDB(DB.candidates)[jobTitle];
    if (!cands) return;
    cands.forEach(c => { if (c.status === '待查看') c.status = '通过'; });
    setDB(DB.candidates, getDB(DB.candidates));
    toast('已批量通过');
    updateCandidateTable(jobTitle);
}
function updateCandidateStatus(jobTitle, name, status) {
    const cands = getDB(DB.candidates);
    if (cands[jobTitle]) {
        const cand = cands[jobTitle].find(c => c.name === name);
        if (cand) cand.status = status;
        setDB(DB.candidates, cands);
        updateCandidateTable(jobTitle);
    }
}
function sendInterviewInvite(jobTitle, name) {
    let email = null;
    const resumes = getDB(DB.resumes);
    for (let e in resumes) { if (resumes[e].name === name) { email = e; break; } }
    const date = new Date().toISOString().split('T')[0];
    const ivs = getDB(DB.interviews);
    ivs.push({ jobTitle, candidateName: name, candidateEmail: email, date });
    setDB(DB.interviews, ivs);
    updateCandidateStatus(jobTitle, name, '面试邀请');
    if (email) addNotification(email, `面试邀请：${jobTitle} 日期 ${date}`);
    toast('已发送');
}
function aiEvaluate(jobTitle, name) {
    const cand = getDB(DB.candidates)[jobTitle].find(c => c.name === name);
    if (!cand) return;
    showModal('AI评估', `
        <p><strong>${name}</strong> - ${jobTitle}</p>
        <div style="background:var(--bg); padding:10px;">${cand.resume||'无'}</div>
        <div id="aiResult"></div>
        <button class="btn btn-primary" onclick="runAi('${jobTitle}','${name}')">执行评估</button>
    `);
}
function runAi(jobTitle, name) {
    const cand = getDB(DB.candidates)[jobTitle].find(c => c.name === name);
    if (!cand) return;
    const kw = jobTitle.toLowerCase().split(/[\s,]+/);
    const rl = cand.resume.toLowerCase();
    let skill=0; kw.forEach(k=>{if(rl.includes(k))skill+=8;}); skill=Math.min(skill,40);
    const total = skill + (rl.includes('年')?25:15) + (rl.includes('硕士')?14:12) + (rl.includes('项目')?10:5);
    document.getElementById('aiResult').innerHTML = `<p>总分：<strong>${total}</strong>/100 | 技能：${skill}</p><p>${total>=80?'✅ 高度匹配':total>=60?'🟡 基本匹配':'🔴 低'}</p>`;
    cand.score = total;
    setDB(DB.candidates, getDB(DB.candidates));
}
function exportCandidates(jobTitle) {
    const cands = getDB(DB.candidates)[jobTitle] || [];
    const csv = '姓名,年限,学历,评分,状态,附件\n' + cands.map(c => `${c.name},${c.years},${c.edu},${c.score},${c.status},${c.attachment||''}`).join('\n');
    const blob = new Blob([csv], { type: 'text/csv' });
    const a = document.createElement('a');
    a.href = URL.createObjectURL(blob);
    a.download = `${jobTitle}.csv`;
    a.click();
}
function addToTalentPool(jobTitle, name) {
    const cand = getDB(DB.candidates)[jobTitle].find(c => c.name === name);
    if (!cand) return;
    const pool = getDB(DB.talentPool) || [];
    if (pool.find(p => p.name === name && p.jobTitle === jobTitle)) return toast('已在人才库');
    pool.push({ name, jobTitle, score: cand.score, resume: cand.resume });
    setDB(DB.talentPool, pool);
    toast('已加入人才库');
}

// ===================== HR 人才库 =====================
function renderHRTalent() {
    const pool = getDB(DB.talentPool) || [];
    document.getElementById('pageContainer').innerHTML = `<div class="card"><h2>👥 人才库</h2>${pool.map(p => `<div class="job-item"><div>${p.name} - ${p.jobTitle} (${p.score}分)</div><button class="btn btn-sm btn-danger" onclick="removeFromTalent('${p.name}')">移除</button></div>`).join('') || '<p>暂无</p>'}</div>`;
}
function removeFromTalent(name) {
    let pool = getDB(DB.talentPool) || [];
    pool = pool.filter(p => p.name !== name);
    setDB(DB.talentPool, pool);
    renderHRTalent();
}

// ===================== HR 消息 =====================
function renderHRMessages() {
    const chats = getDB(DB.chats) || {};
    const email = curUser().email;
    const threads = Object.keys(chats).filter(k => k.includes(email));
    document.getElementById('pageContainer').innerHTML = `<div class="card"><h2>💬 消息</h2>${threads.map(k => `<div style="cursor:pointer;" onclick="openChat('${k.split('_')[1]}','${k}')">💬 ${k.split('_')[0]} - ${k.split('_')[1]}</div>`).join('') || '<p>暂无</p>'}</div>`;
}

// ===================== HR 驾驶舱 =====================
function renderHRDashboard() {
    const jobs = getDB(DB.jobs);
    const cands = getDB(DB.candidates);
    const totalCands = Object.values(cands).flat().length;
    const ivs = getDB(DB.interviews).length;
    const passed = Object.values(cands).flat().filter(c => c.status === '通过').length;
    // 渠道统计
    const channels = {};
    jobs.forEach(j => { channels[j.channel] = (channels[j.channel] || 0) + (cands[j.title]?.length || 0); });
    let channelHtml = Object.entries(channels).map(([ch, count]) => `<div class="stat-card"><h3>${ch}</h3><div class="stat-value">${count}</div></div>`).join('');
    const chartData = jobs.map(j => ({ title: j.title.substring(0,6), count: (cands[j.title]||[]).length }));
    const maxCount = Math.max(...chartData.map(d => d.count), 1);
    let chartHtml = chartData.map(d => `<div style="display:flex; flex-direction:column; align-items:center; flex:1;"><div class="chart-bar-item" style="height:${(d.count/maxCount)*100}%;"></div><div class="chart-bar-label">${d.title}</div></div>`).join('');
    document.getElementById('pageContainer').innerHTML = `
    <div class="dashboard-grid">
        <div class="stat-card"><h3>总职位</h3><div class="stat-value">${jobs.length}</div></div>
        <div class="stat-card"><h3>总候选人</h3><div class="stat-value">${totalCands}</div></div>
        <div class="stat-card"><h3>面试安排</h3><div class="stat-value">${ivs}</div></div>
        <div class="stat-card"><h3>通过率</h3><div class="stat-value">${totalCands?Math.round(passed/totalCands*100):0}%</div></div>
    </div>
    <div class="card"><h3>📊 渠道候选人来源</h3><div class="dashboard-grid">${channelHtml}</div></div>
    <div class="card"><h3>📊 各职位候选人数量</h3><div class="chart-bar">${chartHtml}</div></div>`;
}

// ===================== HR 设置 =====================
function renderHRSettings() {
    const members = getDB(DB.teamMembers) || [];
    document.getElementById('pageContainer').innerHTML = `
    <div class="card">
        <h3>🛠️ 团队管理</h3>
        <input id="teamEmail" placeholder="成员邮箱"><button onclick="addTeamMember()">添加</button>
        <div>${members.map(m => `<span class="badge badge-info">${m}</span>`).join('')}</div>
    </div>
    <div class="card">
        <h3>📄 面试评价模板</h3>
        <textarea id="tplText" placeholder="评价维度..."></textarea><button onclick="saveInterviewTpl()">保存</button>
    </div>`;
}
function addTeamMember() {
    const email = document.getElementById('teamEmail').value.trim();
    if (!email) return;
    const members = getDB(DB.teamMembers) || [];
    members.push(email);
    setDB(DB.teamMembers, members);
    toast('已添加');
    renderHRSettings();
}
function saveInterviewTpl() {
    const text = document.getElementById('tplText').value;
    setDB(DB.interviewTemplates, text);
    toast('模板已保存');
}

// ===================== 登录/注册/退出 =====================
function showLogin() {
    showModal('登录', `
        <input id="loginEmail" placeholder="邮箱" style="width:100%; margin-bottom:10px;">
        <input id="loginPassword" type="password" placeholder="密码" style="width:100%; margin-bottom:10px;">
        <button class="btn btn-primary" onclick="login()">登录</button>
        <p>没有账号？ <a href="#" onclick="closeModal(); showRegister(); return false;">注册</a></p>
    `);
}
function showRegister() {
    showModal('注册', `
        <input id="regEmail" placeholder="邮箱" style="width:100%; margin-bottom:10px;">
        <input id="regPassword" type="password" placeholder="密码" style="width:100%; margin-bottom:10px;">
        <input id="regConfirm" type="password" placeholder="确认密码" style="width:100%; margin-bottom:10px;">
        <select id="regRole"><option value="jobseeker">求职者</option><option value="hr">HR</option></select>
        <button class="btn btn-primary" onclick="register()">注册</button>
        <p>已有账号？ <a href="#" onclick="closeModal(); showLogin(); return false;">登录</a></p>
    `);
}
function login() {
    const email = document.getElementById('loginEmail').value.trim();
    const pwd = document.getElementById('loginPassword').value;
    const user = (getDB(DB.users) || []).find(u => u.email === email && u.password === pwd);
    if (!user) return toast('邮箱或密码错误');
    setDB(DB.curr, email);
    closeModal();
    buildNav();
    renderPage(user.role === 'hr' ? 'hr-jobs' : 'js-jobs');
    toast('登录成功');
}
function register() {
    const email = document.getElementById('regEmail').value.trim();
    const pwd = document.getElementById('regPassword').value;
    const confirm = document.getElementById('regConfirm').value;
    if (!email.includes('@')) return toast('邮箱格式错误');
    if (pwd.length < 6) return toast('密码至少6位');
    if (pwd !== confirm) return toast('密码不一致');
    const role = document.getElementById('regRole').value;
    const users = getDB(DB.users) || [];
    if (users.find(u => u.email === email)) return toast('邮箱已注册');
    users.push({ email, password: pwd, role });
    setDB(DB.users, users);
    setDB(DB.curr, email);
    closeModal();
    buildNav();
    renderPage(role === 'hr' ? 'hr-jobs' : 'js-jobs');
    toast('注册成功');
}
function logout() {
    localStorage.removeItem(DB.curr);
    toast('已退出');
    buildNav();
    renderPage('js-jobs');
}
function changePwd() {
    const oldPwd = document.getElementById('oldPwd').value;
    const newPwd = document.getElementById('newPwd').value;
    const users = getDB(DB.users);
    const user = users.find(u => u.email === curUser().email);
    if (!user || user.password !== oldPwd) return toast('原密码错误');
    user.password = newPwd;
    setDB(DB.users, users);
    toast('密码已修改');
}
function deleteAccount() {
    const email = curUser().email;
    let users = getDB(DB.users).filter(u => u.email !== email);
    setDB(DB.users, users);
    localStorage.removeItem(DB.curr);
    toast('账户已注销');
    buildNav();
    renderPage('js-jobs');
}

// ===================== 模态框 =====================
function showModal(title, html) {
    const overlay = document.createElement('div');
    overlay.className = 'modal-overlay show';
    overlay.id = 'dynModal';
    overlay.innerHTML = `<div class="modal"><button class="close-btn" onclick="closeModal()">✖</button><h3>${title}</h3>${html}</div>`;
    overlay.onclick = function(e) { if (e.target === overlay) closeModal(); };
    document.body.appendChild(overlay);
}
function closeModal() {
    const m = document.getElementById('dynModal'); if (m) m.remove();
}

// 启动
window.onload = () => {
    buildNav();
    renderPage('js-jobs');
};
</script>
</body>
</html>

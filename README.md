<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <title>لوحة التحكم - المسؤول</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.rtl.min.css" rel="stylesheet">
    <style>
        body { background-color: #f8f9fa; }
        .sidebar { width: 250px; height: 100vh; background: #212529; position: fixed; right: 0; top: 0; color: white; padding: 20px; }
        .main-content { margin-right: 250px; padding: 30px; }
        .status-badge { padding: 5px 10px; border-radius: 15px; font-size: 0.8rem; font-weight: bold; }
        .bg-new { background-color: #ffc107; color: #000; }
        .bg-process { background-color: #0dcaf0; color: #fff; }
        .bg-closed { background-color: #198754; color: #fff; }
    </style>
</head>
<body>

<div class="sidebar">
    <h4 class="text-center mb-4">لوحة الإدارة</h4>
    <hr>
    <button class="btn btn-outline-light w-100 mb-3" onclick="show('tickets')">📋 البلاغات</button>
    <button class="btn btn-outline-light w-100 mb-3" onclick="show('devices')">💻 جرد الأجهزة</button>
    <hr>
    <button class="btn btn-danger w-100" onclick="clearAll()">مسح الكل</button>
</div>

<div class="main-content">

    <!-- قسم البلاغات -->
    <div id="tickets">
        <div class="d-flex justify-content-between align-items-center mb-4">
            <h3>إدارة البلاغات</h3>
            <span class="badge bg-primary" id="ticketCount">0 بلاغات</span>
        </div>
        
        <div class="card shadow-sm">
            <table class="table table-hover mb-0">
                <thead class="table-dark">
                    <tr>
                        <th>المستخدم</th>
                        <th>العنوان</th>
                        <th>رقم الجهاز</th>
                        <th>الحالة</th>
                        <th>تحديث الحالة</th>
                        <th>تفاصيل</th>
                        <th>إجراء</th>
                    </tr>
                </thead>
                <tbody id="table"></tbody>
            </table>
        </div>
    </div>

    <!-- قسم جرد الأجهزة -->
    <div id="devices" style="display:none;">
        <h3>جرد الأجهزة المسجلة</h3>
        <p class="text-muted">يتم عرض الأجهزة التي تم رفع بلاغات عليها تلقائياً</p>
        <div class="row" id="devicesList"></div>
    </div>

</div>

<!-- مودال عرض التفاصيل -->
<div class="modal fade" id="detailsModal" tabindex="-1">
  <div class="modal-dialog">
    <div class="modal-content">
      <div class="modal-header">
        <h5 class="modal-title">تفاصيل البلاغ</h5>
        <button type="button" class="btn-close" data-bs-dismiss="modal"></button>
      </div>
      <div class="modal-body" id="detailsContent"></div>
    </div>
  </div>
</div>

<script>
function show(x) {
    document.getElementById("tickets").style.display = "none";
    document.getElementById("devices").style.display = "none";
    document.getElementById(x).style.display = "block";
    
    if(x === 'devices') loadDevices();
}

function load() {
    let tickets = JSON.parse(localStorage.getItem("tickets")) || [];
    let table = document.getElementById("table");
    document.getElementById("ticketCount").innerText = tickets.length + " بلاغ";
    table.innerHTML = "";

    tickets.forEach((t, i) => {
        let statusClass = t.status === 'جديد' ? 'bg-new' : (t.status === 'قيد المعالجة' ? 'bg-process' : 'bg-closed');
        
        table.innerHTML += `
        <tr>
            <td><strong>${t.user}</strong></td>
            <td>${t.title}</td>
            <td><code>${t.device || 'N/A'}</code></td>
            <td><span class="status-badge ${statusClass}">${t.status}</span></td>
            <td>
                <select class="form-select form-select-sm" onchange="update(${i}, this.value)">
                    <option value="جديد" ${t.status === 'جديد' ? 'selected' : ''}>جديد</option>
                    <option value="قيد المعالجة" ${t.status === 'قيد المعالجة' ? 'selected' : ''}>قيد المعالجة</option>
                    <option value="تم الإغلاق" ${t.status === 'تم الإغلاق' ? 'selected' : ''}>تم الإغلاق</option>
                </select>
            </td>
            <td>
                <button class="btn btn-sm btn-info" onclick="showDetails(${i})">👁️ عرض</button>
            </td>
            <td>
                <button class="btn btn-sm btn-outline-danger" onclick="deleteTicket(${i})">حذف</button>
            </td>
        </tr>`;
    });
}

function showDetails(i) {
    let tickets = JSON.parse(localStorage.getItem("tickets"));
    let t = tickets[i];

    document.getElementById("detailsContent").innerHTML = `
        <p><strong>المستخدم:</strong> ${t.user}</p>
        <p><strong>العنوان:</strong> ${t.title}</p>
        <p><strong>رقم الجهاز:</strong> ${t.device || 'N/A'}</p>
        <p><strong>الحالة:</strong> ${t.status}</p>
        <hr>
        <p><strong>وصف المشكلة:</strong></p>
        <div class="alert alert-secondary">${t.desc || 'لا يوجد وصف'}</div>
    `;

    let modal = new bootstrap.Modal(document.getElementById('detailsModal'));
    modal.show();
}

function update(i, newStatus) {
    let tickets = JSON.parse(localStorage.getItem("tickets"));
    tickets[i].status = newStatus;
    localStorage.setItem("tickets", JSON.stringify(tickets));
    load();
}

function deleteTicket(i) {
    if(confirm("هل أنت متأكد من حذف هذا البلاغ؟")) {
        let tickets = JSON.parse(localStorage.getItem("tickets"));
        tickets.splice(i, 1);
        localStorage.setItem("tickets", JSON.stringify(tickets));
        load();
    }
}

function loadDevices() {
    let tickets = JSON.parse(localStorage.getItem("tickets")) || [];
    let devicesDiv = document.getElementById("devicesList");
    devicesDiv.innerHTML = "";

    let uniqueDevices = [...new Set(tickets.map(t => t.device))].filter(d => d);

    if(uniqueDevices.length === 0) {
        devicesDiv.innerHTML = "<div class='col-12'><div class='alert alert-info'>لا توجد أجهزة</div></div>";
        return;
    }

    uniqueDevices.forEach(devId => {
        let count = tickets.filter(t => t.device === devId).length;
        devicesDiv.innerHTML += `
            <div class="col-md-4 mb-3">
                <div class="card border-primary">
                    <div class="card-body text-center">
                        <h5 class="card-title text-primary">${devId}</h5>
                        <p class="card-text text-muted">عدد البلاغات: ${count}</p>
                    </div>
                </div>
            </div>`;
    });
}

function clearAll() {
    if(confirm("سيتم مسح كافة البيانات! هل أنت متأكد؟")) {
        localStorage.removeItem("tickets");
        load();
    }
}

load();
</script>

<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js"></script>

</body>
</html>

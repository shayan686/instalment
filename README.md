<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>Installment Business App</title>

<style>
body{
    font-family: Arial;
    background:#f2f4f8;
    margin:0;
}

header{
    background:#2c3e50;
    color:white;
    padding:15px;
    text-align:center;
}

nav{
    display:flex;
    background:#34495e;
}

nav button{
    flex:1;
    padding:12px;
    color:white;
    background:none;
    border:none;
    cursor:pointer;
}

nav button:hover{
    background:#2c3e50;
}

section{
    display:none;
    padding:20px;
}

section.active{
    display:block;
}

input, button{
    padding:8px;
    margin:5px 0;
}

table{
    width:100%;
    border-collapse: collapse;
    margin-top:15px;
}

th,td{
    border:1px solid #ddd;
    padding:8px;
    text-align:center;
}

th{
    background:#2c3e50;
    color:white;
}

.add-btn{
    background:#27ae60;
    color:white;
    border:none;
}
</style>
</head>

<body>

<header>
<h2>Installment Business Manager</h2>
</header>

<nav>
<button onclick="showTab('customers')">Customers</button>
<button onclick="showTab('daily')">Daily Register</button>
<button onclick="showTab('monthly')">Monthly Register</button>
</nav>

<!-- ================= CUSTOMERS ================= -->
<section id="customers" class="active">
<h3>Add Customer</h3>

<input id="cname" placeholder="Customer Name">
<input id="cphone" placeholder="Phone">
<input id="camount" placeholder="Total Amount" type="number">
<input id="cplan" placeholder="Installment Plan (months)">
<br>
<button class="add-btn" onclick="addCustomer()">Add</button>

<table id="customerTable">
<tr>
<th>Name</th><th>Phone</th><th>Total</th><th>Plan</th>
</tr>
</table>
</section>

<!-- ================= DAILY ================= -->
<section id="daily">
<h3>Daily Payments</h3>

<input id="dname" placeholder="Customer Name">
<input id="damount" placeholder="Paid Amount" type="number">
<br>
<button class="add-btn" onclick="addDaily()">Add Payment</button>

<table id="dailyTable">
<tr>
<th>Date</th><th>Name</th><th>Amount</th>
</tr>
</table>
</section>

<!-- ================= MONTHLY ================= -->
<section id="monthly">
<h3>Monthly Summary</h3>

<button onclick="calculateMonthly()">Calculate</button>

<h4 id="monthlyTotal"></h4>

<table id="monthlyTable">
<tr>
<th>Month</th><th>Total Collection</th>
</tr>
</table>
</section>


<script>
function showTab(id){
    document.querySelectorAll("section").forEach(s=>s.classList.remove("active"));
    document.getElementById(id).classList.add("active");
}

/* ------------------ Customers ------------------ */
let customers = JSON.parse(localStorage.getItem("customers")) || [];

function saveCustomers(){
    localStorage.setItem("customers", JSON.stringify(customers));
}

function addCustomer(){
    let obj = {
        name:cname.value,
        phone:cphone.value,
        amount:camount.value,
        plan:cplan.value
    };
    customers.push(obj);
    saveCustomers();
    renderCustomers();
}

function renderCustomers(){
    customerTable.innerHTML = `
    <tr>
    <th>Name</th><th>Phone</th><th>Total</th><th>Plan</th>
    </tr>`;
    customers.forEach(c=>{
        customerTable.innerHTML +=
        `<tr>
        <td>${c.name}</td>
        <td>${c.phone}</td>
        <td>${c.amount}</td>
        <td>${c.plan}</td>
        </tr>`;
    });
}

/* ------------------ Daily ------------------ */
let daily = JSON.parse(localStorage.getItem("daily")) || [];

function saveDaily(){
    localStorage.setItem("daily", JSON.stringify(daily));
}

function addDaily(){
    let obj = {
        date:new Date().toLocaleDateString(),
        name:dname.value,
        amount:Number(damount.value)
    };
    daily.push(obj);
    saveDaily();
    renderDaily();
}

function renderDaily(){
    dailyTable.innerHTML = `
    <tr>
    <th>Date</th><th>Name</th><th>Amount</th>
    </tr>`;
    daily.forEach(d=>{
        dailyTable.innerHTML +=
        `<tr>
        <td>${d.date}</td>
        <td>${d.name}</td>
        <td>${d.amount}</td>
        </tr>`;
    });
}

/* ------------------ Monthly ------------------ */
function calculateMonthly(){
    let map = {};

    daily.forEach(d=>{
        let month = new Date(d.date).toLocaleString('default',{month:'short', year:'numeric'});
        map[month] = (map[month]||0)+d.amount;
    });

    monthlyTable.innerHTML =
    `<tr><th>Month</th><th>Total Collection</th></tr>`;

    let total = 0;

    for(let m in map){
        total += map[m];
        monthlyTable.innerHTML +=
        `<tr><td>${m}</td><td>${map[m]}</td></tr>`;
    }

    monthlyTotal.innerText = "Grand Total: " + total;
}

/* init */
renderCustomers();
renderDaily();
</script>

</body>
</html>

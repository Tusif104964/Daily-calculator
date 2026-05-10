# Daily-calculator
This project made for daily counting 
<!DOCTYPE html>
<html lang="bn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Daily হিসাব</title>

<style>
    body {
        font-family: Arial, sans-serif;
        background: #f4f6f9;
        margin: 0;
        padding: 20px;
    }

    .container {
        max-width: 600px;
        margin: auto;
        background: white;
        padding: 20px;
        border-radius: 10px;
        box-shadow: 0 5px 15px rgba(0,0,0,0.1);
    }

    h1 {
        text-align: center;
        color: #333;
    }

    input, select {
        width: 100%;
        padding: 10px;
        margin: 8px 0;
        border: 1px solid #ccc;
        border-radius: 5px;
    }

    button {
        width: 100%;
        padding: 10px;
        background: #28a745;
        color: white;
        border: none;
        border-radius: 5px;
        cursor: pointer;
        font-size: 16px;
    }

    button:hover {
        background: #218838;
    }

    .summary {
        display: flex;
        justify-content: space-between;
        margin-top: 15px;
        padding: 10px;
        background: #e9ecef;
        border-radius: 5px;
    }

    ul {
        list-style: none;
        padding: 0;
    }

    li {
        background: #f8f9fa;
        margin: 5px 0;
        padding: 10px;
        border-left: 5px solid #007bff;
        display: flex;
        justify-content: space-between;
    }

    .income { border-left-color: green; }
    .expense { border-left-color: red; }

    .delete {
        background: red;
        color: white;
        border: none;
        padding: 5px 8px;
        border-radius: 3px;
        cursor: pointer;
    }
</style>
</head>

<body>

<div class="container">
    <h1>📊 Daily হিসাব</h1>

    <input type="text" id="desc" placeholder="বিবরণ লিখো (যেমন: খাবার, বেতন)">
    <input type="number" id="amount" placeholder="টাকার পরিমাণ">

    <select id="type">
        <option value="income">আয় (Income)</option>
        <option value="expense">ব্যয় (Expense)</option>
    </select>

    <button onclick="addTransaction()">যোগ করো</button>

    <div class="summary">
        <div>💰 আয়: <span id="income">0</span></div>
        <div>💸 ব্যয়: <span id="expense">0</span></div>
        <div>📌 ব্যালেন্স: <span id="balance">0</span></div>
    </div>

    <ul id="list"></ul>
</div>

<script>
let transactions = JSON.parse(localStorage.getItem("transactions")) || [];

function updateUI() {
    let income = 0, expense = 0;
    const list = document.getElementById("list");
    list.innerHTML = "";

    transactions.forEach((t, index) => {
        const li = document.createElement("li");
        li.classList.add(t.type);

        li.innerHTML = `
            ${t.desc} - ${t.amount} ৳
            <button class="delete" onclick="deleteItem(${index})">X</button>
        `;

        list.appendChild(li);

        if (t.type === "income") income += t.amount;
        else expense += t.amount;
    });

    document.getElementById("income").innerText = income;
    document.getElementById("expense").innerText = expense;
    document.getElementById("balance").innerText = income - expense;

    localStorage.setItem("transactions", JSON.stringify(transactions));
}

function addTransaction() {
    const desc = document.getElementById("desc").value;
    const amount = parseFloat(document.getElementById("amount").value);
    const type = document.getElementById("type").value;

    if (!desc || isNaN(amount)) {
        alert("সব তথ্য পূরণ করো!");
        return;
    }

    transactions.push({ desc, amount, type });

    document.getElementById("desc").value = "";
    document.getElementById("amount").value = "";

    updateUI();
}

function deleteItem(index) {
    transactions.splice(index, 1);
    updateUI();
}

updateUI();
</script>

</body>
</html>

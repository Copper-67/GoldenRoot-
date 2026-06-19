# GoldenRoot-
A research project exploring the upbringing of The USA’s 50 richest people. The project aims to draw conclusions about similarity’s between them as well as determine how interconnected these people are.
<!DOCTYPE html>
<html>
<head>
    <title>Wealth Research Project</title>
    <style>
        body {
            font-family: Arial;
            margin: 40px;
            background: #f5f5f5;
        }

        h1 {
            text-align: center;
        }

        .container {
            background: white;
            padding: 20px;
            border-radius: 10px;
            max-width: 900px;
            margin: auto;
        }

        input {
            margin: 5px;
            padding: 8px;
            width: 180px;
        }

        button {
            padding: 10px 15px;
            margin-top: 10px;
            cursor: pointer;
        }

        table {
            width: 100%;
            margin-top: 20px;
            border-collapse: collapse;
        }

        th, td {
            border: 1px solid #ddd;
            padding: 8px;
            text-align: center;
        }

        th {
            background: #333;
            color: white;
        }
    </style>
</head>

<body>

<div class="container">

    <h1>Wealth & Opportunity Research Project</h1>

    <p>
        Add individuals and analyze patterns in wealth, education, and industry.
    </p>

    <h3>Add Entry</h3>

    <input id="name" placeholder="Name">
    <input id="industry" placeholder="Industry">
    <input id="education" placeholder="Education">
    <input id="wealth" placeholder="Wealth Source">

    <br>

    <button onclick="addEntry()">Add to Dataset</button>
    <button onclick="clearData()">Clear All</button>

    <table>
        <thead>
            <tr>
                <th>Name</th>
                <th>Industry</th>
                <th>Education</th>
                <th>Wealth Source</th>
            </tr>
        </thead>
        <tbody id="tableBody"></tbody>
    </table>

</div>

<script>
    let data = JSON.parse(localStorage.getItem("wealthData")) || [];

    function renderTable() {
        const table = document.getElementById("tableBody");
        table.innerHTML = "";

        data.forEach((item) => {
            const row = `
                <tr>
                    <td>${item.name}</td>
                    <td>${item.industry}</td>
                    <td>${item.education}</td>
                    <td>${item.wealth}</td>
                </tr>
            `;
            table.innerHTML += row;
        });

        localStorage.setItem("wealthData", JSON.stringify(data));
    }

    function addEntry() {
        const name = document.getElementById("name").value;
        const industry = document.getElementById("industry").value;
        const education = document.getElementById("education").value;
        const wealth = document.getElementById("wealth").value;

        if (!name) return;

        data.push({ name, industry, education, wealth });

        document.getElementById("name").value = "";
        document.getElementById("industry").value = "";
        document.getElementById("education").value = "";
        document.getElementById("wealth").value = "";

        renderTable();
    }

    function clearData() {
        if (confirm("Clear all data?")) {
            data = [];
            renderTable();
        }
    }

    renderTable();
</script>

</body>
</html>

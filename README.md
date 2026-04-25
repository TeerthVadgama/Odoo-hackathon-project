const express = require("express");
const app = express();

app.use(express.json());

// In-memory database
let users = [];
let lockers = [
  { id: 1, status: "available" },
  { id: 2, status: "available" },
  { id: 3, status: "available" }
];

// 🔐 Signup
app.post("/signup", (req, res) => {
  const { email, password } = req.body;
  users.push({ email, password, wallet: 0 });
  res.json({ message: "User created" });
});

// 🔐 Login
app.post("/login", (req, res) => {
  const user = users.find(
    u => u.email === req.body.email && u.password === req.body.password
  );

  if (!user) return res.status(400).send("Invalid login");
  res.json(user);
});

// 📦 Get lockers
app.get("/lockers", (req, res) => {
  res.json(lockers);
});

// 📅 Book locker
app.post("/book", (req, res) => {
  const { lockerId, hours } = req.body;

  const locker = lockers.find(l => l.id === lockerId);
  if (!locker || locker.status !== "available")
    return res.status(400).send("Not available");

  let price = 50 * hours;
  if (hours > 3) price *= 0.7;

  locker.status = "occupied";

  const pin = Math.floor(1000 + Math.random() * 9000);

  res.json({ message: "Booked", pin, price });
});

// 💰 Wallet
app.post("/wallet", (req, res) => {
  const { email, amount } = req.body;
  const user = users.find(u => u.email === email);

  user.wallet += amount;
  res.json(user);
});

// 🌐 FRONTEND (UI)
app.get("/", (req, res) => {
  res.send(`
  <!DOCTYPE html>
  <html>
  <head>
    <title>Beach Locker</title>
    <script src="https://cdn.tailwindcss.com"></script>
  </head>

  <body class="bg-blue-100 p-4">

    <h1 class="text-2xl font-bold mb-4">🏖 Beach Locker App</h1>
    <div id="app"></div>

    <script>
      let user = null;

      function renderLogin() {
        document.getElementById("app").innerHTML = \`
          <input id="email" placeholder="Email" class="p-2 m-2 border rounded"><br>
          <input id="pass" type="password" placeholder="Password" class="p-2 m-2 border rounded"><br>
          <button onclick="login()" class="bg-blue-500 text-white p-2 m-2 rounded">Login</button>
          <button onclick="signup()" class="bg-green-500 text-white p-2 m-2 rounded">Signup</button>
        \`;
      }

      async function signup() {
        await fetch("/signup", {
          method:"POST",
          headers:{"Content-Type":"application/json"},
          body: JSON.stringify({
            email: email.value,
            password: pass.value
          })
        });
        alert("Signup successful");
      }

      async function login() {
        const res = await fetch("/login", {
          method:"POST",
          headers:{"Content-Type":"application/json"},
          body: JSON.stringify({
            email: email.value,
            password: pass.value
          })
        });

        if (!res.ok) return alert("Login failed");

        user = await res.json();
        renderHome();
      }

      async function renderHome() {
        const res = await fetch("/lockers");
        const lockers = await res.json();

        let html = "<h2 class='text-xl mb-2'>Available Lockers</h2>";

        lockers.forEach(l => {
          html += \`
            <div class="bg-white p-3 m-2 rounded shadow">
              Locker #\${l.id} - \${l.status}
              \${l.status === "available" 
                ? "<button onclick='book(" + l.id + ")' class='bg-blue-500 text-white px-2 py-1 ml-2 rounded'>Book</button>" 
                : ""}
            </div>
          \`;
        });

        html += \`
          <div class="mt-4">
            <h3>Wallet: ₹\${user.wallet}</h3>
            <button onclick="addMoney()" class="bg-green-500 text-white p-2 rounded mt-2">
              Add ₹100 (UPI)
            </button>
          </div>
        \`;

        document.getElementById("app").innerHTML = html;
      }

      async function book(id) {
        const res = await fetch("/book", {
          method:"POST",
          headers:{"Content-Type":"application/json"},
          body: JSON.stringify({ lockerId:id, hours:4 })
        });

        const data = await res.json();
        alert("PIN: " + data.pin + " | ₹" + data.price);
        renderHome();
      }

      async function addMoney() {
        const res = await fetch("/wallet", {
          method:"POST",
          headers:{"Content-Type":"application/json"},
          body: JSON.stringify({
            email: user.email,
            amount: 100
          })
        });

        user = await res.json();
        renderHome();
      }

      renderLogin();
    </script>

  </body>
  </html>
  `);
});

app.listen(3000, () => console.log("Running on http://localhost:3000"));

import { useState, useEffect } from "react";
import axios from "axios";

const API = "http://localhost:5000";

export default function App() {
  const [user, setUser] = useState(null);
  const [lockers, setLockers] = useState([]);
  const [page, setPage] = useState("login");

  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");

  useEffect(() => {
    fetchLockers();
  }, []);

  const fetchLockers = async () => {
    const res = await axios.get(API + "/lockers");
    setLockers(res.data);
  };

  const signup = async () => {
    await axios.post(API + "/signup", { email, password });
    alert("Signup successful");
  };

  const login = async () => {
    const res = await axios.post(API + "/login", { email, password });
    setUser(res.data);
    setPage("home");
  };

  const bookLocker = async (id) => {
    const res = await axios.post(API + "/book", {
      userId: user.id,
      lockerId: id,
      hours: 4
    });

    alert(`Booked! PIN: ${res.data.pin}`);
    fetchLockers();
  };

  const addMoney = async () => {
    const res = await axios.post(API + "/wallet/add", {
      userId: user.id,
      amount: 100
    });
    setUser(res.data);
  };

  // 🔐 LOGIN PAGE
  if (!user) {
    return (
      <div style={styles.container}>
        <h2>Beach Locker Login</h2>
        <input placeholder="Email" onChange={e => setEmail(e.target.value)} />
        <input type="password" placeholder="Password" onChange={e => setPassword(e.target.value)} />

        <button onClick={login}>Login</button>
        <button onClick={signup}>Signup</button>
      </div>
    );
  }

  // 🏠 HOME PAGE
  return (
    <div style={styles.container}>
      <h2>🏖 Beach Lockers</h2>

      <div style={styles.nav}>
        <button onClick={() => setPage("home")}>Home</button>
        <button onClick={() => setPage("wallet")}>Wallet</button>
        <button onClick={() => setPage("profile")}>Profile</button>
      </div>

      {page === "home" && (
        <>
          {lockers.map(locker => (
            <div key={locker.id} style={styles.card}>
              <h3>Locker #{locker.id}</h3>
              <p>Status: {locker.status}</p>

              {locker.status === "available" && (
                <button onClick={() => bookLocker(locker.id)}>
                  Book
                </button>
              )}
            </div>
          ))}
        </>
      )}

      {page === "wallet" && (
        <div>
          <h3>Wallet: ₹{user.wallet}</h3>
          <button onClick={addMoney}>Add ₹100</button>
        </div>
      )}

      {page === "profile" && (
        <div>
          <h3>{user.email}</h3>
          <button onClick={() => setUser(null)}>Logout</button>
        </div>
      )}
    </div>
  );
}

const styles = {
  container: {
    padding: 20,
    fontFamily: "sans-serif"
  },
  nav: {
    display: "flex",
    gap: 10,
    marginBottom: 20
  },
  card: {
    border: "1px solid #ddd",
    padding: 10,
    margin: 10,
    borderRadius: 10
  }
};

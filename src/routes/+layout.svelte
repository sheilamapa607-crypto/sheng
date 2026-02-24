<script>
</script>

<div class="layout">

  <header class="top-header">
    <div class="hamburger-title">
      <div class="hamburger">&#9776;</div>
      <span class="title-text">IReply Inventory System</span>
    </div>
    <button class="toggle-btn">🌙 Dark Mode</button>
  </header>

  <div class="body">

    <aside class="sidebar">
      <button class="active">Dashboard</button>
      <button>Inventory</button>
      <button>Borrow Laptops</button>
      <button>Reports</button>
    </aside>

   
    <main class="content">

     
      <div class="welcome-box">
        <h3>Welcome!</h3>
        <p>This is your IReply Inventory Dashboard. No laptops have been added yet. No units have been borrowed. No damaged items recorded.</p>
      </div>

      
      <div class="cards">
        <div class="card blue">
          <div class="card-icon">💻</div>
          <div class="card-title">Total Laptops</div>
          <div class="card-total">Total: 0</div>
        </div>

        <div class="card yellow">
          <div class="card-icon">📥</div>
          <div class="card-title">Borrowed</div>
          <div class="card-total">Total: 0</div>
        </div>

        <div class="card red">
          <div class="card-icon">⚠</div>
          <div class="card-title">Damaged</div>
          <div class="card-total">Total: 0</div>
        </div>
      </div>

    </main>
  </div>
</div>

<style>

.layout {
  height:100vh;
  display:flex;
  flex-direction:column;
  font-family:'Segoe UI', Arial, sans-serif;
  background:#f0f4f8;
}


.top-header {
  display:flex;
  justify-content:space-between;
  align-items:center;
  padding:15px 25px;
  background:#1e293b;
  color:white;
}


.hamburger-title {
  display:flex;
  align-items:center;
  gap:10px;
  cursor:pointer;
}
.hamburger {
  font-size:24px;
}
.title-text {
  font-size:18px;
  font-weight:600;
  letter-spacing:0.5px;
}


.toggle-btn {
  background:#3b82f6;
  border:none;
  padding:8px 14px;
  border-radius:6px;
  color:white;
  cursor:pointer;
}


.body {
  display:flex;
  flex:1;
  overflow:hidden;
}


.sidebar {
  width:220px;
  background:#0f766e;
  display:flex;
  flex-direction:column;
  padding:20px;
  gap:12px;
  transition:0.3s;
}
.sidebar button {
  background:none;
  border:none;
  color:white;
  padding:12px;
  cursor:pointer;
  border-radius:8px;
  text-align:left;
  font-weight:500;
  transition:0.2s;
}
.sidebar button:hover {
  background:#14b8a6;
}
.sidebar button.active {
  background:#3b82f6;
}


.content {
  flex:1;
  padding:30px;
  display:flex;
  flex-direction:column;
  gap:25px;
  overflow-y:auto;
}


.cards {
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(180px,1fr));
  gap:20px;
}
.card {
  border-radius:16px;
  color:white;
  display:flex;
  flex-direction:column;
  align-items:center;
  justify-content:center;
  padding:25px;
  height:160px;
  box-shadow:0 8px 25px rgba(0,0,0,0.2);
  transition:0.3s;
}
.card:hover {
  transform:translateY(-5px);
}
.card-icon {
  font-size:40px;
  margin-bottom:10px;
}
.card-title {
  font-weight:500;
  margin-bottom:5px;
  font-size:16px;
}
.card-total {
  font-size:22px;
  font-weight:bold;
}


.blue { background:linear-gradient(135deg,#3b82f6,#1e40af); }
.yellow { background:linear-gradient(135deg,#facc15,#ca8a04); color:black; }
.red { background:linear-gradient(135deg,#ef4444,#991b1b); }


.welcome-box {
  padding:25px;
  background:white;
  border-radius:12px;
  box-shadow:0 6px 18px rgba(0,0,0,0.12);
  text-align:center;
}
.welcome-box h3 {
  margin:0 0 10px 0;
}
.welcome-box p {
  margin:0;
  color:#334155;
}


@media(max-width:768px) {
  .sidebar {
    position:absolute;
    left:-240px;
    top:0;
    height:100%;
    z-index:1000;
  }
  .sidebar.active {
    left:0;
  }
}
</style>
<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>ระบบสั่งซื้อคุกกี้</title>
  <style>
    * { box-sizing: border-box; font-family: 'Prompt', sans-serif; }
    body { background-color: #f0ebf8; margin: 0; padding: 20px; min-height: 100vh; }
    
    .top-bar { max-width: 900px; margin: 0 auto 15px auto; display: flex; justify-content: flex-end; }
    .seller-toggle-btn { background: #673ab7; color: white; border: none; padding: 8px 16px; border-radius: 20px; cursor: pointer; font-weight: 500; box-shadow: 0 2px 4px rgba(0,0,0,0.1); }
    .seller-toggle-btn:hover { background: #512da8; }

    /* --- ฝั่งคนซื้อ --- */
    .buyer-container { width: 100%; max-width: 500px; margin: 0 auto; }
    .card { background: white; padding: 20px; border-radius: 8px; margin-bottom: 12px; box-shadow: 0 1px 3px rgba(0,0,0,0.1); }
    .header { border-top: 8px solid #673ab7; }
    h2 { margin-top: 0; color: #202124; }
    label { display: block; font-weight: 500; margin-bottom: 8px; }
    input, textarea { width: 100%; padding: 8px; border: 1px solid #dadce0; border-radius: 4px; font-size: 14px; outline: none; }
    input:focus, textarea:focus { border-color: #673ab7; }
    .submit-btn { background: #673ab7; color: white; border: none; padding: 10px 24px; border-radius: 4px; cursor: pointer; font-size: 16px; width: 100%; }

    /* --- หน้าต่างใส่รหัสผ่าน --- */
    .login-box { max-width: 400px; margin: 50px auto; background: white; padding: 30px; border-radius: 8px; box-shadow: 0 2px 8px rgba(0,0,0,0.15); text-align: center; display: none; }
    .login-box input { margin: 15px 0; text-align: center; }

    /* --- ฝั่งคนขาย --- */
    .seller-container { max-width: 900px; margin: 0 auto; background: white; padding: 20px; border-radius: 8px; box-shadow: 0 2px 4px rgba(0,0,0,0.1); display: none; }
    .header-bar { display: flex; justify-content: space-between; align-items: center; border-bottom: 3px solid #673ab7; padding-bottom: 10px; }
    table { width: 100%; border-collapse: collapse; margin-top: 15px; }
    th, td { border: 1px solid #dadce0; padding: 10px; text-align: left; }
    th { background: #673ab7; color: white; }
    .delete-btn { background: #d93025; color: white; border: none; padding: 5px 10px; border-radius: 4px; cursor: pointer; }
    .back-btn { background: #757575; color: white; border: none; padding: 6px 12px; border-radius: 4px; cursor: pointer; }
  </style>
</head>
<body>

  <div class="top-bar" id="topBar">
    <button class="seller-toggle-btn" onclick="openSellerLogin()">ปุ่มสำหรับคนขาย</button>
  </div>

  <!-- 1. หน้าสำหรับคนซื้อ -->
  <div class="buyer-container" id="buyerSection">
    <div class="card header">
      <h2>แบบฟอร์มสั่งซื้อคุกกี้</h2>
    </div>

    <form id="cookieForm">
      <div class="card">
        <label>ชื่อ-นามสกุล *</label>
        <input type="text" id="name" required placeholder="กรอกชื่อ-นามสกุล">
      </div>

      <div class="card">
        <label>จำนวนคุกกี้ (ชิ้น) *</label>
        <input type="number" id="amount" min="1" required placeholder="ระบุจำนวน">
      </div>

      <div class="card">
        <label>เบอร์โทรศัพท์ *</label>
        <input type="tel" id="phone" required placeholder="08X-XXX-XXXX">
      </div>

      <div class="card">
        <label>เวลาที่สะดวกรับสินค้า *</label>
        <input type="text" id="deliveryTime" required placeholder="เช่น 14.30 น., ช่วงบ่ายสอง, เที่ยงตรง">
      </div>

      <div class="card">
        <label>ที่อยู่จัดส่ง *</label>
        <textarea id="address" rows="3" required placeholder="กรอกที่อยู่"></textarea>
      </div>

      <button type="submit" class="submit-btn" id="submitBtn">ส่งข้อมูลสั่งซื้อ</button>
    </form>
  </div>

  <!-- 2. หน้าต่างใส่รหัสผ่านคนขาย -->
  <div class="login-box" id="loginSection">
    <h2>เข้าระบบคนขาย</h2>
    <p style="color: #666; font-size: 14px;">กรุณากรอกรหัสผ่านเพื่อจัดการออเดอร์</p>
    <input type="password" id="passwordInput" placeholder="กรอกรหัสผ่าน">
    <button class="submit-btn" onclick="checkPassword()">เข้าสู่ระบบ</button>
    <br><br>
    <button class="back-btn" onclick="showBuyerPage()">กลับหน้าคนซื้อ</button>
  </div>

  <!-- 3. หน้าตารางจัดการออเดอร์สำหรับคนขาย -->
  <div class="seller-container" id="sellerSection">
    <div class="header-bar">
      <h2 style="margin: 0;">รายการสั่งซื้อคุกกี้ออนไลน์</h2>
      <button class="back-btn" onclick="showBuyerPage()">กลับหน้าคนซื้อ</button>
    </div>
    <table>
      <thead>
        <tr>
          <th>#</th>
          <th>เวลาสั่ง</th>
          <th>เวลาจัดส่ง</th>
          <th>ชื่อ-นามสกุล</th>
          <th>จำนวน</th>
          <th>เบอร์โทร</th>
          <th>ที่อยู่</th>
          <th>จัดการ</th>
        </tr>
      </thead>
      <tbody id="orderList"></tbody>
    </table>
  </div>

  <!-- โหลดระบบ Firebase -->
  <script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-app.js"></script>
  <script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-database.js"></script>

  <script>
    // ⚠️ นำค่าจาก Firebase Project Settings มาวางแทนที่ตรงนี้
    const firebaseConfig = {
      apiKey: "ใส่ค่า_apiKey_ของคุณ",
      authDomain: "ใส่ค่า_authDomain_ของคุณ",
      databaseURL: "ใส่ค่า_databaseURL_ของคุณ",
      projectId: "ใส่ค่า_projectId_ของคุณ",
      storageBucket: "ใส่ค่า_storageBucket_ของคุณ",
      messagingSenderId: "ใส่ค่า_messagingSenderId_ของคุณ",
      appId: "ใส่ค่า_appId_ของคุณ"
    };

    firebase.initializeApp(firebaseConfig);
    const database = firebase.database();
    const SECRET_PIN = "12345";

    // --- ส่งข้อมูลขึ้นระบบ Cloud ---
    document.getElementById('cookieForm').addEventListener('submit', function(e) {
      e.preventDefault();

      const submitBtn = document.getElementById('submitBtn');
      submitBtn.disabled = true;
      submitBtn.innerText = 'กำลังส่งข้อมูล...';

      const now = new Date();
      const orderTime = now.toLocaleTimeString('th-TH', { hour: '2-digit', minute: '2-digit' }) + ' น.';

      const newOrder = {
        orderTime: orderTime,
        deliveryTime: document.getElementById('deliveryTime').value,
        name: document.getElementById('name').value,
        amount: document.getElementById('amount').value,
        phone: document.getElementById('phone').value,
        address: document.getElementById('address').value,
        timestamp: Date.now()
      };

      // บันทึกลง Firebase Database (คนละเครื่องก็เห็น)
      database.ref('orders').push(newOrder)
        .then(() => {
          alert('ส่งข้อมูลสั่งซื้อเรียบร้อยแล้ว!');
          this.reset();
        })
        .catch((err) => {
          alert('เกิดข้อผิดพลาด: ' + err.message);
        })
        .finally(() => {
          submitBtn.disabled = false;
          submitBtn.innerText = 'ส่งข้อมูลสั่งซื้อ';
        });
    });

    // --- ระบบสลับหน้า ---
    function showBuyerPage() {
      document.getElementById('topBar').style.display = 'flex';
      document.getElementById('buyerSection').style.display = 'block';
      document.getElementById('loginSection').style.display = 'none';
      document.getElementById('sellerSection').style.display = 'none';
    }

    function openSellerLogin() {
      if (localStorage.getItem('is_seller_logged_in') === 'true') {
        showSellerDashboard();
      } else {
        document.getElementById('topBar').style.display = 'none';
        document.getElementById('buyerSection').style.display = 'none';
        document.getElementById('loginSection').style.display = 'block';
        document.getElementById('sellerSection').style.display = 'none';
      }
    }

    function checkPassword() {
      const inputPass = document.getElementById('passwordInput').value;
      if (inputPass === SECRET_PIN) {
        localStorage.setItem('is_seller_logged_in', 'true');
        showSellerDashboard();
      } else {
        alert('รหัสผ่านไม่ถูกต้อง!');
        document.getElementById('passwordInput').value = '';
      }
    }

    function showSellerDashboard() {
      document.getElementById('topBar').style.display = 'none';
      document.getElementById('buyerSection').style.display = 'none';
      document.getElementById('loginSection').style.display = 'none';
      document.getElementById('sellerSection').style.display = 'block';
      listenForOrders();
    }

    // --- ระบบดึงข้อมูลข้ามเครื่องแบบ Realtime ---
    function listenForOrders() {
      database.ref('orders').on('value', (snapshot) => {
        const tbody = document.getElementById('orderList');
        tbody.innerHTML = '';

        const data = snapshot.val();
        if (!data) {
          tbody.innerHTML = `<tr><td colspan="8" style="text-align:center; color:#888;">ยังไม่มีรายการสั่งซื้อ</td></tr>`;
          return;
        }

        let index = 1;
        const keys = Object.keys(data).reverse(); // เอาอันใหม่ขึ้นก่อน
        
        keys.forEach((key) => {
          const item = data[key];
          tbody.innerHTML += `
            <tr>
              <td>${index++}</td>
              <td><small style="color:#666;">${item.orderTime || '-'}</small></td>
              <td><strong style="color:#673ab7;">${item.deliveryTime}</strong></td>
              <td><strong>${item.name}</strong></td>
              <td>${item.amount} ชิ้น</td>
              <td>${item.phone}</td>
              <td>${item.address}</td>
              <td><button class="delete-btn" onclick="deleteOrder('${key}')">ลบ</button></td>
            </tr>
          `;
        });
      });
    }

    function deleteOrder(key) {
      if (confirm('ต้องการลบรายการนี้ใช่หรือไม่?')) {
        database.ref('orders/' + key).remove();
      }
    }
  </script>

</body>
</html>

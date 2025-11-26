<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Chakravarthi cool drinks & Tiffin Center - Online Order</title>
  <style>
    body { font-family: Arial, sans-serif; margin:0; padding:0; background:#f7f7f7; }
    header { background:#d35400; color:#fff; padding:15px 20px; }
    header h1 { margin:0; }
    nav a { color:#fff; margin-right:15px; text-decoration:none; font-weight:bold; }

    .container { max-width:900px; margin:20px auto; background:#fff; padding:20px;
                 box-shadow:0 0 8px rgba(0,0,0,0.1); }

    .section-title { margin-top:0; border-bottom:2px solid #d35400;
                     display:inline-block; padding-bottom:3px; }

    .menu-grid { display:flex; flex-wrap:wrap; gap:15px; margin-top:10px; }
    .item-card { flex:1 1 160px; border:1px solid #ddd; border-radius:4px;
                 padding:8px; background:#fcfcfc; }
    .item-card h4 { margin:0 0 5px; color:#d35400; }
    .item-card span { display:block; font-size:14px; }

    form label { display:block; margin-top:10px; font-size:14px; }
    form input, form select, form textarea {
      width:100%; padding:7px; margin-top:3px; box-sizing:border-box;
    }

    .btn { margin-top:15px; padding:10px 15px; background:#27ae60; color:#fff;
           border:none; cursor:pointer; border-radius:4px; }
    .btn:hover { background:#1f8a4b; }

    #order-summary { margin-top:15px; padding:10px; display:none;
                     background:#ecf9ec; border:1px solid #b6e3b6; }
  </style>
</head>
<body>
<header>
  <h1>Chakravarthi cool drinks & Tiffin Center</h1>
  <nav>
    <a href="#menu">Menu</a>
    <a href="#order">Online Order</a>
    <a href="#contact">Contact</a>
  </nav>
</header>

<div class="container" id="menu">
  <h2 class="section-title">Today Tiffin Menu</h2>
  <div class="menu-grid">
    <div class="item-card">
      <h4>Idli (4 pcs)</h4>
      <span>₹30</span>
      <label>Qty:
        <input type="number" min="0" value="0" class="qty" data-name="Idli (4)" data-price="30">
      </label>
    </div>
    <div class="item-card">
      <h4>Dosa</h4>
      <span>₹35</span>
      <label>Qty:
        <input type="number" min="0" value="0" class="qty" data-name="Dosa" data-price="35">
      </label>
    </div>
   <div class="item-card">
      <h4>Punugu</h4>
      <span>₹30</span>
      <label>Qty:
        <input type="number" min="0" value="0" class="qty" data-name="Dosa" data-price="35">
      </label>
    </div>
    <div class="item-card">
      <h4>Puri (2 pcs)</h4>
      <span>₹30</span>
      <label>Qty:
        <input type="number" min="0" value="0" class="qty" data-name="Puri (2)" data-price="30">
      </label>
    </div>
       <div class="item-card">
      <h4>Tea</h4>
      <span>₹10</span>
      <label>Qty:
        <input type="number" min="0" value="0" class="qty" data-name="Tea" data-price="10">
      </label>
    </div>
  </div>
</div>

<div class="container" id="order">
  <h2 class="section-title">Place Your Order</h2>
  <form id="orderForm">
    <label>Customer Name:
      <input type="text" id="custName" required>
    </label>

    <label>Mobile No:
      <input type="tel" id="phone" required>
    </label>

    <label>Order Type:
      <select id="orderType">
        <option value="takeaway">Takeaway</option>
        <option value="delivery">Home Delivery (nearby)</option>
      </select>
    </label>

    <label id="addressLabel" style="display:none;">Delivery Address:
      <textarea id="address" rows="3"></textarea>
    </label>

    <label>Preferred Time:
      <input type="time" id="time">
    </label>

    <label>Notes:
      <textarea id="notes" rows="2" placeholder="Less oil, extra chutney, etc."></textarea>
    </label>

    <button type="button" class="btn" onclick="placeOrder()">Submit Order</button>
  </form>

  <div id="order-summary"></div>
</div>

<div class="container" id="contact">
  <h2 class="section-title">Contact</h2>
  <p>Address: Main Road, Bhyravapatnam, Mandavalli Mandal</p>
  <p>Phone: +91-85558 05374</p>
  <p>Open: 6:00 AM – 10:00 AM</p>
</div>

<script>
document.getElementById('orderType').addEventListener('change', function () {
  const label = document.getElementById('addressLabel');
  if (this.value === 'delivery') {
    label.style.display = 'block';
  } else {
    label.style.display = 'none';
  }
});

function placeOrder() {
  const name = document.getElementById('custName').value.trim();
  const phone = document.getElementById('phone').value.trim();
  if (!name || !phone) {
    alert('Please enter Name and Mobile No.');
    return;
  }

  const qtyInputs = document.querySelectorAll('.qty');
  let items = [];
  let total = 0;

  qtyInputs.forEach(input => {
    const qty = parseInt(input.value) || 0;
    if (qty > 0) {
      const price = parseInt(input.getAttribute('data-price'));
      const itemName = input.getAttribute('data-name');
      const itemTotal = qty * price;
      total += itemTotal;
      items.push(itemName + ' x ' + qty + ' = ₹' + itemTotal);
    }
  });

  if (items.length === 0) {
    alert('Please select at least one tiffin item.');
    return;
  }

  const orderType = document.getElementById('orderType').value;
  const address = document.getElementById('address').value.trim();
  const time = document.getElementById('time').value;
  const notes = document.getElementById('notes').value.trim();

  let summary = '<h3>Order Summary</h3>';
  summary += '<p><b>Name:</b> ' + name + '</p>';
  summary += '<p><b>Mobile:</b> ' + phone + '</p>';
  summary += '<p><b>Order Type:</b> ' + (orderType === 'delivery' ? 'Home Delivery' : 'Takeaway') + '</p>';
  if (orderType === 'delivery' && address) {
    summary += '<p><b>Address:</b> ' + address + '</p>';
  }
  if (time) {
    summary += '<p><b>Time:</b> ' + time + '</p>';
  }
  summary += '<ul>';
  items.forEach(i => summary += '<li>' + i + '</li>');
  summary += '</ul>';
  summary += '<p><b>Total:</b> ₹' + total + '</p>';
  if (notes) summary += '<p><b>Notes:</b> ' + notes + '</p>';
  summary += '<p><i>To make this live, connect with backend (PHP / Node / Django) and send orders to your mobile or database.</i></p>';

  const div = document.getElementById('order-summary');
  div.innerHTML = summary;
  div.style.display = 'block';
}
</script>
</body>
</html>

<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>MOCA FASHION</title>
    <style>
      body {
        font-family: Arial, sans-serif;
        margin: 0;
        padding: 0;
        background: #f2f2f2;
      }
      header {
        background: #333;
        color: white;
        padding: 10px 20px;
        display: flex;
        justify-content: space-between;
        align-items: center;
      }
      #adminLoginBtn {
        background: #555;
        color: white;
        border: none;
        padding: 5px 10px;
        cursor: pointer;
        opacity: 0.7;
        transition: opacity 0.3s;
      }
      #adminLoginBtn:hover {
        opacity: 1;
      }
      main {
        display: flex;
        padding: 20px;
        flex-wrap: wrap;
      }
      #side {
        width: 220px;
        margin-right: 20px;
      }
      .section {
        margin-bottom: 20px;
      }
      .section input {
        display: block;
        margin-bottom: 10px;
        padding: 5px;
        width: 100%;
      }
      #productList {
        display: flex;
        flex-wrap: wrap;
        gap: 20px;
        flex: 1;
      }
      .product-item {
        border: 1px solid #ccc;
        padding: 10px;
        background: white;
        width: calc(33.33% - 20px);
        box-sizing: border-box;
      }
      .product-item img {
        max-width: 100%;
        display: block;
        margin-top: 5px;
      }
      .product-item button {
        margin-top: 5px;
        padding: 5px 10px;
        cursor: pointer;
      }
      .buyBtn {
        background: #25d366;
        color: white;
        border: none;
      }
      .buyBtn:hover {
        opacity: 0.8;
      }
      .deleteBtn {
        background: red;
        color: white;
        border: none;
        margin-left: 5px;
      }
      .deleteBtn:hover {
        opacity: 0.8;
      }
    </style>
  </head>
  <body>
    <header>
      <h1>MOCA FASHION</h1>
      <button id="adminLoginBtn" onclick="toggleLoginForm()">
        Admin Login
      </button>
    </header>

    <main>
      <div id="side">
        <div id="loginSection" class="section" style="display: none">
          <h3>Admin Login</h3>
          <input type="text" id="adminUser" placeholder="Username" />
          <input type="password" id="adminPass" placeholder="Password" />
          <button onclick="adminLogin()">Login</button>
          <p id="loginMessage"></p>
        </div>

        <div id="addProductForm" class="section" style="display: none">
          <h3>Add Product</h3>
          <input type="text" id="productNumber" placeholder="Product Number" />
          <input type="text" id="productName" placeholder="Product Name" />
          <input type="number" id="productPrice" placeholder="Price (Rs.)" />
          <input
            type="file"
            id="productImageFile"
            accept="image/*"
            onchange="previewImage(event)"
          />
          <img
            id="imagePreview"
            src=""
            alt="Preview"
            style="display: none; max-width: 150px; margin-bottom: 10px"
          />
          <button onclick="addProduct()">Add Product</button>
        </div>
      </div>

      <div id="productList"></div>
    </main>

    <script>
      const adminUsername = "admin";
      const adminPassword = "ad2025$";
      const whatsappNumber = "94711452570";
      let isAdmin = sessionStorage.getItem("moca_isAdmin") === "true";
      let selectedImageBase64 = "";

      function toggleLoginForm() {
        const loginDiv = document.getElementById("loginSection");
        loginDiv.style.display =
          loginDiv.style.display === "block" ? "none" : "block";
      }

      function adminLogin() {
        const user = document.getElementById("adminUser").value;
        const pass = document.getElementById("adminPass").value;
        if (user === adminUsername && pass === adminPassword) {
          isAdmin = true;
          sessionStorage.setItem("moca_isAdmin", "true");
          document.getElementById("addProductForm").style.display = "block";
          document.getElementById("loginSection").style.display = "none";
          displayProducts();
          alert("Admin login successful!");
        } else {
          document.getElementById("loginMessage").innerText =
            "Invalid credentials!";
        }
      }

      function previewImage(event) {
        const file = event.target.files[0];
        if (!file) return;
        const reader = new FileReader();
        reader.onload = function (e) {
          selectedImageBase64 = e.target.result;
          const imgPreview = document.getElementById("imagePreview");
          imgPreview.src = selectedImageBase64;
          imgPreview.style.display = "block";
        };
        reader.readAsDataURL(file);
      }

      function addProduct() {
        if (!isAdmin) return alert("Only admin can add products.");
        const number = document.getElementById("productNumber").value;
        const name = document.getElementById("productName").value;
        const price = document.getElementById("productPrice").value;
        if (!number || !name || !price || !selectedImageBase64)
          return alert("Fill all fields and select image.");
        let products = JSON.parse(localStorage.getItem("products")) || [];
        products.push({ number, name, price, image: selectedImageBase64 });
        localStorage.setItem("products", JSON.stringify(products));
        document.getElementById("productNumber").value = "";
        document.getElementById("productName").value = "";
        document.getElementById("productPrice").value = "";
        document.getElementById("productImageFile").value = "";
        document.getElementById("imagePreview").style.display = "none";
        selectedImageBase64 = "";
        displayProducts();
      }

      function displayProducts() {
        const productList = document.getElementById("productList");
        productList.innerHTML = "";
        let products = JSON.parse(localStorage.getItem("products")) || [];
        isAdmin = sessionStorage.getItem("moca_isAdmin") === "true";
        products.forEach((p, i) => {
          const div = document.createElement("div");
          div.className = "product-item";
          div.innerHTML = `
        <h3>${p.name}</h3>
        <p>Product Number: ${p.number}</p>
        <p>Price: Rs. ${p.price}</p>
        <img src="${p.image}" alt="${p.name}">
        <button class="buyBtn" onclick="buyProduct('${p.number}','${p.name}','${
            p.price
          }')">Buy</button>
        ${
          isAdmin
            ? `<button class="deleteBtn" onclick="deleteProduct(${i})">Delete</button>`
            : ``
        }
        `;
          productList.appendChild(div);
        });
      }

      function buyProduct(number, name, price) {
        const message = `I want to buy this\nProduct No: ${number}\nProduct Name: ${name}\nPrice: Rs. ${price}`;
        const url = `https://wa.me/${whatsappNumber}?text=${encodeURIComponent(
          message
        )}`;
        window.open(url, "_blank");
      }

      function deleteProduct(index) {
        if (!isAdmin) return alert("Only admin can delete products.");
        let products = JSON.parse(localStorage.getItem("products")) || [];
        products.splice(index, 1);
        localStorage.setItem("products", JSON.stringify(products));
        displayProducts();
      }

      window.onload = function () {
        if (sessionStorage.getItem("moca_isAdmin") === "true") {
          isAdmin = true;
          document.getElementById("addProductForm").style.display = "block";
        }
        displayProducts();
      };
    </script>
  </body>
</html>

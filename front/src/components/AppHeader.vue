<script setup>
import { onMounted } from 'vue'

onMounted(() => {
    let cartId = localStorage.getItem("cartId");
    const cartCountElement = document.getElementById("cart-count");

    if (cartId) {
        fetch(`http://localhost:3000/api/cart/${cartId}`)
            .then(response => {
                if (response.status === 404) {
                    localStorage.removeItem("cartId");
                    location.reload();
                    return;
                }
                return response.json();
            })
            .then(data => {
                if (data) {
                    cartCountElement.textContent = data.totalQuantity;
                }
            });
    } else {
        fetch("http://localhost:3000/api/cart", {
            method: "POST"
        })
            .then(response => response.json())
            .then(data => {
                localStorage.setItem("cartId", data.id);
                cartCountElement.textContent = data.totalQuantity;
            });
    }
});
</script>

<template>
  <header class="header">
    <a href="/" class="logo">KG</a>

    <div class="header-right">
      <nav class="nav-menu">
        <a href="#" class="nav-link">HOME</a>
        <a href="#" class="nav-link">ABOUT</a>
        <a href="#" class="nav-link">TESTIMONIALS</a>
        <a href="#" class="nav-link">BLOG</a>
        <a href="#" class="nav-link">CONTACT</a>
      </nav>

      <a href="/cart" class="cart-btn">
        <span class="store-text">STORE</span>
        <div class="cart-info">
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <circle cx="9" cy="21" r="1"></circle>
            <circle cx="20" cy="21" r="1"></circle>
            <path d="M1 1h4l2.68 13.39a2 2 0 0 0 2 1.61h9.72a2 2 0 0 0 2-1.61L23 6H6"></path>
          </svg>
          CART (<span id="cart-count">0</span>)
        </div>
      </a>
    </div>
  </header>
</template>

<style scoped>
.header {
  padding-top: 18px;
  padding-right: 18px;
  padding-left: 18px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo {
  display: flex;
  align-items: center;
  font-size: 28px;
  font-weight: 900;
  color: #111111;
  text-decoration: none;
}

.header-right {
  display: flex;
  align-items: center;
  gap: 12px;
}

.nav-menu {
  display: flex;
  gap: 32px;
  background-color: #DEDBD4; 
  padding: 14px 24px;
  border-radius: 6px;
}

.nav-link {
  font-size: 12px;
  font-weight: 600;
  color: #000;
  text-decoration: none;
}

.cart-btn {
  display: flex;
  align-items: center;
  gap: 24px;
  background-color: #DEDBD4;
  padding: 12px 24px;
  border-radius: 6px;
  text-decoration: none;
  color: #000;
  font-size: 12px;
  font-weight: 600;
}

.cart-info {
  display: flex;
  align-items: center;
  gap: 8px;
}
</style>
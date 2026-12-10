<script setup>
import { ref, onMounted } from 'vue'
import { useRoute } from 'vue-router'

const route = useRoute()
const product = ref(null)
const loading = ref(true)
const error = ref(null)

// Эта функция делает запрос к твоему серверу
const fetchProduct = async () => {
  try {
    loading.value = true
    // Стучимся на бэкенд за товаром по его slug (из адресной строки)
    const response = await fetch(`/api/products/${route.params.slug}`) 
    
    if (!response.ok) throw new Error('Товар не найден')
    
    // Сохраняем ответ сервера в переменную product
    product.value = await response.json()
  } catch (err) {
    console.error(err)
    error.value = 'Ошибка загрузки'
  } finally {
    loading.value = false
  }
}

// Запускаем функцию при загрузке страницы
onMounted(() => {
  fetchProduct()
})
</script>

<template>
  <div class="product-page">
    <div v-if="loading">Загрузка...</div>
    <div v-else-if="error" style="color: red">{{ error }}</div>

    <template v-else-if="product">
      
      <nav class="breadcrumbs">
        <router-link to="/" class="crumb-link">STORE</router-link>
        <span class="separator"> / </span>
        
        <template v-if="product.category">
          <router-link :to="`/category/${product.category.slug}`" class="crumb-link">
            {{ product.category.name }}
          </router-link>
          <span class="separator"> / </span>
        </template>
        
        <span class="crumb-current">{{ product.name }}</span>
      </nav>

      <div class="product-content" style="display: flex;">
        <div class=""><img v-if="product.image" :src="product.image" alt="Фото товара" style="max-width: 617px;" /></div>
        <div class="content">
          <h1 style="font-size: 96px;">{{ product.name }}</h1>
          <p style="font-size: 36px; font-weight: bold;">{{ product.price }} ₽</p>
          <p style="color: #3A3935; font-size: 16px;">{{ product.description }}</p>
          <div style="display: flex; justify-content: space-between;">
            <p style="font-size: 12px; font-weight: bold;">SIZE</p>
            <p style="font-size: 12px; font-weight: 500;">Таблица размеров</p>
          </div>
          
        </div>
        
        
      </div>

    </template>
  </div>
</template>

<style scoped>
.product-page {
  margin-left: 20px;
}

.breadcrumbs {
  font-family: monospace;
  font-size: 12px;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  margin-bottom: 24px;
  color: #888;
}
.crumb-link {
  color: #000;
  text-decoration: none;
  font-weight: 500;
}
.crumb-link:hover {
  text-decoration: underline;
}
.crumb-current {
  color: #000;
  font-weight: bold;
}
.separator {
  margin: 0 6px;
  color: #ccc;
}
</style>
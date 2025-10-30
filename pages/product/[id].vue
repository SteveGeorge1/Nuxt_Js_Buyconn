<template>
    <div class="product-page">
        <!-- Header -->
        <header class="header">
            <div class="container header-inner">
                <div class="header-left">
                    <nav class="nav">
                        <NuxtLink to="/">
                            <img src="https://www.buyconn.com/_nuxt/buyconn.gQekWDci.png" style="height: 40px;"
                                alt="Buyconn Logo">
                        </NuxtLink>
                        <div class="nav-links">
                            <NuxtLink to="/">Stores</NuxtLink>
                            <NuxtLink to="/products">Products</NuxtLink>
                            <button class="offer-btn">Offer Zone</button>
                        </div>
                    </nav>
                </div>

                <div class="search-box">
                    <input v-model="searchQuery" type="text" placeholder="Search products..." />
                    <button class="search-btn">Search</button>
                </div>

                <div class="header-right">
                    <div class="cart"><span>Cart</span></div>
                    <div class="profile"><span>Profile</span></div>
                    <button class="seller-btn">Become A Seller</button>
                </div>
            </div>
        </header>
        <!-- Product -->
        <section v-if="product" class="product container">
            <div class="product-card">
                <img :src="getMedia(product)" :alt="product.productName" class="product-img" />
                <h2 class="product-name">{{ product.productName }}</h2>
                <p class="product-price">₹{{ getPrice(product) }}</p>
                <p class="product-views"> Views: {{ getViewCount(product.globalProductId)  }}</p>
            </div>
        </section>

        <!-- Loading / Error -->
        <div v-else class="loading">
            <p v-if="loading">Loading product...</p>
            <p v-else>Product not found.</p>
        </div>
       
    </div>
</template>

<script setup lang="ts">
import { useRoute } from 'vue-router'

interface Field { name: string; value: string }
interface Product { globalProductId: string; productName: string; fields: Field[] }


const route = useRoute()
const id = route.params.id as string

const product = ref<Product | null>(null)
const loading = ref(true)
const viewCount = ref(0)

const searchQuery = ref('')
const products = ref<Product[]>([])

// Fetch all and find one
onMounted(async () => {
    try {
        const res = await fetch(
            'https://api-shop.buyconn.com/api/v1/regions/00000000-0000-0000-0000-000000000001/products?regionId=00000000-0000-0000-0000-000000000001&limit=200&skip=0'
        )
        const data = await res.json()
        const allProducts: Product[] = data.result || []
        product.value = allProducts.find((p: Product) => p.globalProductId === id) || null
    } catch (error) {
        console.error('Failed to fetch product:', error)
    }

    // Load local view count
    const key = `viewCount_${id}`
    viewCount.value = parseInt(localStorage.getItem(key) || '0')
})


onMounted(async () => {
    try {
        const res = await fetch(
            'https://api-shop.buyconn.com/api/v1/regions/00000000-0000-0000-0000-000000000001/products?regionId=00000000-0000-0000-0000-000000000001&limit=16&skip=0'
        )
        const data = await res.json()
        products.value = data.result
    } catch (error) {
        console.error('Failed to fetch products:', error)
    }
})



const getViewCount = (id: string): number => {
    // return parseInt(localStorage.getItem(`viewCount_${id}`) || '0')
    const key = `viewCount_${id}`
    const data=localStorage.getItem(key)
    try{
        return JSON.parse(data).clickCount
    }
    catch{
        return parseInt(data) || 0
    }
}

const filteredProducts = computed(() => {
    console.log("below is products value");
    console.log(products.value);
    
    return products.value
   
})
console.log(filteredProducts);



// Fetch price
const getPrice = (p: Product): string => {
    const price = p.fields.find(f => f.name === 'Price')?.value ?? '0'
    return parseFloat(price).toLocaleString('en-IN')
}


const getMedia = (p: Product): string => {
    const mediaField = p.fields?.find(f => f.name === '__media__')
    if (!mediaField || !mediaField.value) return '/fallback-image.png'
    const urls = mediaField.value.split(' -+- ').filter(Boolean)
    const firstUrl = urls[0]
    const path = firstUrl?.replace('http://{host}', '')
    return `https://api-shop.buyconn.com/api/v1/data/files/get${path}`
}
</script>

<style scoped>
/* layout */
.page {
    background: #f9fafb;
    min-height: 100vh;
    font-family: 'Segoe UI', sans-serif;
    color: #333;
}

.container {
    max-width: 1900px;
    margin: 0 auto;
    padding: 0 1rem;
}


/* header */
.header {
    background: #2c5f7f;
    color: white;
    position: sticky;
    top: 0;
    z-index: 50;
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.header-inner {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 0.75rem 0;
    flex-wrap: wrap;
    gap: 1rem;
}

.header-left .nav {
    display: flex;
    align-items: center;
    gap: 1.5rem;
}

.nav-links {
    display: flex;
    align-items: center;
    gap: 1.5rem;
}

.nav a,
.offer-btn {
    color: white;
    text-decoration: none;
    font-weight: 500;
    transition: all 0.3s;
}

.nav a:hover {
    color: #facc15;
}

.offer-btn {
    background: #9333ea;
    border: none;
    padding: 0.5rem 1rem;
    border-radius: 6px;
    cursor: pointer;
    font-size: 0.9rem;
}

.offer-btn:hover {
    background: #7e22ce;
}

.search-box {
    display: flex;
    flex: 1;
    max-width: 500px;
    margin: 0 1rem;
}

.search-box input {
    flex: 1;
    padding: 0.6rem 1rem;
    border: none;
    border-radius: 8px 0 0 8px;
    outline: none;
    font-size: 1rem;
}

.search-btn {
    background: rgb(129, 105, 100);
    color: antiquewhite;
    border: none;
    padding: 0 1.2rem;
    border-radius: 0 8px 8px 0;
    cursor: pointer;
    font-weight: 500;
}

.search-btn:hover {
    background: rgb(110, 85, 80);
}

.header-right {
    display: flex;
    align-items: center;
    gap: 1rem;
}

.cart,
.profile {
    cursor: pointer;
    padding: 0.5rem;
    border-radius: 6px;
}

.cart:hover,
.profile:hover {
    background: rgba(255, 255, 255, 0.1);
}

.seller-btn {
    background: transparent;
    color: #facc15;
    border: 1px solid #facc15;
    padding: 0.5rem 1rem;
    border-radius: 6px;
    font-weight: 600;
    cursor: pointer;
}

.seller-btn:hover {
    background: #fff;
    color: #000;
}

.product-page {
    background: #f9fafb;
    min-height: 100vh;
    font-family: 'Segoe UI', sans-serif;
    color: #333;
}

.header {
    background: #2c5f7f;
    color: white;
    padding: 1rem 0;
}

.header-inner {
    display: flex;
    align-items: center;
    justify-content: space-between;
}

.back-btn {
    color: #facc15;
    text-decoration: none;
    font-weight: 600;
}

.back-btn:hover {
    text-decoration: underline;
}

.product {
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 3rem 0;
}

.product-card {
    background: white;
    border-radius: 12px;
    padding: 2rem;
    text-align: center;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
    max-width: 400px;
    width: 100%;
}

.product-img {
    width: 100%;
    height: auto;
    object-fit: contain;
    border-radius: 8px;
}

.product-name {
    font-size: 1.4rem;
    font-weight: 700;
    margin-top: 1rem;
}

.product-price {
    font-size: 1.3rem;
    font-weight: 600;
    color: #16a34a;
    margin-top: 0.5rem;
}

.product-views {
    margin-top: 1rem;
    color: #6b7280;
    font-size: 1rem;
}

.loading {
    text-align: center;
    padding: 4rem;
    color: #6b7280;
}

/* DashBoard */
.dashboard-section {
    width: 100%;
    display: flex;
    justify-content: center;
}

.dashboard {
    width: 80%;
    background-color: white;
    padding: 0 100px;
}

.dashboard-inside {
    display: flex;
    justify-content: space-between;
    align-items: center;
}

</style>

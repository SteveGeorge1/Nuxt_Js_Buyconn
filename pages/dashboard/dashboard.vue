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


        <!--DashBoard---->
        <h1 style="text-align: center;">DashBoard</h1>
        <section class="dashboard-section">
            <div class="dashboard">
                <div v-for="product in allProducts" class="dashboard-inside">
                  
                    <div >
                        {{ getName(product.globalProductId) }}
                    </div>
                   
                   
                    <h5 style="display: inline;">User View Count : {{ getViewCount(product.globalProductId) }} </h5>

                </div>

            </div>
        </section>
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
    const data = localStorage.getItem(key)
    try {
        
        return JSON.parse(data).clickCount
    }
    catch {
        return parseInt(data) 
    }
}
const allProducts = computed(() => {
  

    return products.value
})
console.log("below is allProducts");

console.log(allProducts);



const getName = (id: string) => {
    const key = `viewCount_${id}`
    const data = localStorage.getItem(key)
    // let data = { clickCount: 0, productName }
    try{
        return JSON.parse(data).productName
    }
    catch{
    }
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

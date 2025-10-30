


<template>
    <div class="page">
        <!-- Header -->
        <header class="header">
            <div class="container header-inner">
                <div class="header-left">
                    <nav class="nav">
                        <img src="https://www.buyconn.com/_nuxt/buyconn.gQekWDci.png" style="height: 40px;"
                            alt="Buyconn Logo">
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

        <!-- Hero -->
        <section class="hero">
            <div class="container">
                <div class="hero-content">
                    <h1><span class="hero-content-heading">PRODUCT PARADISE</span></h1>
                </div>
            </div>
        </section>

        <!-- Products -->
        <section class="products container">

            <div class="product-grid">
                <NuxtLink v-for="product in filteredProducts" :key="product.globalProductId"
                    :to="`/product/${product.globalProductId}`" class="product-card"
                    @click="incrementView(product.globalProductId, product.productName)">
                    <div class="product-img-container">
                        <img :src="getMedia(product)" :alt="product.productName" class="product-img" loading="lazy" />
                    </div>
                    <div class="product-info">
                        <h3>{{ product.productName }}</h3>
                        <div class="price-row">
                            <span class="price-label">Starting Price:</span>
                            <p class="price">₹{{ getPrice(product) }}</p>
                        </div>
                        <!--view count-->
                        <p class="view-count">views {{ getViewCount(product.globalProductId) }} </p>
                    </div>
                </NuxtLink>
            </div>

            <!-- No results -->
            <div v-if="filteredProducts.length === 0" class="no-results">
                <div class="data-not-found">
                    <img src="https://www.shutterstock.com/image-vector/out-stock-label-sign-no-260nw-1679053609.jpg"
                        alt="No Data">
                </div>
            </div>
        </section>



        <!-- Footer -->
        <footer class="footer">
            <div class="container footer-inner">
                <div class="footer-col">
                    <div class="logo">
                        <img src="https://www.buyconn.com/_nuxt/buyconn.gQekWDci.png" style="height: 40px;"
                            alt="Buyconn">
                        <span class="logo-text">BUYCONN</span>
                    </div>
                    <p>Discover premium tech gadgets and accessories at Buyconn.</p>
                </div>
                <div class="footer-col">
                    <h3>Quick Links</h3>
                    <ul>
                        <li>
                            <NuxtLink to="/">Buyconn</NuxtLink>
                        </li>
                        <li>
                            <NuxtLink to="/streetxp">StreetXP</NuxtLink>
                        </li>
                        <li>
                            <NuxtLink to="/homebox">HomeBox</NuxtLink>
                        </li>
                        <li>
                            <NuxtLink to="/xgames">XGames</NuxtLink>
                        </li>
                    </ul>
                </div>
                <div class="footer-col">
                    <h3>Customer Service</h3>
                    <ul>
                        <li>
                            <NuxtLink to="/contact">Contact Us</NuxtLink>
                        </li>
                        <li>
                            <NuxtLink to="/faq">FAQ</NuxtLink>
                        </li>
                        <li>
                            <NuxtLink to="/returns">Returns</NuxtLink>
                        </li>
                        <li>
                            <NuxtLink to="/privacy">Privacy Policy</NuxtLink>
                        </li>
                    </ul>
                </div>
                <div class="footer-col">
                    <h3>Contact Us</h3>
                    <p>KSUM G3B, Thejaswini Building<br>Technopark campus, Trivandrum<br>Kerala, 695581</p>
                </div>
            </div>
            <div class="footer-bottom">
                <p>© 2025 BUYCONN. All rights reserved.</p>
            </div>
        </footer>
    </div>
</template>

<script setup lang="ts">
interface Field {
    name: string;
    value: string
}
interface Product {
    globalProductId: string;
    productName: string;
    fields: Field[]
}
interface ApiResponse {
    result: Product[]
}

const searchQuery = ref('')
const products = ref<Product[]>([])

// Fetch products from site when the page reloads

onMounted(async () => {
    try {
        const res = await fetch(
            'https://api-shop.buyconn.com/api/v1/regions/00000000-0000-0000-0000-000000000001/products?regionId=00000000-0000-0000-0000-000000000001&limit=16&skip=0'
        )
        const data: ApiResponse = await res.json()
        products.value = data.result

        products.value.forEach(p => {
            setDefault(p.globalProductId, p.productName);
        });
    } catch (error) {
        console.error('Failed to fetch products:', error)
    }
})

// Search filter
const filteredProducts = computed(() => {
    if (!searchQuery.value.trim()) return products.value
    const q = searchQuery.value.toLowerCase()
    return products.value.filter(p => p.productName?.toLowerCase().includes(q))
})

// fetch price
const getPrice = (p: Product): string => {
    const price = p.fields.find(f => f.name === 'Price')?.value
    return parseFloat(price).toLocaleString('en-IN')
}

const getMedia = (p: Product): string => {
    const media = p.fields.find(f => f.name === '__media__')?.value
    if (!media) return '/fallback-image.png'
    const path = media.split(' -+- ')[0].replace('http://{host}', '')
    return `https://api-shop.buyconn.com/api/v1/data/files/get${path}`
}



const incrementView = (id: string, productName: string) => {
    const key = `viewCount_${id}`
    const existing = localStorage.getItem(key)
    let data
    if (existing) {
        try {
            data = JSON.parse(existing)
        }
        catch {

        }
    }
    data.clickCount++
    localStorage.setItem(key, JSON.stringify(data))
}


const setDefault = (id: string, productName: string) => {
    const key = `viewCount_${id}`;
    const existing = localStorage.getItem(key);

    if (!existing) {
        const data = { clickCount: 0, productName };
        localStorage.setItem(key, JSON.stringify(data));
    }
};


const getViewCount = (id: string): number => {
    const key = `viewCount_${id}`
    const data = localStorage.getItem(key)
    try {
        return JSON.parse(data).clickCount
    }
    catch {
        return parseInt(data) || 0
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

/* hero */
.hero {
    background: #dbeafe;
    padding: 2rem 0;
    margin-top: 1rem;
}

.hero-content {
    background: #fff;
    text-align: center;
    padding: 1.5rem;
    border-radius: 2px;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.05);
    max-width: 1100px;
    margin: 0 auto;
}

.hero h1 {
    color: #2c5f7f;
    font-size: 2.2rem;
    font-weight: 700;
    margin: 0;
}

.hero-content-heading {
    color: rgb(130, 130, 182);
    font-size: 1.8rem;
}

/* products */
.products {
    padding: 3rem 0;
}

.product-grid {
    display: grid;
    gap: 1.8rem;
    grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
}

.product-card {
    background: white;
    border-radius: 12px;
    overflow: hidden;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
    transition: all 0.3s ease;
    cursor: pointer;
    text-decoration: none;
    color: inherit;
}

.product-card:hover {
    transform: translateX(-6px);
    box-shadow: 0 8px 20px rgba(0, 0, 0, 0.12);
}

.product-img-container {
    height: 250px;
    background: #f3f4f6;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 1rem;
}

.product-img {
    max-height: 100%;
    max-width: 100%;
    object-fit: contain;
}

.product-info {
    padding: 1rem;
}

.product-info h3 {
    font-size: 1.05rem;
    margin: 0 0 0.75rem;
    color: #1f2937;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
}

.price-row {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    flex-wrap: wrap;
}

.price-label {
    font-size: 0.85rem;
    color: #6b7280;
}

.price {
    color: #16a34a;
    font-weight: 700;
    font-size: 1.25rem;
    margin: 0;
}

.no-results {
    grid-column: 1 / -1;
    text-align: center;
    padding: 3rem;
    color: #6b7280;
    font-size: 1.1rem;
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

/* Footer */
.footer {
    background: #0f1c2e;
    color: white;
    margin-top: 4rem;
    padding-top: 3rem;
}

.footer-inner {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 2rem;
}

.footer-col h3 {
    font-size: 1.15rem;
    margin-bottom: 1rem;
    color: #facc15;
}

.footer-col ul {
    list-style: none;
    padding: 0;
    margin: 0;
}

.footer-col ul li {
    margin: 0.6rem 0;
}

.footer-col ul li a {
    color: #9ca3af;
    text-decoration: none;
}

.footer-col ul li a:hover {
    color: #facc15;
}

.footer-col p {
    color: #9ca3af;
    line-height: 1.6;
    font-size: 0.95rem;
}

.logo {
    display: flex;
    align-items: center;
    gap: 0.75rem;
    margin-bottom: 1rem;
}

.logo-text {
    font-weight: 700;
    font-size: 1.3rem;
}

.footer-bottom {
    border-top: 1px solid #1f2937;
    margin-top: 2.5rem;
    padding: 1.2rem 0;
    text-align: center;
    color: #6b7280;
    font-size: 0.9rem;
}
</style>

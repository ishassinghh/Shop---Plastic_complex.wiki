Welcome to the Shop---Plastic_complex wiki!

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Shop Plastic Complex</title>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Poppins', sans-serif;
        }

        body {
            background-color: #f8f8f8;
            color: #333;
        }

        header {
            background-color: #0d6efd;
            color: white;
            padding: 20px 50px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        header h1 {
            font-size: 28px;
        }

        nav a {
            color: white;
            margin-left: 20px;
            text-decoration: none;
            font-weight: 600;
        }

        nav a:hover {
            text-decoration: underline;
        }

        .hero {
            background-image: url('https://images.unsplash.com/photo-1598550464515-0c31c99a1a16?auto=format&fit=crop&w=1470&q=80');
            background-size: cover;
            background-position: center;
            height: 400px;
            display: flex;
            justify-content: center;
            align-items: center;
            color: white;
            text-shadow: 2px 2px 8px #000;
        }

        .hero h2 {
            font-size: 48px;
        }

        .products {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
            padding: 50px;
        }

        .product-card {
            background-color: white;
            border-radius: 10px;
            box-shadow: 0 4px 8px rgba(0,0,0,0.1);
            padding: 20px;
            text-align: center;
            transition: transform 0.2s;
        }

        .product-card:hover {
            transform: scale(1.05);
        }

        .product-card img {
            width: 100%;
            height: 200px;
            object-fit: contain;
        }

        .product-card h3 {
            margin: 15px 0 10px;
        }

        .product-card p {
            color: #555;
        }

        footer {
            background-color: #0d6efd;
            color: white;
            text-align: center;
            padding: 20px;
        }

    </style>
</head>
<body>

    <header>
        <h1>Shop Plastic Complex</h1>
        <nav>
            <a href="#home">Home</a>
            <a href="#products">Products</a>
            <a href="#contact">Contact</a>
        </nav>
    </header>

    <section class="hero" id="home">
        <h2>Your One-Stop Plastic Store</h2>
    </section>

    <section class="products" id="products">
        <div class="product-card">
            <img src="https://images.unsplash.com/photo-1606813902533-18a8f929d6f3?auto=format&fit=crop&w=500&q=80" alt="Plastic Bottle">
            <h3>Plastic Bottles</h3>
            <p>Durable, reusable bottles for everyday use.</p>
        </div>

        <div class="product-card">
            <img src="https://images.unsplash.com/photo-1611588011997-4e1c39b7b0b0?auto=format&fit=crop&w=500&q=80" alt="Plastic Containers">
            <h3>Plastic Containers</h3>
            <p>Perfect for storing food, toys, and more.</p>
        </div>

        <div class="product-card">
            <img src="https://images.unsplash.com/photo-1611588011981-7ecb1c9a0a2b?auto=format&fit=crop&w=500&q=80" alt="Plastic Buckets">
            <h3>Plastic Buckets</h3>
            <p>Strong, lightweight buckets for daily needs.</p>
        </div>
    </section>

    <footer id="contact">
        <p>Contact Us: info@shopplasticcomplex.com | +91 98765 43210</p>
        <p>© 2025 Shop Plastic Complex</p>
    </footer>

</body>
</html>
const productsData = [
    { name: "Plastic Bottles", category: "bottles", description: "Durable, reusable bottles for everyday use.", img: "https://images.unsplash.com/photo-1606813902533-18a8f929d6f3?auto=format&fit=crop&w=500&q=80" },
    { name: "Sports Bottles", category: "bottles", description: "Perfect for gym and outdoor activities.", img: "https://images.unsplash.com/photo-1611588011990-b0a3f3c9f3a1?auto=format&fit=crop&w=500&q=80" },
    { name: "Plastic Containers", category: "containers", description: "Store food, toys, and household items.", img: "https://images.unsplash.com/photo-1611588011997-4e1c39b7b0b0?auto=format&fit=crop&w=500&q=80" },
    { name: "Snack Boxes", category: "containers", description: "Lightweight snack boxes for kids.", img: "https://images.unsplash.com/photo-1606112219348-204d7d8b94ee?auto=format&fit=crop&w=500&q=80" },
    { name: "Plastic Buckets", category: "buckets", description: "Strong, lightweight buckets for daily needs.", img: "https://images.unsplash.com/photo-1611588011981-7ecb1c9a0a2b?auto=format&fit=crop&w=500&q=80" },
    { name: "Cleaning Buckets", category: "buckets", description: "Durable buckets for cleaning and washing.", img: "https://images.unsplash.com/photo-1611588011970-7e1b2c5f5d2f?auto=format&fit=crop&w=500&q=80" },
    { name: "Storage Jars", category: "containers", description: "Airtight jars for kitchen storage.", img: "https://images.unsplash.com/photo-1580910051075-536f1d8e2144?auto=format&fit=crop&w=500&q=80" },
    { name: "Travel Bottles", category: "bottles", description: "Compact bottles for travel and daily use.", img: "https://images.unsplash.com/photo-1593032457863-1a9b4373c5b1?auto=format&fit=crop&w=500&q=80" },
    { name: "Laundry Buckets", category: "buckets", description: "Large buckets ideal for laundry and storage.", img: "https://images.unsplash.com/photo-1611588011960-5d0f1a2f7e28?auto=format&fit=crop&w=500&q=80" }
];

const productsContainer = document.getElementById('products');
const searchBar = document.getElementById('searchBar');

function displayProducts(products) {
    productsContainer.innerHTML = '';
    products.forEach(product => {
        const card = document.createElement('div');
        card.className = 'product-card';
        card.innerHTML = `
            <img src="${product.img}" alt="${product.name}" onclick="openLightbox('${product.img}')">
            <h3>${product.name}</h3>
            <p>${product.description}</p>
            <button onclick="addToCart('${product.name}')">Add to Cart</button>
        `;
        productsContainer.appendChild(card);
    });
}

function filterCategory(category) {
    if(category === 'all') {
        displayProducts(productsData);
    } else {
        const filtered = productsData.filter(p => p.category === category);
        displayProducts(filtered);
    }
}

searchBar.addEventListener('keyup', () => {
    const query = searchBar.value.toLowerCase();
    const filtered = productsData.filter(p => p.name.toLowerCase().includes(query));
    displayProducts(filtered);
});

function addToCart(productName) {
    alert(`${productName} added to cart!`);
}

// Lightbox functions
function openLightbox(imgSrc) {
    document.getElementById('lightbox-img').src = imgSrc;
    document.getElementById('lightbox').style.display = 'flex';
}

function closeLightbox() {
    document.getElementById('lightbox').style.display = 'none';
}

// Initial display
displayProducts(productsData);
.product-card button {
    margin-top: 10px;
    padding: 10px 15px;
    background-color: #28a745;
    border: none;
    color: white;
    border-radius: 5px;
    cursor: pointer;
    font-weight: 600;
    transition: background-color 0.2s;
}

.product-card button:hover {
    background-color: #218838;
}

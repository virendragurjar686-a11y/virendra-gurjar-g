
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<meta name="description" content="Virendra Gurjar – Discover premium fashion for men and women in India. Explore the collection and enquire on WhatsApp.">

<title>VIRENDRA GURJAR | Premium Fashion India</title>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html { scroll-behavior: smooth; }

body {
  font-family: Arial, sans-serif;
  background: #f8f6f1;
  color: #171714;
}

a { text-decoration: none; color: inherit; }

.announcement {
  background: #171714;
  color: #fff;
  text-align: center;
  padding: 11px;
  font-size: 10px;
  letter-spacing: 2px;
}

header {
  background: #f8f6f1;
  padding: 19px 7%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 15px;
  position: sticky;
  top: 0;
  z-index: 10;
  border-bottom: 1px solid #e4dfd4;
}

.logo {
  font-family: Georgia, serif;
  font-size: 23px;
  font-weight: bold;
  letter-spacing: 2px;
}

nav {
  display: flex;
  gap: 22px;
  align-items: center;
}

nav a {
  font-size: 11px;
  letter-spacing: 1px;
  text-transform: uppercase;
}

nav a:hover { color: #a17b51; }

.nav-btn {
  border: 1px solid #171714;
  padding: 10px 14px;
}

.hero {
  min-height: 580px;
  display: flex;
  align-items: center;
  padding: 70px 8%;
  color: white;
  background:
    linear-gradient(90deg,rgba(0,0,0,.72),rgba(0,0,0,.12)),
    url("https://images.unsplash.com/photo-1483985988355-763728e1935b?auto=format&fit=crop&w=1800&q=85")
    center/cover;
}

.hero-content { max-width: 570px; }

.eyebrow {
  letter-spacing: 4px;
  font-size: 11px;
  margin-bottom: 22px;
}

.hero h1 {
  font-family: Georgia, serif;
  font-size: clamp(43px,7vw,76px);
  font-weight: normal;
  line-height: 1.08;
  margin-bottom: 20px;
}

.hero p {
  color: #eee;
  line-height: 1.8;
  margin-bottom: 30px;
  max-width: 440px;
}

.btn {
  display: inline-block;
  background: #eee4d4;
  color: #171714;
  padding: 15px 23px;
  font-size: 11px;
  letter-spacing: 1.5px;
  text-transform: uppercase;
}

.section { padding: 80px 7%; }

.heading {
  text-align: center;
  margin-bottom: 35px;
}

.heading span {
  color: #9a7650;
  font-size: 11px;
  letter-spacing: 3px;
}

.heading h2 {
  font-family: Georgia, serif;
  font-weight: normal;
  font-size: clamp(30px,5vw,43px);
  margin-top: 12px;
}

.heading p {
  color: #777;
  font-size: 14px;
  margin-top: 10px;
}

.filters {
  display: flex;
  justify-content: center;
  gap: 10px;
  flex-wrap: wrap;
  margin-bottom: 35px;
}

.filter-btn {
  background: transparent;
  border: 1px solid #cfc8ba;
  padding: 10px 17px;
  cursor: pointer;
  font-size: 10px;
  letter-spacing: 1px;
}

.filter-btn.active {
  background: #171714;
  color: white;
  border-color: #171714;
}

.products {
  display: grid;
  grid-template-columns: repeat(4,minmax(0,1fr));
  gap: 22px;
}

.product { min-width: 0; }

.product-image {
  position: relative;
  aspect-ratio: 3/4;
  overflow: hidden;
  background: #e9e4da;
}

.product-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: .4s;
}

.product:hover img { transform: scale(1.05); }

.tag {
  position: absolute;
  top: 12px;
  left: 12px;
  padding: 7px 10px;
  background: #f8f6f1;
  font-size: 9px;
  letter-spacing: 1px;
}

.product-info { padding: 14px 2px; }

.product-info h3 {
  font-size: 13px;
  font-weight: 500;
  margin-bottom: 7px;
}

.price {
  color: #98734d;
  font-size: 14px;
  margin-bottom: 13px;
}

.order-btn {
  width: 100%;
  padding: 11px 5px;
  border: 1px solid #171714;
  background: transparent;
  font-size: 10px;
  letter-spacing: .7px;
  cursor: pointer;
}

.order-btn:hover {
  background: #171714;
  color: white;
}

.story {
  background: #eae5da;
  display: grid;
  grid-template-columns: 1fr 1fr;
  align-items: center;
  gap: 50px;
}

.story img {
  width: 100%;
  max-height: 530px;
  object-fit: cover;
}

.story-text span {
  color: #9a7650;
  font-size: 11px;
  letter-spacing: 3px;
}

.story-text h2 {
  font-family: Georgia, serif;
  font-size: clamp(32px,5vw,48px);
  font-weight: normal;
  line-height: 1.2;
  margin: 18px 0;
}

.story-text p {
  color: #5d5b55;
  font-size: 14px;
  line-height: 1.9;
  margin-bottom: 24px;
}

.dark-btn {
  background: #171714;
  color: white;
}

.contact {
  text-align: center;
}

.contact p {
  color: #666;
  font-size: 14px;
  line-height: 1.8;
  max-width: 500px;
  margin: 12px auto 25px;
}

.whatsapp-btn {
  display: inline-block;
  background: #247b4b;
  color: white;
  padding: 16px 24px;
  font-size: 12px;
  letter-spacing: 1px;
}

.whatsapp-btn:hover { background: #195e38; }

footer {
  background: #171714;
  color: white;
  text-align: center;
  padding: 35px 7%;
}

footer .logo {
  color: #eee4d4;
  margin-bottom: 12px;
}

footer p {
  color: #aaa;
  font-size: 12px;
  margin: 10px;
}

.footer-links {
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  gap: 20px;
  margin: 20px 0;
  font-size: 11px;
}

@media(max-width:850px) {
  .products {
    grid-template-columns: repeat(2,minmax(0,1fr));
    gap: 17px;
  }
}

@media(max-width:600px) {
  header {
    flex-direction: column;
    padding: 16px 4%;
  }

  .logo { font-size: 21px; }

  nav {
    gap: 14px;
    flex-wrap: wrap;
    justify-content: center;
  }

  nav a { font-size: 9px; }

  .hero {
    min-height: 490px;
    padding: 55px 7%;
    background-position: 58% center;
  }

  .section { padding: 60px 5%; }

  .products { gap: 12px; }

  .product-info h3 { font-size: 12px; }

  .story {
    grid-template-columns: 1fr;
    gap: 25px;
  }

  .story img { max-height: 380px; }
}
</style>
</head>

<body>

<div class="announcement">
  VIRENDRA GURJAR · PREMIUM FASHION · INDIA
</div>

<header>
  <a href="#home" class="logo">VIRENDRA GURJAR.</a>

  <nav>
    <a href="#home">Home</a>
    <a href="#collection">Men & Women</a>
    <a href="#about">Our Story</a>
    <a href="#contact" class="nav-btn">Contact</a>
  </nav>
</header>

<main>

<section class="hero" id="home">
  <div class="hero-content">
    <div class="eyebrow">ELEGANCE · CONFIDENCE · STYLE</div>

    <h1>Define Your<br>Own Style.</h1>

    <p>
      Discover fashion that represents you.
      Explore our curated collection of modern
      clothing for men and women.
    </p>

    <a href="#collection" class="btn">Explore Collection</a>
  </div>
</section>

<section class="section" id="collection">

  <div class="heading">
    <span>THE LATEST COLLECTION</span>
    <h2>Find Your Style</h2>
    <p>Fashion for every personality and every occasion.</p>
  </div>

  <div class="filters">
    <button class="filter-btn active" data-filter="all">All</button>
    <button class="filter-btn" data-filter="men">Men</button>
    <button class="filter-btn" data-filter="women">Women</button>
  </div>

  <div class="products">

    <article class="product" data-category="men">
      <div class="product-image">
        <span class="tag">FEATURED</span>
        <img src="https://images.unsplash.com/photo-1618354691373-d851c5c3a990?auto=format&fit=crop&w=700&q=80" alt="Men's shirt">
      </div>
      <div class="product-info">
        <h3>Classic Men's Shirt</h3>
        <div class="price">₹999</div>
        <button class="order-btn" data-product="Classic Men's Shirt">Enquire on WhatsApp</button>
      </div>
    </article>

    <article class="product" data-category="women">
      <div class="product-image">
        <span class="tag">NEW</span>
        <img src="https://images.unsplash.com/photo-1539109136881-3be0616acf4b?auto=format&fit=crop&w=700&q=80" alt="Women's outfit">
      </div>
      <div class="product-info">
        <h3>Elegant Women's Wear</h3>
        <div class="price">₹1,499</div>
        <button class="order-btn" data-product="Elegant Women's Wear">Enquire on WhatsApp</button>
      </div>
    </article>

    <article class="product" data-category="men">
      <div class="product-image">
        <img src="https://images.unsplash.com/photo-1516257984-b1b4d707412e?auto=format&fit=crop&w=700&q=80" alt="Men's casual wear">
      </div>
      <div class="product-info">
        <h3>Modern Casual Outfit</h3>
        <div class="price">₹1,199</div>
        <button class="order-btn" data-product="Modern Casual Outfit">Enquire on WhatsApp</button>
      </div>
    </article>

    <article class="product" data-category="women">
      <div class="product-image">
        <img src="https://images.unsplash.com/photo-1490481651871-ab68de25d43d?auto=format&fit=crop&w=700&q=80" alt="Women's fashion collection">
      </div>
      <div class="product-info">
        <h3>Signature Fashion Wear</h3>
        <div class="price">₹1,399</div>
        <button class="order-btn" data-product="Signature Fashion Wear">Enquire on WhatsApp</button>
      </div>
    </article>

    <article class="product" data-category="men">
      <div class="product-image">
        <img src="https://images.unsplash.com/photo-1529139574466-a303027c1d8b?auto=format&fit=crop&w=700&q=80" alt="Men's premium clothing">
      </div>
      <div class="product-info">
        <h3>Premium Men's Collection</h3>
        <div class="price">₹1,599</div>
        <button class="order-btn" data-product="Premium Men's Collection">Enquire on WhatsApp</button>
      </div>
    </article>

    <article class="product" data-category="women">
      <div class="product-image">
        <img src="https://images.unsplash.com/photo-1483985988355-763728e1935b?auto=format&fit=crop&w=700&q=80" alt="Women's urban fashion">
      </div>
      <div class="product-info">
        <h3>Urban Women's Fashion</h3>
        <div class="price">₹1,299</div>
        <button class="order-btn" data-product="Urban Women's Fashion">Enquire on WhatsApp</button>
      </div>
    </article>

  </div>
</section>

<section class="section story" id="about">

  <img src="https://images.unsplash.com/photo-1441986300917-64674bd600d8?auto=format&fit=crop&w=1000&q=85" alt="Fashion store">

  <div class="story-text">
    <span>ABOUT OUR BRAND</span>

    <h2>Style Is Your Identity.</h2>

    <p>
      Welcome to Virendra Gurjar, a fashion destination
      for men and women in India.

      We believe clothing is more than just fashion.
      It is confidence, individuality and self-expression.

      Explore modern looks and discover a style
      that feels like you.
    </p>

    <a href="#collection" class="btn dark-btn">Discover More</a>
  </div>

</section>

<section class="section contact" id="contact">

  <div class="heading">
    <span>GET IN TOUCH</span>
    <h2>Let's Talk Fashion.</h2>
  </div>

  <p>
    Want to know more about a product?
    Contact Virendra Gurjar on WhatsApp for
    product details, availability and enquiries.
  </p>

  <a
    class="whatsapp-btn"
    href="https://wa.me/917878667292?text=Hello%20Virendra%20Gurjar%2C%20I%20would%20like%20to%20know%20about%20your%20fashion%20collection."
    target="_blank"
    rel="noopener">
    Chat on WhatsApp
  </a>

  <p>India · Online Customer Enquiries</p>

</section>

</main>

<footer>

  <div class="logo">VIRENDRA GURJAR.</div>

  <p>Premium Fashion for Men & Women</p>

  <div class="footer-links">
    <a href="#home">Home</a>
    <a href="#collection">Collection</a>
    <a href="#about">About</a>
    <a href="#contact">Contact</a>
  </div>

  <p>© 2026 Virendra Gurjar. All rights reserved.</p>

</footer>

<script>

// CATEGORY FILTER

const filterButtons =
  document.querySelectorAll(".filter-btn");

const products =
  document.querySelectorAll(".product");

filterButtons.forEach(button => {

  button.addEventListener("click", () => {

    const category = button.dataset.filter;

    filterButtons.forEach(btn =>
      btn.classList.remove("active")
    );

    button.classList.add("active");

    products.forEach(product => {

      const show =
        category === "all" ||
        product.dataset.category === category;

      product.style.display = show ? "" : "none";

    });

  });

});

// WHATSAPP PRODUCT ENQUIRIES

const whatsappNumber = "917878667292";

document.querySelectorAll(".order-btn").forEach(button => {

  button.addEventListener("click", () => {

    const product = button.dataset.product;

    const message =
      "Hello Virendra Gurjar! I am interested in " +
      product +
      ". Please share the details, sizes and availability.";

    const url =
      "https://wa.me/" +
      whatsappNumber +
      "?text=" +
      encodeURIComponent(message);

    window.open(url, "_blank");

  });

});

</script>

</body>
</html>

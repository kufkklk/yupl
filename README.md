<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>سوق بيبرس - السوق الوهمي</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Cairo:wght@400;700&display=swap');

  body {
    margin: 0;
    font-family: 'Cairo', sans-serif;
    background: #f5f5f7;
    color: #222;
  }

  header {
    background: linear-gradient(90deg, #4e54c8, #8f94fb);
    padding: 25px 30px;
    color: #fff;
    text-align: center;
    font-size: 2.8rem;
    font-weight: 700;
    box-shadow: 0 5px 15px rgba(78,84,200,0.5);
  }

  nav {
    background: #fff;
    display: flex;
    justify-content: center;
    gap: 30px;
    padding: 15px 0;
    box-shadow: 0 3px 8px rgba(0,0,0,0.1);
  }

  nav a {
    color: #4e54c8;
    text-decoration: none;
    font-weight: 600;
    font-size: 1.4rem;
    padding: 8px 15px;
    border-radius: 12px;
    transition: background 0.3s, color 0.3s;
  }

  nav a:hover {
    background: #4e54c8;
    color: #fff;
  }

  main {
    max-width: 1300px;
    margin: 30px auto;
    padding: 0 20px;
  }

  section {
    margin-bottom: 50px;
  }

  section h2 {
    font-size: 2.6rem;
    margin-bottom: 20px;
    color: #4e54c8;
  }

  .products-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit,minmax(280px,1fr));
    gap: 25px;
  }

  .product-card {
    background: #fff;
    border-radius: 18px;
    box-shadow: 0 8px 20px rgba(0,0,0,0.1);
    overflow: hidden;
    transition: transform 0.3s ease, box-shadow 0.3s ease;
  }

  .product-card:hover {
    transform: translateY(-8px);
    box-shadow: 0 15px 30px rgba(78,84,200,0.3);
  }

  .product-img {
    width: 100%;
    height: 200px;
    object-fit: cover;
    border-bottom: 3px solid #4e54c8;
  }

  .product-info {
    padding: 20px;
  }

  .product-name {
    font-size: 1.6rem;
    font-weight: 700;
    margin-bottom: 12px;
    color: #333;
  }

  .product-desc {
    font-size: 1.2rem;
    color: #666;
    margin-bottom: 15px;
    height: 50px;
    overflow: hidden;
  }

  .product-price {
    font-size: 1.7rem;
    font-weight: 700;
    color: #4e54c8;
  }

  footer {
    text-align: center;
    padding: 25px 15px;
    background: #222;
    color: #aaa;
    font-size: 1.2rem;
  }

</style>
</head>
<body>

<header>سوق بيبرس الإلكتروني - كلشي وهمي وراقي</header>

<nav>
  <a href="#electronics">إلكترونيات</a>
  <a href="#clothes">ملابس</a>
  <a href="#tools">أدوات</a>
</nav>

<main>

  <section id="electronics">
    <h2>إلكترونيات</h2>
    <div class="products-grid">
      <div class="product-card">
        <img class="product-img" src="https://images.unsplash.com/photo-1510557880182-3a935b0f0eaf?auto=format&fit=crop&w=600&q=80" alt="هاتف ذكي" />
        <div class="product-info">
          <div class="product-name">هاتف ذكي خيالي</div>
          <div class="product-desc">أفضل هاتف ذكي بشاشة 6.7 إنش وكاميرا 108 ميجا بيكسل.</div>
          <div class="product-price">1200 $</div>
        </div>
      </div>
      <div class="product-card">
        <img class="product-img" src="https://images.unsplash.com/photo-1517336714731-489689fd1ca8?auto=format&fit=crop&w=600&q=80" alt="سماعات رأس" />
        <div class="product-info">
          <div class="product-name">سماعات رأس لاسلكية</div>
          <div class="product-desc">سماعات بجودة عالية وعزل ممتاز للضوضاء.</div>
          <div class="product-price">250 $</div>
        </div>
      </div>
      <div class="product-card">
        <img class="product-img" src="https://images.unsplash.com/photo-1498050108023-c5249f4df085?auto=format&fit=crop&w=600&q=80" alt="لابتوب" />
        <div class="product-info">
          <div class="product-name">لابتوب ألعاب قوي</div>
          <div class="product-desc">معالج i9 و16 جيجا رام، بطاقة رسوميات RTX 3080.</div>
          <div class="product-price">2200 $</div>
        </div>
      </div>
    </div>
  </section>

  <section id="clothes">
    <h2>ملابس</h2>
    <div class="products-grid">
      <div class="product-card">
        <img class="product-img" src="https://images.unsplash.com/photo-1521334884684-d80222895322?auto=format&fit=crop&w=600&q=80" alt="جاكيت رجالي" />
        <div class="product-info">
          <div class="product-name">جاكيت رجالي فاخر</div>
          <div class="product-desc">جاكيت مصنوع من الجلد الطبيعي ومريح للبرد.</div>
          <div class="product-price">180 $</div>
        </div>
      </div>
      <div class="product-card">
        <img class="product-img" src="https://images.unsplash.com/photo-1520975695376-f5aa6888c8b4?auto=format&fit=crop&w=600&q=80" alt="فستان نسائي" />
        <div class="product-info">
          <div class="product-name">فستان سهرة نسائي</div>
          <div class="product-desc">فستان أنيق للأمسيات الخاصة بألوان جذابة.</div>
          <div class="product-price">150 $</div>
        </div>
      </div>
      <div class="product-card">
        <img class="product-img" src="https://images.unsplash.com/photo-1503342217505-b0a15ec3261c?auto=format&fit=crop&w=600&q=80" alt="حذاء رياضي" />
        <div class="product-info">
          <div class="product-name">حذاء رياضي مريح</div>
          <div class="product-desc">تصميم مريح وخفيف مثالي للتمرينات اليومية.</div>
          <div class="product-price">90 $</div>
        </div>
      </div>
    </div>
  </section>

  <section id="tools">
    <h2>أدوات</h2>
    <div class="products-grid">
      <div class="product-card">
        <img class="product-img" src="https://images.unsplash.com/photo-1581090700227-57e4b49d30d2?auto=format&fit=crop&w=600&q=80" alt="عدة أدوات" />
        <div class="product-info">
          <div class="product-name">عدة أدوات متكاملة</div>
          <div class="product-desc">عدة تحتوي على كل ما تحتاجه لإصلاحات المنزل.</div>
          <div class="product-price">75 $</div>
        </div>
      </div>
      <div class="product-card">
        <img class="product-img" src="https://images.unsplash.com/photo-1558981403-c0312cfb919c?auto=format&fit=crop&w=600&q=80" alt="مطرقة" />
        <div class="product-info">
          <div class="product-name">مطرقة فولاذية</div>
          <div class="product-desc">مطرقة قوية مع قبضة مريحة للتحكم الكامل.</div>
          <div class="product-price">20 $</div>
        </div>
      </div>
      <div class="product-card">
        <img class="product-img" src="https://images.unsplash.com/photo-1584714262798-0d07f5fcedbc?auto=format&fit=crop&w=600&q=80" alt="مفك براغي" />
        <div class="product-info">
          <div class="product-name">مفك براغي متعدد الرؤوس</div>
          <div class="product-desc">مفك براغي مع رؤوس قابلة للتبديل للعديد من الاستخدامات.</div>
          <div class="product-price">35 $</div>
        </div>
      </div>
    </div>
  </section>

</main>

<footer>
  &copy; 2025 سوق بيبرس الوهمي | كل الحقوق محفوظة
</footer>

</body>
</html>

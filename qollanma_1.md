# 🚀 Django REST Framework — Loyiha Asosida To'liq Qo'llanma

> Biz birga **"Online Do'kon API"** loyihasini noldan quramiz. Har bir yangi tushunchani kerak bo'lgan joyda o'rganamiz.

---

## 📑 Mundarija

| # | Mavzu | Nima o'rganamiz |
|---|-------|-----------------|
| 1 | [API va REST tushunchasi](#1-api-va-rest-tushunchasi) | API, REST, HTTP, JSON nima? |
| 2 | [Loyihani tayyorlash](#2-loyihani-tayyorlash) | Django + DRF o'rnatish, sozlash |
| 3 | [Model — database strukturasi](#3-model--database-strukturasi) | Model, Field'lar, ForeignKey |
| 4 | [Serializer — tarjimon](#4-serializer--tarjimon) | ModelSerializer, validatsiya |
| 5 | [View — so'rovni qayta ishlash](#5-view--sorovni-qayta-ishlash) | APIView → GenericView → ViewSet |
| 6 | [URL va Router](#6-url-va-router) | URL sozlash, Router |
| 7 | [Authentication — foydalanuvchini aniqlash](#7-authentication) | JWT, Registration, Login |
| 8 | [Permission — ruxsat boshqaruvi](#8-permission--ruxsat-boshqaruvi) | Tayyor va Custom ruxsatlar |
| 9 | [Filtering, Search, Ordering](#9-filtering-search-ordering) | Qidirish, filtrlash, tartiblash |
| 10 | [Pagination — sahifalash](#10-pagination--sahifalash) | Katta ma'lumotlarni bo'lish |
| 11 | [Nested Serializer](#11-nested-serializer) | Bog'langan ma'lumotlar |
| 12 | [File Upload](#12-file-upload--fayl-yuklash) | Rasm/fayl yuklash |
| 13 | [Custom Action](#13-custom-action) | Maxsus endpoint'lar |
| 14 | [Testing](#14-testing--testlash) | API testlari |
| 15 | [Swagger](#15-swagger--api-hujjati) | Interaktiv hujjat |
| 16 | [Best Practices](#16-best-practices) | Professionallik sirlari |

> 💡 **Cheatsheet** alohida faylda: [drf_cheatsheet.md](./drf_cheatsheet.md)

---

## 1. API va REST tushunchasi

### API nima? — Hayotiy misol

```
🏪 RESTORAN ANALOGI:

Siz (Mijoz)  →  Ofitsiant (API)  →  Oshxona (Server + Database)

1. Siz ofitsiantga buyurtma BERASIZ        → HTTP So'rov (Request)
2. Oshxona ovqatni TAYYORLAYDI              → Server ma'lumotni qayta ishlaydi
3. Ofitsiant sizga ovqatni OLIB KELADI      → HTTP Javob (Response)

Ofitsiant — bu API. U sizning tilingizni oshxona tiliga tarjima qiladi.
```

**Texnik tilda:**

```mermaid
sequenceDiagram
    participant F as 📱 Frontend
    participant A as 🔌 API (DRF)
    participant D as 🗄️ Database

    F->>A: GET /products/ (mahsulotlar ber)
    A->>D: SELECT * FROM products
    D-->>A: Ma'lumotlar
    A-->>F: JSON javob
```

### HTTP Metodlar — CRUD amallar

```
📝 CRUD — Create, Read, Update, Delete

┌──────────┬──────────────────┬───────────────────────────────────┐
│  Metod   │    Vazifasi      │          Misol                    │
├──────────┼──────────────────┼───────────────────────────────────┤
│  GET     │  O'qish (Read)   │  Mahsulotlar ro'yxatini olish     │
│  POST    │  Yaratish(Create)│  Yangi mahsulot qo'shish          │
│  PUT     │  To'liq yangilash│  Barcha ma'lumotni o'zgartirish    │
│  PATCH   │  Qisman yangilash│  Faqat narxni o'zgartirish        │
│  DELETE  │  O'chirish       │  Mahsulotni o'chirish             │
└──────────┴──────────────────┴───────────────────────────────────┘
```

### JSON — ma'lumot formati

API ma'lumotlarni **JSON** formatida yuboradi. Python dictionary'ga juda o'xshaydi:

```json
{
    "id": 1,
    "name": "iPhone 15",
    "price": 12000000,
    "is_active": true,
    "category": {
        "id": 3,
        "name": "Telefonlar"
    }
}
```

### Status kodlar — javob holati

```
✅ 200 OK           — Muvaffaqiyatli
✅ 201 Created       — Yangi ob'ekt yaratildi
✅ 204 No Content    — O'chirildi (javob tanasi yo'q)
⚠️ 400 Bad Request   — Noto'g'ri ma'lumot yubordingiz
🔒 401 Unauthorized  — Tizimga kirmadingiz
🚫 403 Forbidden     — Ruxsat yo'q
❌ 404 Not Found     — Topilmadi
💥 500 Server Error  — Serverda xatolik
```

---

## 2. Loyihani tayyorlash

### 2.1 O'rnatish

```bash
# 1. Papka yarating
mkdir online_shop
cd online_shop

# 2. Virtual muhit (har bir loyiha uchun alohida paketlar)
python -m venv venv
venv\Scripts\activate          # Windows
# source venv/bin/activate     # Mac/Linux

# 3. Paketlar o'rnatish
pip install django djangorestframework
pip install djangorestframework-simplejwt   # JWT auth
pip install django-filter                    # Filtrlash
pip install django-cors-headers              # Frontend bilan aloqa
pip install drf-yasg                         # Swagger hujjat
pip install Pillow                           # Rasmlar bilan ishlash
pip install python-decouple                  # .env fayldan sozlamalar
```

### 2.2 Loyiha yaratish

```bash
django-admin startproject config .    # config — sozlamalar papkasi
python manage.py startapp accounts    # foydalanuvchilar
python manage.py startapp products    # mahsulotlar
```

> 💡 `startproject config .` — nuqta (`.`) hozirgi papkada yaratadi. Qo'ymasangiz qo'shimcha papka paydo bo'ladi.

### 2.3 settings.py sozlash

```python
# config/settings.py

INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',

    # ── 3rd party ──
    'rest_framework',        # DRF
    'django_filters',        # Filtrlash
    'corsheaders',           # CORS
    'drf_yasg',              # Swagger

    # ── Bizning applar ──
    'accounts',
    'products',
]

# ❗ Custom User model — LOYIHANING ENG BOSHIDA belgilang!
AUTH_USER_MODEL = 'accounts.User'

# ── CORS (Frontend bilan ishlash uchun) ──
MIDDLEWARE = [
    'corsheaders.middleware.CorsMiddleware',  # ⬅ ENG TEPAGA!
    'django.middleware.security.SecurityMiddleware',
    # ... qolgan middleware'lar
]
CORS_ALLOW_ALL_ORIGINS = True  # Development uchun. Production'da o'zgartiring!

# ── Media fayllar (rasmlar) ──
MEDIA_URL = '/media/'
MEDIA_ROOT = BASE_DIR / 'media'

# ── DRF sozlamalari ──
REST_FRAMEWORK = {
    'DEFAULT_AUTHENTICATION_CLASSES': [
        'rest_framework_simplejwt.authentication.JWTAuthentication',
    ],
    'DEFAULT_PERMISSION_CLASSES': [
        'rest_framework.permissions.IsAuthenticated',
    ],
    'DEFAULT_PAGINATION_CLASS': 'rest_framework.pagination.PageNumberPagination',
    'PAGE_SIZE': 20,
    'DEFAULT_FILTER_BACKENDS': [
        'django_filters.rest_framework.DjangoFilterBackend',
        'rest_framework.filters.SearchFilter',
        'rest_framework.filters.OrderingFilter',
    ],
    'DATETIME_FORMAT': '%Y-%m-%d %H:%M:%S',
}

# ── JWT sozlamalari ──
from datetime import timedelta
SIMPLE_JWT = {
    'ACCESS_TOKEN_LIFETIME': timedelta(minutes=30),
    'REFRESH_TOKEN_LIFETIME': timedelta(days=7),
    'ROTATE_REFRESH_TOKENS': True,
    'AUTH_HEADER_TYPES': ('Bearer',),
}
```

---

## 3. Model — database strukturasi

### Model nima?

**Model** = database'dagi jadval. Har bir maydon = jadvalning ustuni.

```mermaid
erDiagram
    Category ||--o{ Product : "1 kategoriya = ko'p mahsulot"
    User ||--o{ Product : "1 foydalanuvchi = ko'p mahsulot"
    User ||--o{ Review : "1 foydalanuvchi = ko'p sharh"
    Product ||--o{ Review : "1 mahsulot = ko'p sharh"

    Category {
        int id PK
        string name
        string slug
    }
    Product {
        int id PK
        string name
        decimal price
        text description
        int category_id FK
        int owner_id FK
        boolean is_active
    }
    Review {
        int id PK
        int product_id FK
        int user_id FK
        int rating
        text comment
    }
```

### 3.1 Custom User Model

> ⚠️ **QOIDA**: Har bir loyihada Custom User model yarating. Keyinchalik o'zgartirish **juda qiyin**!

```python
# accounts/models.py
from django.contrib.auth.models import AbstractUser
from django.db import models

class User(AbstractUser):
    """Django'ning User modeliga qo'shimcha maydonlar qo'shish"""
    phone = models.CharField(max_length=15, blank=True, null=True, unique=True)
    avatar = models.ImageField(upload_to='avatars/', blank=True, null=True)
    bio = models.TextField(blank=True)

    def __str__(self):
        return self.username
```

### 3.2 Asosiy modellar

```python
# products/models.py
from django.db import models
from django.conf import settings

class Category(models.Model):
    name = models.CharField(max_length=100, verbose_name="Nomi")
    slug = models.SlugField(unique=True)
    # slug — URL uchun mos nom: "elektronika", "kiyim-kechak"

    class Meta:
        verbose_name = "Kategoriya"
        verbose_name_plural = "Kategoriyalar"

    def __str__(self):
        return self.name


class Product(models.Model):
    name = models.CharField(max_length=200)
    description = models.TextField(blank=True)    # blank=True → bo'sh bo'lishi mumkin
    price = models.DecimalField(max_digits=12, decimal_places=2)

    category = models.ForeignKey(                 # "Bu mahsulot qaysi kategoriyaga tegishli?"
        Category,
        on_delete=models.CASCADE,                 # Kategoriya o'chsa → mahsulotlar ham o'chadi
        related_name='products'                   # category.products.all() — teskari bog'lanish
    )
    owner = models.ForeignKey(
        settings.AUTH_USER_MODEL,                 # Custom User modelga bog'lash
        on_delete=models.CASCADE,
        related_name='products'
    )

    image = models.ImageField(upload_to='products/', blank=True, null=True)
    is_active = models.BooleanField(default=True)
    created_at = models.DateTimeField(auto_now_add=True)  # Faqat yaratilganda
    updated_at = models.DateTimeField(auto_now=True)      # Har saqlanganda

    class Meta:
        ordering = ['-created_at']  # Eng yangi birinchi

    def __str__(self):
        return self.name


class Review(models.Model):
    product = models.ForeignKey(Product, on_delete=models.CASCADE, related_name='reviews')
    user = models.ForeignKey(settings.AUTH_USER_MODEL, on_delete=models.CASCADE)
    rating = models.IntegerField(choices=[(i, f"{i} ⭐") for i in range(1, 6)])
    comment = models.TextField()
    created_at = models.DateTimeField(auto_now_add=True)

    class Meta:
        unique_together = ['product', 'user']  # 1 foydalanuvchi = 1 sharh

    def __str__(self):
        return f"{self.user} → {self.product} ({self.rating}⭐)"
```

### `related_name` nima yeydi? 🤔

```python
# related_name='products' deb yozdik. Bu TESKARI yo'nalishda ishlaydi:

# ✅ Kategoriyaga tegishli barcha mahsulotlar:
category = Category.objects.get(id=1)
category.products.all()        # ← related_name shu yerda ishlaydi

# ❌ Agar related_name bermasangiz:
category.product_set.all()     # Django avtomatik qo'yadi, lekin xunuk
```

### Migratsiya

```bash
python manage.py makemigrations    # Model o'zgarishlarini aniqlash
python manage.py migrate           # Database'ga qo'llash
python manage.py createsuperuser   # Admin yaratish
```

---

## 4. Serializer — tarjimon

### Serializer nima?

```mermaid
flowchart LR
    A["🗄️ Database\n(Python ob'ekt)"] -->|Serialization| B["📄 JSON\n(Frontend uchun)"]
    B -->|Deserialization| A
    style A fill:#4CAF50,color:white
    style B fill:#2196F3,color:white
```

```
Serializer = TARJIMON

Database tili:  Product(id=1, name="iPhone", price=12000000)
Frontend tili:  {"id": 1, "name": "iPhone", "price": "12000000.00"}

Serializer bu ikkisini bir-biriga tarjima qiladi!
Bundan tashqari, kelgan ma'lumotni TEKSHIRADI (validatsiya).
```

### 4.1 Birinchi Serializer

`products/serializers.py` — yangi fayl yarating:

```python
from rest_framework import serializers
from .models import Product, Category, Review


class CategorySerializer(serializers.ModelSerializer):
    class Meta:
        model = Category
        fields = ['id', 'name', 'slug']


class ProductSerializer(serializers.ModelSerializer):
    class Meta:
        model = Product
        fields = ['id', 'name', 'price', 'description',
                  'category', 'is_active', 'created_at']
        read_only_fields = ['id', 'created_at']
        # read_only → frontend bu maydonlarni o'zgartira OLMAYDI
```

### Qanday ishlaydi?

```python
# ── Python → JSON (Serialization) ──
product = Product.objects.get(id=1)
serializer = ProductSerializer(product)        # 1 ta ob'ekt
serializer.data  # → {"id": 1, "name": "iPhone", ...}

products = Product.objects.all()
serializer = ProductSerializer(products, many=True)   # Ko'p ob'ekt
serializer.data  # → [{"id": 1, ...}, {"id": 2, ...}]

# ── JSON → Python (Deserialization) ──
data = {"name": "Samsung", "price": 9000000, "category": 1}
serializer = ProductSerializer(data=data)
serializer.is_valid()     # True/False — ma'lumot to'g'rimi?
serializer.save()         # Database'ga saqlash
```

### 4.2 Validatsiya — ma'lumotni tekshirish

```python
class ProductSerializer(serializers.ModelSerializer):
    class Meta:
        model = Product
        fields = ['id', 'name', 'price', 'description', 'category']

    # ── Bitta maydonni tekshirish ──
    # Metod nomi: validate_<maydon_nomi>
    def validate_price(self, value):
        if value <= 0:
            raise serializers.ValidationError("Narx 0 dan katta bo'lishi kerak!")
        if value > 1_000_000_000:
            raise serializers.ValidationError("Narx juda katta!")
        return value

    # ── Bir nechta maydonni BIRGA tekshirish ──
    def validate(self, data):
        if data.get('name') and len(data['name']) < 2:
            raise serializers.ValidationError({'name': "Nom juda qisqa!"})
        return data
```

```
❌ Noto'g'ri ma'lumot yuborsangiz:
POST {"name": "A", "price": -100}

Javob (400 Bad Request):
{
    "name": ["Nom juda qisqa!"],
    "price": ["Narx 0 dan katta bo'lishi kerak!"]
}
```

### 4.3 Turli vazifalar uchun alohida Serializerlar ⭐

> Bu professional yondashuv — real loyihalarda **shart**!

```python
# ── Ro'yxat serializer — yengil, tez ──
class ProductListSerializer(serializers.ModelSerializer):
    category_name = serializers.CharField(source='category.name', read_only=True)
    # source='category.name' → ForeignKey orqali nom olish

    class Meta:
        model = Product
        fields = ['id', 'name', 'price', 'category_name', 'image']


# ── Batafsil serializer — to'liq ma'lumot ──
class ProductDetailSerializer(serializers.ModelSerializer):
    category = CategorySerializer(read_only=True)      # Nested (ichma-ich)
    owner_name = serializers.CharField(source='owner.username', read_only=True)
    reviews_count = serializers.SerializerMethodField()
    avg_rating = serializers.SerializerMethodField()

    class Meta:
        model = Product
        fields = ['id', 'name', 'price', 'description', 'category',
                  'owner_name', 'image', 'is_active', 'reviews_count',
                  'avg_rating', 'created_at', 'updated_at']

    def get_reviews_count(self, obj):
        """SerializerMethodField → metod nomi: get_<maydon_nomi>"""
        return obj.reviews.count()

    def get_avg_rating(self, obj):
        from django.db.models import Avg
        result = obj.reviews.aggregate(avg=Avg('rating'))['avg']
        return round(result, 1) if result else 0


# ── Yaratish/Yangilash serializer ──
class ProductCreateSerializer(serializers.ModelSerializer):
    class Meta:
        model = Product
        fields = ['name', 'price', 'description', 'category', 'image']

    def validate_price(self, value):
        if value <= 0:
            raise serializers.ValidationError("Narx musbat bo'lishi kerak!")
        return value
```

### Nega 3 ta serializer? 🤔

```
📋 Ro'yxat (GET /products/):
   Faqat nom, narx, rasm kerak. 1000 ta mahsulot = TEZKOR!

🔍 Batafsil (GET /products/5/):
   Barcha ma'lumot + sharhlar + reyting. 1 ta mahsulot = to'liq.

✏️ Yaratish (POST /products/):
   Faqat yozish kerak bo'lgan maydonlar. id, created_at kerak emas.
```

---

## 5. View — so'rovni qayta ishlash

### View nima?

```
Frontend → URL → VIEW → Serializer → Database
                  ↑
           Bu yerda LOGIKA bor:
           - Kim so'rov yubordi?
           - Ruxsati bormi?
           - Qanday ma'lumot qaytarish kerak?
```

DRF da view yozishning **4 ta usuli** bor — oddiydan murakkabga:

### 5.1 ❶ Function View — eng sodda

```python
from rest_framework.decorators import api_view
from rest_framework.response import Response
from rest_framework import status

@api_view(['GET', 'POST'])
def product_list(request):
    if request.method == 'GET':
        products = Product.objects.all()
        serializer = ProductListSerializer(products, many=True)
        return Response(serializer.data)

    elif request.method == 'POST':
        serializer = ProductCreateSerializer(data=request.data)
        if serializer.is_valid():
            serializer.save(owner=request.user)
            return Response(serializer.data, status=status.HTTP_201_CREATED)
        return Response(serializer.errors, status=status.HTTP_400_BAD_REQUEST)
```

### 5.2 ❷ APIView — OOP uslubda

```python
from rest_framework.views import APIView

class ProductListAPIView(APIView):
    def get(self, request):          # GET metodi uchun alohida funksiya
        products = Product.objects.all()
        serializer = ProductListSerializer(products, many=True)
        return Response(serializer.data)

    def post(self, request):         # POST metodi uchun alohida funksiya
        serializer = ProductCreateSerializer(data=request.data)
        if serializer.is_valid():
            serializer.save(owner=request.user)
            return Response(serializer.data, status=201)
        return Response(serializer.errors, status=400)
```

### 5.3 ❸ GenericView — kamroq kod

> Ko'rdingizmi? Yuqoridagi 2 ta usulda har safar xuddi shu kodni yozyapmiz. **GenericView** bu takroriy kodni o'zi yozadi:

```python
from rest_framework import generics

class ProductListCreateView(generics.ListCreateAPIView):
    """GET + POST — 3 qator kifoya!"""
    queryset = Product.objects.all()
    serializer_class = ProductListSerializer

    def get_serializer_class(self):
        if self.request.method == 'POST':
            return ProductCreateSerializer
        return ProductListSerializer

    def perform_create(self, serializer):
        serializer.save(owner=self.request.user)


class ProductDetailView(generics.RetrieveUpdateDestroyAPIView):
    """GET + PUT + PATCH + DELETE — 3 qator kifoya!"""
    queryset = Product.objects.all()
    serializer_class = ProductDetailSerializer
```

### 5.4 ❹ ViewSet + Router — eng samarali ⭐

> **ViewSet** — BARCHA CRUD amallarni BITTA klassda birlashtiradi.

```python
from rest_framework import viewsets

class ProductViewSet(viewsets.ModelViewSet):
    """
    Avtomatik yaratilgan endpoint'lar:
    ┌────────────────┬────────┬─────────────────────┐
    │    Amal        │ Metod  │ URL                  │
    ├────────────────┼────────┼─────────────────────┤
    │ list           │ GET    │ /products/            │
    │ create         │ POST   │ /products/            │
    │ retrieve       │ GET    │ /products/{id}/       │
    │ update         │ PUT    │ /products/{id}/       │
    │ partial_update │ PATCH  │ /products/{id}/       │
    │ destroy        │ DELETE │ /products/{id}/       │
    └────────────────┴────────┴─────────────────────┘
    """
    queryset = Product.objects.select_related('category', 'owner').all()
    # select_related → N+1 muammosini hal qiladi (pastda tushuntiriladi)

    def get_serializer_class(self):
        """Har bir amal uchun mos serializer"""
        if self.action == 'list':
            return ProductListSerializer
        elif self.action in ['create', 'update', 'partial_update']:
            return ProductCreateSerializer
        return ProductDetailSerializer  # retrieve

    def get_permissions(self):
        """Ko'rish — hamma uchun. Yozish — faqat kirganlar."""
        from rest_framework.permissions import AllowAny, IsAuthenticated
        if self.action in ['list', 'retrieve']:
            return [AllowAny()]
        return [IsAuthenticated()]

    def perform_create(self, serializer):
        serializer.save(owner=self.request.user)
```

### Qaysi birini tanlash kerak?

```
┌─────────────────────────────────┬──────────────────┐
│ Vaziyat                         │ Tavsiya          │
├─────────────────────────────────┼──────────────────┤
│ To'liq CRUD (eng ko'p holat)    │ ModelViewSet  ⭐ │
│ Faqat GET + POST                │ ListCreateAPIView│
│ Murakkab maxsus logika          │ APIView          │
│ Juda oddiy endpoint             │ @api_view        │
└─────────────────────────────────┴──────────────────┘
```

---

## 6. URL va Router

### 6.1 ViewSet uchun — Router (avtomatik URL)

```python
# products/urls.py
from django.urls import path, include
from rest_framework.routers import DefaultRouter
from . import views

router = DefaultRouter()
router.register('products', views.ProductViewSet, basename='product')
router.register('categories', views.CategoryViewSet, basename='category')
# Router avtomatik 6 ta URL yaratadi (CRUD uchun)!

urlpatterns = [
    path('', include(router.urls)),
]
```

### 6.2 Asosiy URL'lar

```python
# config/urls.py
from django.contrib import admin
from django.urls import path, include
from django.conf import settings
from django.conf.urls.static import static

urlpatterns = [
    path('admin/', admin.site.urls),
    path('api/v1/', include('products.urls')),      # Mahsulotlar
    path('api/v1/auth/', include('accounts.urls')),  # Auth
]

if settings.DEBUG:
    urlpatterns += static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)
```

### 6.3 Tekshirish

```bash
python manage.py runserver
# Brauzerda: http://127.0.0.1:8000/api/v1/products/
# DRF ning chiroyli UI'sini ko'rasiz! 🎉
```

---

## 7. Authentication

### JWT qanday ishlaydi?

```mermaid
sequenceDiagram
    participant U as 👤 Foydalanuvchi
    participant S as 🖥️ Server

    U->>S: POST /login/ {username, password}
    S-->>U: {access: "eyJ...", refresh: "eyJ..."}
    Note right of U: access = 30 daqiqa ishlaydi
    Note right of U: refresh = 7 kun ishlaydi

    U->>S: GET /products/ + Header: "Bearer eyJ..."
    S-->>U: [mahsulotlar ro'yxati]

    Note over U: access token eskirdi...
    U->>S: POST /token/refresh/ {refresh: "eyJ..."}
    S-->>U: {access: "YANGI_TOKEN"}
```

### 7.1 Serializer'lar

```python
# accounts/serializers.py
from rest_framework import serializers
from django.contrib.auth import get_user_model
from django.contrib.auth.password_validation import validate_password

User = get_user_model()

class RegisterSerializer(serializers.ModelSerializer):
    password = serializers.CharField(write_only=True, validators=[validate_password])
    # write_only=True → JSON javobda ko'rinMAYDI (xavfsizlik!)
    password_confirm = serializers.CharField(write_only=True)

    class Meta:
        model = User
        fields = ['username', 'email', 'phone', 'password', 'password_confirm']

    def validate(self, data):
        if data['password'] != data['password_confirm']:
            raise serializers.ValidationError({'password_confirm': "Parollar mos kelmadi!"})
        return data

    def create(self, validated_data):
        validated_data.pop('password_confirm')
        return User.objects.create_user(**validated_data)
        #                  ↑ create_user → parolni XESH qiladi
        #                    create      → parolni OCHIQ saqlaydi ❌


class ProfileSerializer(serializers.ModelSerializer):
    class Meta:
        model = User
        fields = ['id', 'username', 'email', 'phone', 'avatar', 'bio', 'date_joined']
        read_only_fields = ['id', 'date_joined']
```

### 7.2 View'lar

```python
# accounts/views.py
from rest_framework import generics
from rest_framework.permissions import AllowAny, IsAuthenticated

class RegisterView(generics.CreateAPIView):
    serializer_class = RegisterSerializer
    permission_classes = [AllowAny]

class ProfileView(generics.RetrieveUpdateAPIView):
    serializer_class = ProfileSerializer
    permission_classes = [IsAuthenticated]

    def get_object(self):
        return self.request.user  # O'zining profilini qaytaradi
```

### 7.3 URL'lar

```python
# accounts/urls.py
from django.urls import path
from rest_framework_simplejwt.views import TokenObtainPairView, TokenRefreshView
from . import views

urlpatterns = [
    path('register/', views.RegisterView.as_view()),
    path('login/', TokenObtainPairView.as_view()),        # → {access, refresh}
    path('token/refresh/', TokenRefreshView.as_view()),    # → {access}
    path('profile/', views.ProfileView.as_view()),
]
```

### 7.4 Frontend'dan ishlatish

```javascript
// 1️⃣ LOGIN
const res = await fetch('/api/v1/auth/login/', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ username: 'ali', password: 'parol123' })
});
const { access, refresh } = await res.json();

// 2️⃣ API GA SO'ROV (access token bilan)
const products = await fetch('/api/v1/products/', {
    headers: { 'Authorization': `Bearer ${access}` }
});

// 3️⃣ TOKEN YANGILASH (eskirganda)
const newTokens = await fetch('/api/v1/auth/token/refresh/', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ refresh })
});
```

---

## 8. Permission — ruxsat boshqaruvi

```
Authentication: "SIZ KIMSIZ?"  →  Ali
Permission:     "ALI GA RUXSAT BORMI?"  →  Ha / Yo'q
```

### 8.1 Tayyor Permission'lar

| Permission | Ma'nosi |
|-----------|---------|
| `AllowAny` | Hamma uchun (loginsiz ham) |
| `IsAuthenticated` | Faqat tizimga kirganlar |
| `IsAdminUser` | Faqat admin (`is_staff=True`) |
| `IsAuthenticatedOrReadOnly` | Kirganlar yoza oladi, boshqalar faqat o'qiydi |

### 8.2 Custom Permission

```python
# core/permissions.py
from rest_framework.permissions import BasePermission, SAFE_METHODS

class IsOwnerOrReadOnly(BasePermission):
    """Egasi o'zgartira oladi. Boshqalar faqat ko'radi."""
    message = "Faqat egasi o'zgartira oladi!"

    def has_object_permission(self, request, view, obj):
        if request.method in SAFE_METHODS:   # GET, HEAD, OPTIONS
            return True
        return obj.owner == request.user     # Yozish → faqat egasi
```

```python
# View'da ishlatish
class ProductViewSet(viewsets.ModelViewSet):
    def get_permissions(self):
        if self.action in ['list', 'retrieve']:
            return [AllowAny()]
        if self.action in ['update', 'partial_update', 'destroy']:
            return [IsAuthenticated(), IsOwnerOrReadOnly()]
        return [IsAuthenticated()]
```

---

## 9. Filtering, Search, Ordering

### O'rnatish (settings.py da allaqachon qo'shilgan)

### ViewSet'da ishlatish

```python
class ProductViewSet(viewsets.ModelViewSet):
    queryset = Product.objects.all()

    # Filtrlash (aniq qiymat bo'yicha)
    filterset_fields = ['category', 'is_active']
    # → /products/?category=1&is_active=true

    # Qidirish (matn bo'yicha)
    search_fields = ['name', 'description']
    # → /products/?search=telefon

    # Tartiblash
    ordering_fields = ['price', 'created_at']
    ordering = ['-created_at']
    # → /products/?ordering=price   (arzon → qimmat)
    # → /products/?ordering=-price  (qimmat → arzon)
```

### Murakkab filtrlash (FilterSet)

```python
# products/filters.py
import django_filters
from .models import Product

class ProductFilter(django_filters.FilterSet):
    min_price = django_filters.NumberFilter(field_name='price', lookup_expr='gte')
    max_price = django_filters.NumberFilter(field_name='price', lookup_expr='lte')
    # gte = greater than or equal (≥)
    # lte = less than or equal (≤)

    class Meta:
        model = Product
        fields = ['category', 'is_active']
```

```python
# View'da:
class ProductViewSet(viewsets.ModelViewSet):
    filterset_class = ProductFilter   # filterset_fields O'RNIGA
```

```
Misol: /products/?min_price=10000&max_price=50000&search=samsung&ordering=-price
       → Samsung, 10K-50K orasida, qimmatdan arzon
```

---

## 10. Pagination — sahifalash

10 000 ta mahsulotni birdaniga yuborish sekin. **Pagination** sahifalarga bo'ladi:

```python
# settings.py da allaqachon sozlangan (PAGE_SIZE = 20)
```

**Javob formati:**
```json
{
    "count": 150,
    "next": "http://localhost:8000/api/v1/products/?page=2",
    "previous": null,
    "results": [ ... 20 ta mahsulot ... ]
}
```

```
/products/            → 1-sahifa
/products/?page=3     → 3-sahifa
/products/?page_size=50  → sahifada 50 ta
```

---

## 11. Nested Serializer

### Oddiy (faqat ID) vs Nested (to'liq ma'lumot)

```python
# ❌ Oddiy — faqat ID qaytadi
class ProductSerializer(serializers.ModelSerializer):
    class Meta:
        fields = ['id', 'name', 'category']  # → "category": 3

# ✅ Nested — to'liq ob'ekt qaytadi
class ProductDetailSerializer(serializers.ModelSerializer):
    category = CategorySerializer(read_only=True)
    class Meta:
        fields = ['id', 'name', 'category']
        # → "category": {"id": 3, "name": "Telefonlar", "slug": "telefonlar"}
```

---

## 12. File Upload — fayl yuklash

```python
# Serializer'da validatsiya:
class ProductCreateSerializer(serializers.ModelSerializer):
    class Meta:
        model = Product
        fields = ['name', 'price', 'description', 'category', 'image']

    def validate_image(self, value):
        if value and value.size > 5 * 1024 * 1024:
            raise serializers.ValidationError("Rasm 5MB dan katta bo'lmasin!")
        return value
```

```javascript
// Frontend'dan yuklash:
const formData = new FormData();
formData.append('name', 'iPhone');
formData.append('price', 12000000);
formData.append('image', fileInput.files[0]);

fetch('/api/v1/products/', {
    method: 'POST',
    headers: { 'Authorization': `Bearer ${token}` },
    body: formData   // Content-Type qo'YMANG!
});
```

---

## 13. Custom Action

CRUD'dan tashqari maxsus endpoint'lar:

```python
from rest_framework.decorators import action

class ProductViewSet(viewsets.ModelViewSet):

    @action(detail=False, methods=['get'], url_path='my-products')
    def my_products(self, request):
        """GET /products/my-products/ — o'zim yaratgan mahsulotlar"""
        products = self.get_queryset().filter(owner=request.user)
        serializer = ProductListSerializer(products, many=True)
        return Response(serializer.data)

    @action(detail=True, methods=['post'])
    def toggle_active(self, request, pk=None):
        """POST /products/5/toggle_active/ — aktiv/noaktiv qilish"""
        product = self.get_object()
        product.is_active = not product.is_active
        product.save()
        return Response({'is_active': product.is_active})

    @action(detail=False, methods=['get'])
    def statistics(self, request):
        """GET /products/statistics/ — statistika"""
        from django.db.models import Count, Avg
        return Response(Product.objects.aggregate(
            total=Count('id'), avg_price=Avg('price')
        ))
```

---

## 14. Testing — testlash

```python
# products/tests.py
from rest_framework.test import APITestCase
from rest_framework import status
from django.urls import reverse

class ProductTests(APITestCase):
    def setUp(self):
        """Har test OLDIDAN ma'lumot tayyorlash"""
        self.user = User.objects.create_user(username='test', password='test123')
        self.category = Category.objects.create(name='Test', slug='test')
        self.product = Product.objects.create(
            name='Mahsulot', price=10000,
            category=self.category, owner=self.user
        )
        self.client.force_authenticate(user=self.user)

    def test_list(self):
        res = self.client.get(reverse('product-list'))
        self.assertEqual(res.status_code, 200)

    def test_create(self):
        data = {'name': 'Yangi', 'price': 5000, 'category': self.category.id}
        res = self.client.post(reverse('product-list'), data)
        self.assertEqual(res.status_code, 201)

    def test_unauthorized(self):
        self.client.force_authenticate(user=None)
        res = self.client.post(reverse('product-list'), {})
        self.assertEqual(res.status_code, 401)
```

```bash
python manage.py test              # Barcha testlar
python manage.py test products     # Faqat products
```

---

## 15. Swagger — API hujjati

```python
# config/urls.py ga qo'shing:
from drf_yasg.views import get_schema_view
from drf_yasg import openapi

schema_view = get_schema_view(
    openapi.Info(title="Online Do'kon API", default_version='v1'),
    public=True,
)

urlpatterns += [
    path('swagger/', schema_view.with_ui('swagger')),
    path('redoc/', schema_view.with_ui('redoc')),
]
# → http://localhost:8000/swagger/ — interaktiv API hujjati!
```

---

## 16. Best Practices

### ⚡ N+1 muammosi — eng muhim optimizatsiya!

```python
# ❌ YOMON — 100 mahsulot = 101 SQL so'rov!
products = Product.objects.all()
for p in products:
    print(p.category.name)   # Har biri uchun ALOHIDA SQL!

# ✅ YAXSHI — 100 mahsulot = 1-2 SQL so'rov!
products = Product.objects.select_related('category').all()
# select_related  → ForeignKey uchun (JOIN)
# prefetch_related → ManyToMany va teskari FK uchun (alohida query)
```

### 🔒 Xavfsizlik

```python
# .env faylda maxfiy kalitlar saqlang:
# SECRET_KEY=juda-maxfiy-kalit
# DEBUG=True

from decouple import config
SECRET_KEY = config('SECRET_KEY')
DEBUG = config('DEBUG', default=False, cast=bool)
```

### 📋 Umumiy nasihatlar

| ✅ Qiling | ❌ Qilmang |
|-----------|-----------|
| Custom User model yarating | `fields = '__all__'` ishlatmang |
| `select_related` ishlating | Production'da `DEBUG=True` qoldirmang |
| Alohida serializer'lar yozing | Parolni ochiq(`create`) saqlashga |
| API versiyalang (`/api/v1/`) | Barcha so'rovlarga `AllowAny` qo'ymang |
| Test yozing | Validatsiyani unutmang |

---


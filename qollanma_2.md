# 📋 DRF Cheatsheet — Tezkor Yo'riqnoma

> Har kuni ishlatadigan DRF kodlari — bir joyda.

---

## 🔧 O'rnatish

```bash
pip install django djangorestframework
pip install djangorestframework-simplejwt django-filter django-cors-headers drf-yasg Pillow
```

---

## 📦 Serializer — tez yo'riqnoma

```python
# ── Oddiy ModelSerializer ──
class ProductSerializer(serializers.ModelSerializer):
    class Meta:
        model = Product
        fields = ['id', 'name', 'price']      # Aniq ro'yxat ✅
        # fields = '__all__'                    # Hammasi (tavsiya etilMAYDI ❌)
        read_only_fields = ['id', 'created_at']

# ── Qo'shimcha maydon (hisoblanadigan) ──
class ProductSerializer(serializers.ModelSerializer):
    total = serializers.SerializerMethodField()         # Hisoblangan maydon
    category_name = serializers.CharField(source='category.name', read_only=True)  # FK orqali

    def get_total(self, obj):      # get_<maydon_nomi>
        return obj.price * obj.quantity

# ── Nested (ichma-ich) ──
class ProductDetailSerializer(serializers.ModelSerializer):
    category = CategorySerializer(read_only=True)       # To'liq ob'ekt
    reviews = ReviewSerializer(many=True, read_only=True)  # Ko'p ob'ekt

# ── Validatsiya ──
    def validate_price(self, value):                    # Bitta maydon
        if value <= 0: raise serializers.ValidationError("Musbat bo'lsin!")
        return value

    def validate(self, data):                           # Ko'p maydon
        return data
```

---

## 🖥️ View turlari

```python
# ❶ Function View
@api_view(['GET', 'POST'])
def product_list(request): ...

# ❷ APIView
class ProductView(APIView):
    def get(self, request): ...
    def post(self, request): ...

# ❸ Generic View
class ProductList(generics.ListCreateAPIView):
    queryset = Product.objects.all()
    serializer_class = ProductSerializer

# ❹ ViewSet (ENG YAXSHI ⭐)
class ProductViewSet(viewsets.ModelViewSet):
    queryset = Product.objects.all()
    serializer_class = ProductSerializer
```

### Generic View turlari

| Klass | Metodlar | Vazifa |
|-------|----------|--------|
| `ListAPIView` | GET | Ro'yxat |
| `CreateAPIView` | POST | Yaratish |
| `RetrieveAPIView` | GET | Bitta olish |
| `UpdateAPIView` | PUT, PATCH | Yangilash |
| `DestroyAPIView` | DELETE | O'chirish |
| `ListCreateAPIView` | GET, POST | Ro'yxat + Yaratish |
| `RetrieveUpdateDestroyAPIView` | GET, PUT, PATCH, DELETE | Bitta + Yangilash + O'chirish |

---

## 🔗 URL / Router

```python
# Router (ViewSet bilan)
router = DefaultRouter()
router.register('products', ProductViewSet, basename='product')
urlpatterns = [path('', include(router.urls))]

# Oddiy URL (GenericView bilan)
urlpatterns = [
    path('products/', ProductListView.as_view()),
    path('products/<int:pk>/', ProductDetailView.as_view()),
]
```

---

## 🔐 Auth & Permissions

```python
# ── JWT URL'lari ──
path('login/', TokenObtainPairView.as_view()),       # → {access, refresh}
path('token/refresh/', TokenRefreshView.as_view()),   # → {access}

# ── Permission turlari ──
AllowAny                      # Hamma
IsAuthenticated               # Faqat kirganlar
IsAdminUser                   # Faqat admin
IsAuthenticatedOrReadOnly     # Kirganlar yozadi, boshqalar o'qiydi

# ── ViewSet'da dinamik permission ──
def get_permissions(self):
    if self.action in ['list', 'retrieve']:
        return [AllowAny()]
    return [IsAuthenticated()]

# ── Custom Permission ──
class IsOwnerOrReadOnly(BasePermission):
    def has_object_permission(self, request, view, obj):
        if request.method in SAFE_METHODS:
            return True
        return obj.owner == request.user
```

---

## 🔍 Filter / Search / Ordering

```python
# settings.py
'DEFAULT_FILTER_BACKENDS': [
    'django_filters.rest_framework.DjangoFilterBackend',
    'rest_framework.filters.SearchFilter',
    'rest_framework.filters.OrderingFilter',
]

# ViewSet'da
filterset_fields = ['category', 'is_active']   # ?category=1
search_fields = ['name', 'description']         # ?search=iphone
ordering_fields = ['price', 'created_at']        # ?ordering=-price
ordering = ['-created_at']                       # Default tartib
```

---

## 📄 Pagination

```python
# settings.py
'DEFAULT_PAGINATION_CLASS': 'rest_framework.pagination.PageNumberPagination',
'PAGE_SIZE': 20,

# Custom
class MyPagination(PageNumberPagination):
    page_size = 20
    page_size_query_param = 'page_size'
    max_page_size = 100
```

---

## ⚡ Queryset Optimizatsiya

```python
# ❌ N+1 muammosi (100 mahsulot = 101 SQL!)
Product.objects.all()

# ✅ select_related — ForeignKey uchun (1 SQL)
Product.objects.select_related('category', 'owner')

# ✅ prefetch_related — ManyToMany / Reverse FK (2 SQL)
Product.objects.prefetch_related('reviews', 'tags')

# ✅ Ikkalasi birga
Product.objects.select_related('category').prefetch_related('reviews')
```

---

## 🎯 Custom Action

```python
@action(detail=False, methods=['get'])           # /products/my-products/
def my_products(self, request): ...

@action(detail=True, methods=['post'])           # /products/5/toggle/
def toggle(self, request, pk=None): ...
```

---

## 🧪 Testing

```python
from rest_framework.test import APITestCase

class MyTest(APITestCase):
    def setUp(self):
        self.user = User.objects.create_user(username='test', password='123')
        self.client.force_authenticate(user=self.user)

    def test_list(self):
        res = self.client.get(reverse('product-list'))
        self.assertEqual(res.status_code, 200)

    def test_create(self):
        res = self.client.post(reverse('product-list'), {'name': 'T', 'price': 100})
        self.assertEqual(res.status_code, 201)
```

---

## 📊 Status kodlari

| Kod | Nomi | Qachon ishlatiladi |
|-----|------|--------------------|
| `200` | OK | Muvaffaqiyatli GET/PUT/PATCH |
| `201` | Created | POST muvaffaqiyatli |
| `204` | No Content | DELETE muvaffaqiyatli |
| `400` | Bad Request | Validatsiya xatosi |
| `401` | Unauthorized | Token yo'q / eskirgan |
| `403` | Forbidden | Ruxsat yo'q |
| `404` | Not Found | Ob'ekt topilmadi |
| `405` | Method Not Allowed | Noto'g'ri HTTP metod |
| `500` | Server Error | Koddagi xato |

---

## 🚨 Ko'p uchraydigan xatolar

### 1. `ImproperlyConfigured: AUTH_USER_MODEL`
```python
# ✅ settings.py ga qo'shing (migrate dan OLDIN!)
AUTH_USER_MODEL = 'accounts.User'
```

### 2. `No 'Access-Control-Allow-Origin'` (CORS xatosi)
```python
# ✅ corsheaders o'rnatib, MIDDLEWARE ning ENG TEPASIGA qo'ying
MIDDLEWARE = ['corsheaders.middleware.CorsMiddleware', ...]
CORS_ALLOW_ALL_ORIGINS = True  # Dev uchun
```

### 3. `"detail": "Authentication credentials were not provided."`
```python
# ✅ So'rov headeriga token qo'shing:
# Authorization: Bearer eyJhbGci...
```

### 4. `serializers.ValidationError` ishlamsaydi
```python
# ✅ raise ishlatish kerak!
raise serializers.ValidationError("Xato!")  # ✅
serializers.ValidationError("Xato!")         # ❌ raise yo'q!
```

### 5. Related ob'ektlar N+1 muammo
```python
# ✅ get_queryset'da select_related ishlating
def get_queryset(self):
    return Product.objects.select_related('category', 'owner')
```

---

## 📁 Loyiha strukturasi

```
project/
├── config/
│   ├── settings.py          # Sozlamalar
│   ├── urls.py              # Asosiy URL'lar
│   └── wsgi.py
├── core/                    # Umumiy kodlar
│   ├── permissions.py
│   └── pagination.py
├── accounts/                # Auth
│   ├── models.py            # Custom User
│   ├── serializers.py
│   ├── views.py
│   └── urls.py
├── products/                # Mahsulotlar
│   ├── models.py
│   ├── serializers.py
│   ├── views.py
│   ├── urls.py
│   ├── filters.py
│   └── tests.py
├── .env
├── requirements.txt
└── manage.py
```

---


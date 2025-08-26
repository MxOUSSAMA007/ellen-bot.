# إصلاحات الأمان الحرجة

## 1. تحسين نظام المصادقة

### مشكلة كلمات المرور الضعيفة
```python
# المشكلة الحالية في bot/api.py
def tg_credentials(user_id: int):
    username = f"telegram{user_id}"
    password = f"{user_id}{settings.AUTO_PASSWORD_SALT}"  # ضعيف جداً
    return username, password

# الحل المقترح
import secrets
import hashlib

def generate_secure_password(user_id: int, salt: str) -> str:
    """توليد كلمة مرور قوية باستخدام التشفير"""
    random_bytes = secrets.token_bytes(32)
    combined = f"{user_id}{salt}{random_bytes.hex()}"
    return hashlib.sha256(combined.encode()).hexdigest()[:32]
```

## 2. تحسين JWT Security

### مفاتيح JWT قوية
```python
# إضافة إلى backend/security.py
import secrets

def generate_jwt_secret() -> str:
    """توليد مفتاح JWT قوي"""
    return secrets.token_urlsafe(64)

# تحسين إعدادات JWT
JWT_SETTINGS = {
    "algorithm": "HS256",
    "expire_minutes": 30,  # تقليل مدة انتهاء الصلاحية
    "refresh_expire_days": 7,
    "issuer": "ellen-trading",
    "audience": "ellen-users"
}
```

## 3. تشفير البيانات الحساسة

### تشفير API Keys
```python
from cryptography.fernet import Fernet

class SecureStorage:
    def __init__(self, key: bytes):
        self.cipher = Fernet(key)
    
    def encrypt(self, data: str) -> str:
        return self.cipher.encrypt(data.encode()).decode()
    
    def decrypt(self, encrypted_data: str) -> str:
        return self.cipher.decrypt(encrypted_data.encode()).decode()
```

## 4. Rate Limiting متقدم

### حماية من الهجمات
```python
from slowapi import Limiter, _rate_limit_exceeded_handler
from slowapi.util import get_remote_address
from slowapi.errors import RateLimitExceeded

limiter = Limiter(key_func=get_remote_address)

# تطبيق على الـ endpoints الحساسة
@app.post("/auth/login")
@limiter.limit("5/minute")  # 5 محاولات في الدقيقة
async def login(request: Request, ...):
    pass
```

## 5. Input Validation شامل

### التحقق من المدخلات
```python
from pydantic import validator, Field
import re

class SecureRecommendRequest(BaseModel):
    strategy: str = Field(..., regex="^(scalping|swing|long_term)$")
    symbol: str = Field(..., min_length=3, max_length=10)
    
    @validator('symbol')
    def validate_symbol(cls, v):
        if not re.match(r'^[A-Z]{3,10}$', v):
            raise ValueError('Invalid symbol format')
        return v
```

## 6. Database Security

### حماية من SQL Injection
```python
# استخدام Parameterized Queries دائماً
# تجنب string concatenation في SQL

# صحيح
user = db.query(User).filter(User.username == username).first()

# خطأ - لا تفعل هذا
# query = f"SELECT * FROM users WHERE username = '{username}'"
```

## 7. CORS Security

### إعدادات CORS آمنة
```python
app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://yourdomain.com"],  # محدد وليس "*"
    allow_credentials=True,
    allow_methods=["GET", "POST", "PUT", "DELETE"],
    allow_headers=["Authorization", "Content-Type"],
    max_age=3600
)
```

## 8. Environment Variables Security

### إدارة آمنة للمتغيرات
```python
# إضافة إلى .env
JWT_SECRET=your-super-secure-jwt-secret-here-64-chars-minimum
DATABASE_URL=postgresql://user:pass@localhost/db
BINANCE_API_KEY=your-encrypted-api-key
BINANCE_SECRET_KEY=your-encrypted-secret-key
ENCRYPTION_KEY=your-fernet-encryption-key

# في الكود
from pydantic import BaseSettings

class SecureSettings(BaseSettings):
    jwt_secret: str = Field(..., min_length=32)
    database_url: str
    binance_api_key: str
    binance_secret_key: str
    
    class Config:
        env_file = ".env"
        case_sensitive = False
```
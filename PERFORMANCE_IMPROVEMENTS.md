# تحسينات الأداء

## 1. Redis Caching System

### تطبيق Caching للبيانات المتكررة
```python
import redis
import json
from datetime import timedelta

class CacheManager:
    def __init__(self, redis_url: str):
        self.redis = redis.from_url(redis_url)
    
    async def get_cached_price(self, symbol: str) -> float:
        """الحصول على السعر من الكاش"""
        cached = self.redis.get(f"price:{symbol}")
        if cached:
            return float(cached)
        return None
    
    async def cache_price(self, symbol: str, price: float, ttl: int = 60):
        """حفظ السعر في الكاش لمدة دقيقة"""
        self.redis.setex(f"price:{symbol}", ttl, str(price))
    
    async def get_cached_orderbook(self, symbol: str):
        """الحصول على order book من الكاش"""
        cached = self.redis.get(f"orderbook:{symbol}")
        if cached:
            return json.loads(cached)
        return None
    
    async def cache_orderbook(self, symbol: str, data: dict, ttl: int = 30):
        """حفظ order book في الكاش لمدة 30 ثانية"""
        self.redis.setex(f"orderbook:{symbol}", ttl, json.dumps(data))
```

## 2. Database Optimization

### إضافة Indexes مهمة
```sql
-- إضافة indexes للاستعلامات السريعة
CREATE INDEX idx_trades_user_created ON trades(user_id, created_at DESC);
CREATE INDEX idx_trades_symbol_created ON trades(symbol, created_at DESC);
CREATE INDEX idx_recommendations_user_created ON recommendations(user_id, created_at DESC);
CREATE INDEX idx_recommendations_symbol ON recommendations(symbol);
CREATE INDEX idx_liquidity_events_symbol_created ON liquidity_events(symbol, created_at DESC);

-- Index مركب للاستعلامات المعقدة
CREATE INDEX idx_trades_user_symbol_date ON trades(user_id, symbol, created_at DESC);
```

### Connection Pooling محسن
```python
from sqlalchemy.pool import QueuePool

engine = create_engine(
    DATABASE_URL,
    poolclass=QueuePool,
    pool_size=20,          # عدد الاتصالات الأساسية
    max_overflow=30,       # الحد الأقصى للاتصالات الإضافية
    pool_pre_ping=True,    # فحص الاتصالات قبل الاستخدام
    pool_recycle=3600,     # إعادة تدوير الاتصالات كل ساعة
    echo=False             # تعطيل SQL logging في الإنتاج
)
```

## 3. API Response Optimization

### تحسين استجابة APIs
```python
from fastapi import BackgroundTasks
from functools import lru_cache

class OptimizedBinanceService:
    def __init__(self):
        self.session = httpx.AsyncClient(
            timeout=httpx.Timeout(10.0, connect=5.0),
            limits=httpx.Limits(max_keepalive_connections=20, max_connections=100)
        )
    
    @lru_cache(maxsize=100)
    def get_cached_exchange_info(self):
        """معلومات البورصة لا تتغير كثيراً"""
        pass
    
    async def batch_get_prices(self, symbols: list) -> dict:
        """الحصول على أسعار متعددة في طلب واحد"""
        url = f"{BINANCE_BASE}/api/v3/ticker/price"
        response = await self.session.get(url)
        all_prices = response.json()
        
        return {
            item['symbol']: float(item['price']) 
            for item in all_prices 
            if item['symbol'] in symbols
        }
```

## 4. Background Tasks

### معالجة المهام الثقيلة في الخلفية
```python
from celery import Celery

celery_app = Celery(
    "ellen_tasks",
    broker="redis://redis:6379/1",
    backend="redis://redis:6379/2"
)

@celery_app.task
def update_ml_model():
    """تحديث نموذج التعلم الآلي في الخلفية"""
    pass

@celery_app.task
def calculate_daily_performance():
    """حساب الأداء اليومي لجميع المستخدمين"""
    pass

@celery_app.task
def cleanup_old_data():
    """تنظيف البيانات القديمة"""
    pass
```

## 5. Memory Optimization

### تحسين استخدام الذاكرة
```python
import gc
from typing import Generator

def process_large_dataset_in_chunks(data: list, chunk_size: int = 1000) -> Generator:
    """معالجة البيانات الكبيرة على دفعات"""
    for i in range(0, len(data), chunk_size):
        chunk = data[i:i + chunk_size]
        yield chunk
        # تنظيف الذاكرة بعد كل دفعة
        gc.collect()

class MemoryEfficientAnalyzer:
    def __init__(self):
        self.batch_size = 1000
    
    def analyze_trades_efficiently(self, user_id: int):
        """تحليل الصفقات بكفاءة في الذاكرة"""
        query = db.query(Trade).filter(Trade.user_id == user_id)
        
        # معالجة البيانات على دفعات
        for batch in query.yield_per(self.batch_size):
            # معالجة الدفعة
            self.process_batch(batch)
            # تنظيف الذاكرة
            db.expunge_all()
```

## 6. Async Optimization

### تحسين العمليات غير المتزامنة
```python
import asyncio
from concurrent.futures import ThreadPoolExecutor

class AsyncOptimizer:
    def __init__(self):
        self.executor = ThreadPoolExecutor(max_workers=10)
    
    async def parallel_api_calls(self, symbols: list):
        """استدعاءات API متوازية"""
        tasks = []
        for symbol in symbols:
            task = asyncio.create_task(
                binance_service.get_24h_ticker(symbol)
            )
            tasks.append(task)
        
        results = await asyncio.gather(*tasks, return_exceptions=True)
        return results
    
    async def cpu_intensive_task(self, data):
        """تشغيل المهام الثقيلة في thread pool"""
        loop = asyncio.get_event_loop()
        result = await loop.run_in_executor(
            self.executor, 
            self.heavy_calculation, 
            data
        )
        return result
```

## 7. Monitoring والقياس

### مراقبة الأداء
```python
import time
from functools import wraps

def monitor_performance(func):
    """ديكوريتر لمراقبة أداء الدوال"""
    @wraps(func)
    async def wrapper(*args, **kwargs):
        start_time = time.time()
        try:
            result = await func(*args, **kwargs)
            execution_time = time.time() - start_time
            
            # تسجيل الأداء
            logger.info(f"{func.__name__} executed in {execution_time:.2f}s")
            
            # إرسال metrics إلى monitoring system
            metrics.histogram('function_duration', execution_time, tags=[f'function:{func.__name__}'])
            
            return result
        except Exception as e:
            execution_time = time.time() - start_time
            logger.error(f"{func.__name__} failed after {execution_time:.2f}s: {e}")
            raise
    
    return wrapper

@monitor_performance
async def get_recommendation_optimized(user_id: int, strategy: str, symbol: str):
    """توصية محسنة مع مراقبة الأداء"""
    pass
```
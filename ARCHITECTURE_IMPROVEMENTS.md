# تحسينات البنية المعمارية

## 1. Microservices Architecture

### تقسيم النظام إلى خدمات منفصلة
```yaml
# docker-compose.microservices.yml
version: "3.9"

services:
  # خدمة المصادقة
  auth-service:
    build: ./services/auth
    environment:
      - JWT_SECRET=${JWT_SECRET}
      - DATABASE_URL=${AUTH_DB_URL}
    ports:
      - "8001:8000"
  
  # خدمة التداول
  trading-service:
    build: ./services/trading
    environment:
      - DATABASE_URL=${TRADING_DB_URL}
      - REDIS_URL=${REDIS_URL}
    ports:
      - "8002:8000"
    depends_on:
      - redis
      - auth-service
  
  # خدمة التحليل
  analysis-service:
    build: ./services/analysis
    environment:
      - DATABASE_URL=${ANALYSIS_DB_URL}
      - ML_MODEL_PATH=/app/models
    ports:
      - "8003:8000"
    volumes:
      - ml_models:/app/models
  
  # خدمة البيانات
  data-service:
    build: ./services/data
    environment:
      - BINANCE_API_KEY=${BINANCE_API_KEY}
      - REDIS_URL=${REDIS_URL}
    ports:
      - "8004:8000"
    depends_on:
      - redis
  
  # API Gateway
  api-gateway:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf
    depends_on:
      - auth-service
      - trading-service
      - analysis-service
      - data-service

volumes:
  ml_models:
```

### API Gateway Configuration
```nginx
# nginx.conf
events {
    worker_connections 1024;
}

http {
    upstream auth_service {
        server auth-service:8000;
    }
    
    upstream trading_service {
        server trading-service:8000;
    }
    
    upstream analysis_service {
        server analysis-service:8000;
    }
    
    upstream data_service {
        server data-service:8000;
    }
    
    server {
        listen 80;
        
        # Rate limiting
        limit_req_zone $binary_remote_addr zone=api:10m rate=10r/s;
        
        location /auth/ {
            limit_req zone=api burst=20 nodelay;
            proxy_pass http://auth_service/;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
        }
        
        location /trading/ {
            limit_req zone=api burst=20 nodelay;
            proxy_pass http://trading_service/;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
        }
        
        location /analysis/ {
            limit_req zone=api burst=20 nodelay;
            proxy_pass http://analysis_service/;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
        }
        
        location /data/ {
            limit_req zone=api burst=20 nodelay;
            proxy_pass http://data_service/;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
        }
    }
}
```

## 2. Event-Driven Architecture

### نظام الأحداث والرسائل
```python
# events/event_bus.py
import asyncio
import json
from typing import Dict, List, Callable
from dataclasses import dataclass
from datetime import datetime

@dataclass
class Event:
    type: str
    data: dict
    timestamp: datetime
    source: str
    correlation_id: str = None

class EventBus:
    def __init__(self, redis_client):
        self.redis = redis_client
        self.subscribers: Dict[str, List[Callable]] = {}
        self.running = False
    
    async def publish(self, event: Event):
        """نشر حدث"""
        event_data = {
            'type': event.type,
            'data': event.data,
            'timestamp': event.timestamp.isoformat(),
            'source': event.source,
            'correlation_id': event.correlation_id
        }
        
        await self.redis.publish(f"events:{event.type}", json.dumps(event_data))
        
        # تسجيل الحدث للمراجعة
        await self.redis.lpush("event_log", json.dumps(event_data))
        await self.redis.ltrim("event_log", 0, 10000)  # الاحتفاظ بآخر 10000 حدث
    
    def subscribe(self, event_type: str, handler: Callable):
        """الاشتراك في نوع حدث معين"""
        if event_type not in self.subscribers:
            self.subscribers[event_type] = []
        self.subscribers[event_type].append(handler)
    
    async def start_listening(self):
        """بدء الاستماع للأحداث"""
        self.running = True
        pubsub = self.redis.pubsub()
        
        # الاشتراك في جميع أنواع الأحداث
        for event_type in self.subscribers.keys():
            await pubsub.subscribe(f"events:{event_type}")
        
        while self.running:
            try:
                message = await pubsub.get_message(timeout=1.0)
                if message and message['type'] == 'message':
                    await self.handle_message(message)
            except Exception as e:
                print(f"Error handling message: {e}")
    
    async def handle_message(self, message):
        """معالجة الرسائل الواردة"""
        try:
            event_data = json.loads(message['data'])
            event_type = event_data['type']
            
            if event_type in self.subscribers:
                for handler in self.subscribers[event_type]:
                    try:
                        await handler(event_data)
                    except Exception as e:
                        print(f"Error in event handler: {e}")
        except Exception as e:
            print(f"Error parsing event message: {e}")

# استخدام نظام الأحداث
class TradingEventHandlers:
    def __init__(self, db_session, event_bus):
        self.db = db_session
        self.event_bus = event_bus
        self.setup_handlers()
    
    def setup_handlers(self):
        """إعداد معالجات الأحداث"""
        self.event_bus.subscribe("trade_executed", self.handle_trade_executed)
        self.event_bus.subscribe("price_alert", self.handle_price_alert)
        self.event_bus.subscribe("risk_limit_reached", self.handle_risk_limit)
    
    async def handle_trade_executed(self, event_data):
        """معالجة حدث تنفيذ صفقة"""
        trade_data = event_data['data']
        
        # تحديث إحصائيات المستخدم
        await self.update_user_stats(trade_data['user_id'])
        
        # إرسال إشعار للمستخدم
        await self.send_trade_notification(trade_data)
        
        # تحديث نموذج التعلم الآلي
        await self.trigger_model_update(trade_data)
    
    async def handle_price_alert(self, event_data):
        """معالجة تنبيه السعر"""
        alert_data = event_data['data']
        
        # إرسال تنبيه للمستخدمين المهتمين
        await self.send_price_alert(alert_data)
    
    async def handle_risk_limit(self, event_data):
        """معالجة الوصول لحد المخاطر"""
        risk_data = event_data['data']
        
        # إيقاف التداول للمستخدم
        await self.suspend_trading(risk_data['user_id'])
        
        # إرسال تنبيه عاجل
        await self.send_urgent_notification(risk_data)
```

## 3. CQRS Pattern

### فصل القراءة عن الكتابة
```python
# cqrs/commands.py
from dataclasses import dataclass
from typing import Optional
from datetime import datetime

@dataclass
class CreateTradeCommand:
    user_id: int
    symbol: str
    side: str
    quantity: float
    price: float
    timestamp: datetime

@dataclass
class UpdateRiskLimitsCommand:
    user_id: int
    daily_loss_limit: float
    position_size_limit: float
    timestamp: datetime

class CommandHandler:
    def __init__(self, db_session, event_bus):
        self.db = db_session
        self.event_bus = event_bus
    
    async def handle_create_trade(self, command: CreateTradeCommand):
        """معالجة أمر إنشاء صفقة"""
        # التحقق من صحة البيانات
        if not self.validate_trade_command(command):
            raise ValueError("Invalid trade command")
        
        # إنشاء الصفقة
        trade = Trade(
            user_id=command.user_id,
            symbol=command.symbol,
            side=command.side,
            qty=command.quantity,
            price=command.price,
            created_at=command.timestamp
        )
        
        self.db.add(trade)
        self.db.commit()
        
        # نشر حدث
        await self.event_bus.publish(Event(
            type="trade_created",
            data={
                "trade_id": trade.id,
                "user_id": command.user_id,
                "symbol": command.symbol,
                "side": command.side,
                "quantity": command.quantity,
                "price": command.price
            },
            timestamp=datetime.utcnow(),
            source="trading_service"
        ))
        
        return trade

# cqrs/queries.py
class QueryHandler:
    def __init__(self, read_db_session):
        self.read_db = read_db_session
    
    async def get_user_trading_stats(self, user_id: int) -> dict:
        """الحصول على إحصائيات التداول للمستخدم"""
        # استعلام محسن للقراءة فقط
        stats = self.read_db.execute("""
            SELECT 
                COUNT(*) as total_trades,
                SUM(CASE WHEN pnl > 0 THEN 1 ELSE 0 END) as winning_trades,
                SUM(pnl) as total_pnl,
                AVG(pnl) as avg_pnl,
                MAX(pnl) as best_trade,
                MIN(pnl) as worst_trade
            FROM trades 
            WHERE user_id = :user_id AND pnl IS NOT NULL
        """, {"user_id": user_id}).fetchone()
        
        return {
            "total_trades": stats.total_trades or 0,
            "winning_trades": stats.winning_trades or 0,
            "win_rate": (stats.winning_trades / stats.total_trades * 100) if stats.total_trades > 0 else 0,
            "total_pnl": float(stats.total_pnl or 0),
            "avg_pnl": float(stats.avg_pnl or 0),
            "best_trade": float(stats.best_trade or 0),
            "worst_trade": float(stats.worst_trade or 0)
        }
    
    async def get_market_overview(self, symbols: List[str]) -> dict:
        """الحصول على نظرة عامة على السوق"""
        # استعلام محسن للبيانات السوقية
        overview = {}
        
        for symbol in symbols:
            recent_data = self.read_db.execute("""
                SELECT 
                    symbol,
                    AVG(price) as avg_price,
                    COUNT(*) as trade_count,
                    SUM(qty) as total_volume
                FROM trades 
                WHERE symbol = :symbol 
                AND created_at >= NOW() - INTERVAL '24 hours'
                GROUP BY symbol
            """, {"symbol": symbol}).fetchone()
            
            if recent_data:
                overview[symbol] = {
                    "avg_price": float(recent_data.avg_price),
                    "trade_count": recent_data.trade_count,
                    "total_volume": float(recent_data.total_volume)
                }
        
        return overview
```

## 4. Circuit Breaker Pattern

### حماية من فشل الخدمات الخارجية
```python
import asyncio
from enum import Enum
from datetime import datetime, timedelta
from typing import Callable, Any

class CircuitState(Enum):
    CLOSED = "closed"      # الدائرة مغلقة - العمليات تعمل بشكل طبيعي
    OPEN = "open"          # الدائرة مفتوحة - العمليات متوقفة
    HALF_OPEN = "half_open" # الدائرة نصف مفتوحة - اختبار العودة للعمل

class CircuitBreaker:
    def __init__(
        self,
        failure_threshold: int = 5,
        recovery_timeout: int = 60,
        expected_exception: Exception = Exception
    ):
        self.failure_threshold = failure_threshold
        self.recovery_timeout = recovery_timeout
        self.expected_exception = expected_exception
        
        self.failure_count = 0
        self.last_failure_time = None
        self.state = CircuitState.CLOSED
    
    async def call(self, func: Callable, *args, **kwargs) -> Any:
        """تنفيذ دالة مع حماية Circuit Breaker"""
        if self.state == CircuitState.OPEN:
            if self._should_attempt_reset():
                self.state = CircuitState.HALF_OPEN
            else:
                raise Exception("Circuit breaker is OPEN")
        
        try:
            result = await func(*args, **kwargs)
            self._on_success()
            return result
        except self.expected_exception as e:
            self._on_failure()
            raise e
    
    def _should_attempt_reset(self) -> bool:
        """تحديد ما إذا كان يجب محاولة إعادة التعيين"""
        return (
            self.last_failure_time and
            datetime.now() - self.last_failure_time >= timedelta(seconds=self.recovery_timeout)
        )
    
    def _on_success(self):
        """معالجة النجاح"""
        self.failure_count = 0
        self.state = CircuitState.CLOSED
    
    def _on_failure(self):
        """معالجة الفشل"""
        self.failure_count += 1
        self.last_failure_time = datetime.now()
        
        if self.failure_count >= self.failure_threshold:
            self.state = CircuitState.OPEN

# استخدام Circuit Breaker مع Binance API
class ResilientBinanceService:
    def __init__(self):
        self.session = httpx.AsyncClient(timeout=30.0)
        self.circuit_breaker = CircuitBreaker(
            failure_threshold=3,
            recovery_timeout=30,
            expected_exception=httpx.HTTPError
        )
    
    async def get_price_with_circuit_breaker(self, symbol: str) -> float:
        """الحصول على السعر مع حماية Circuit Breaker"""
        try:
            return await self.circuit_breaker.call(
                self._fetch_price_from_binance, 
                symbol
            )
        except Exception as e:
            # في حالة فشل Binance، استخدم مصدر بديل
            return await self._get_price_from_fallback_source(symbol)
    
    async def _fetch_price_from_binance(self, symbol: str) -> float:
        """جلب السعر من Binance"""
        url = f"{BINANCE_BASE}/api/v3/ticker/price"
        response = await self.session.get(url, params={"symbol": symbol.upper()})
        response.raise_for_status()
        data = response.json()
        return float(data["price"])
    
    async def _get_price_from_fallback_source(self, symbol: str) -> float:
        """مصدر بديل للأسعار"""
        # يمكن استخدام مصادر أخرى مثل CoinGecko أو CoinMarketCap
        # أو استخدام آخر سعر محفوظ في الكاش
        cached_price = await self._get_cached_price(symbol)
        if cached_price:
            return cached_price
        
        # إذا لم يوجد سعر محفوظ، ارجع خطأ
        raise Exception(f"Unable to fetch price for {symbol} from any source")
```

## 5. Health Checks والمراقبة

### نظام مراقبة صحة الخدمات
```python
# health/health_checker.py
from fastapi import APIRouter
from typing import Dict, Any
import asyncio
import psutil
from datetime import datetime

router = APIRouter(prefix="/health", tags=["Health"])

class HealthChecker:
    def __init__(self, db_session, redis_client):
        self.db = db_session
        self.redis = redis_client
    
    async def check_database(self) -> Dict[str, Any]:
        """فحص صحة قاعدة البيانات"""
        try:
            start_time = datetime.now()
            result = self.db.execute("SELECT 1").fetchone()
            response_time = (datetime.now() - start_time).total_seconds()
            
            return {
                "status": "healthy" if result else "unhealthy",
                "response_time_ms": response_time * 1000,
                "details": "Database connection successful"
            }
        except Exception as e:
            return {
                "status": "unhealthy",
                "response_time_ms": None,
                "details": f"Database error: {str(e)}"
            }
    
    async def check_redis(self) -> Dict[str, Any]:
        """فحص صحة Redis"""
        try:
            start_time = datetime.now()
            await self.redis.ping()
            response_time = (datetime.now() - start_time).total_seconds()
            
            return {
                "status": "healthy",
                "response_time_ms": response_time * 1000,
                "details": "Redis connection successful"
            }
        except Exception as e:
            return {
                "status": "unhealthy",
                "response_time_ms": None,
                "details": f"Redis error: {str(e)}"
            }
    
    async def check_external_apis(self) -> Dict[str, Any]:
        """فحص صحة APIs الخارجية"""
        try:
            # فحص Binance API
            async with httpx.AsyncClient() as client:
                start_time = datetime.now()
                response = await client.get("https://api.binance.com/api/v3/ping")
                response_time = (datetime.now() - start_time).total_seconds()
                
                return {
                    "status": "healthy" if response.status_code == 200 else "unhealthy",
                    "response_time_ms": response_time * 1000,
                    "details": "Binance API accessible"
                }
        except Exception as e:
            return {
                "status": "unhealthy",
                "response_time_ms": None,
                "details": f"External API error: {str(e)}"
            }
    
    def check_system_resources(self) -> Dict[str, Any]:
        """فحص موارد النظام"""
        try:
            cpu_percent = psutil.cpu_percent(interval=1)
            memory = psutil.virtual_memory()
            disk = psutil.disk_usage('/')
            
            # تحديد الحالة بناءً على استخدام الموارد
            status = "healthy"
            if cpu_percent > 80 or memory.percent > 80 or disk.percent > 80:
                status = "warning"
            if cpu_percent > 95 or memory.percent > 95 or disk.percent > 95:
                status = "critical"
            
            return {
                "status": status,
                "cpu_percent": cpu_percent,
                "memory_percent": memory.percent,
                "disk_percent": disk.percent,
                "details": f"CPU: {cpu_percent}%, Memory: {memory.percent}%, Disk: {disk.percent}%"
            }
        except Exception as e:
            return {
                "status": "unhealthy",
                "details": f"System resource check error: {str(e)}"
            }

@router.get("/")
async def health_check():
    """فحص صحة عام"""
    checker = HealthChecker(db, redis)
    
    # تشغيل جميع الفحوصات بشكل متوازي
    database_health, redis_health, api_health = await asyncio.gather(
        checker.check_database(),
        checker.check_redis(),
        checker.check_external_apis(),
        return_exceptions=True
    )
    
    system_health = checker.check_system_resources()
    
    # تحديد الحالة العامة
    all_checks = [database_health, redis_health, api_health, system_health]
    overall_status = "healthy"
    
    for check in all_checks:
        if isinstance(check, dict) and check.get("status") == "unhealthy":
            overall_status = "unhealthy"
            break
        elif isinstance(check, dict) and check.get("status") == "warning":
            overall_status = "warning"
    
    return {
        "status": overall_status,
        "timestamp": datetime.now().isoformat(),
        "checks": {
            "database": database_health,
            "redis": redis_health,
            "external_apis": api_health,
            "system_resources": system_health
        }
    }

@router.get("/ready")
async def readiness_check():
    """فحص الجاهزية للخدمة"""
    checker = HealthChecker(db, redis)
    
    # فحص المكونات الأساسية فقط
    db_check = await checker.check_database()
    redis_check = await checker.check_redis()
    
    ready = (
        db_check.get("status") == "healthy" and 
        redis_check.get("status") == "healthy"
    )
    
    return {
        "ready": ready,
        "timestamp": datetime.now().isoformat()
    }

@router.get("/live")
async def liveness_check():
    """فحص أن الخدمة ما زالت تعمل"""
    return {
        "alive": True,
        "timestamp": datetime.now().isoformat()
    }
```
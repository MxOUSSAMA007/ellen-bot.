# تحسينات التعلم الآلي والتحليل الفني

## 1. نماذج تعلم آلي متقدمة

### LSTM للتنبؤ بالأسعار
```python
import tensorflow as tf
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import LSTM, Dense, Dropout
import numpy as np

class LSTMPredictor:
    def __init__(self, sequence_length=60, features=5):
        self.sequence_length = sequence_length
        self.features = features
        self.model = None
        self.scaler = StandardScaler()
    
    def build_model(self):
        """بناء نموذج LSTM"""
        model = Sequential([
            LSTM(50, return_sequences=True, input_shape=(self.sequence_length, self.features)),
            Dropout(0.2),
            LSTM(50, return_sequences=True),
            Dropout(0.2),
            LSTM(50),
            Dropout(0.2),
            Dense(25),
            Dense(1, activation='sigmoid')  # احتمالية الارتفاع
        ])
        
        model.compile(
            optimizer='adam',
            loss='binary_crossentropy',
            metrics=['accuracy', 'precision', 'recall']
        )
        
        self.model = model
        return model
    
    def prepare_sequences(self, data: pd.DataFrame):
        """تحضير البيانات للـ LSTM"""
        features = ['close', 'volume', 'rsi', 'macd', 'bollinger_position']
        
        # تطبيع البيانات
        scaled_data = self.scaler.fit_transform(data[features])
        
        X, y = [], []
        for i in range(self.sequence_length, len(scaled_data)):
            X.append(scaled_data[i-self.sequence_length:i])
            # الهدف: هل سيرتفع السعر في الـ 3 فترات القادمة؟
            future_return = (data['close'].iloc[i+3] - data['close'].iloc[i]) / data['close'].iloc[i]
            y.append(1 if future_return > 0.01 else 0)  # ارتفاع أكثر من 1%
        
        return np.array(X), np.array(y)
    
    def train(self, data: pd.DataFrame, epochs=100, batch_size=32):
        """تدريب النموذج"""
        X, y = self.prepare_sequences(data)
        
        # تقسيم البيانات
        split_idx = int(0.8 * len(X))
        X_train, X_test = X[:split_idx], X[split_idx:]
        y_train, y_test = y[:split_idx], y[split_idx:]
        
        # تدريب النموذج
        history = self.model.fit(
            X_train, y_train,
            epochs=epochs,
            batch_size=batch_size,
            validation_data=(X_test, y_test),
            verbose=1
        )
        
        return history
    
    def predict(self, recent_data: pd.DataFrame) -> float:
        """التنبؤ بالاتجاه"""
        if len(recent_data) < self.sequence_length:
            return 0.5  # غير متأكد
        
        features = ['close', 'volume', 'rsi', 'macd', 'bollinger_position']
        scaled_data = self.scaler.transform(recent_data[features].tail(self.sequence_length))
        
        X = scaled_data.reshape(1, self.sequence_length, self.features)
        prediction = self.model.predict(X)[0][0]
        
        return float(prediction)
```

### Ensemble Model للجمع بين النماذج
```python
from sklearn.ensemble import VotingClassifier
from sklearn.linear_model import LogisticRegression
from sklearn.svm import SVC
import xgboost as xgb

class EnsemblePredictor:
    def __init__(self):
        self.models = {
            'rf': RandomForestClassifier(n_estimators=100, random_state=42),
            'xgb': xgb.XGBClassifier(random_state=42),
            'svm': SVC(probability=True, random_state=42),
            'lr': LogisticRegression(random_state=42)
        }
        self.ensemble = None
        self.scaler = StandardScaler()
    
    def create_ensemble(self):
        """إنشاء نموذج ensemble"""
        estimators = [(name, model) for name, model in self.models.items()]
        self.ensemble = VotingClassifier(
            estimators=estimators,
            voting='soft'  # استخدام الاحتماليات
        )
        return self.ensemble
    
    def train_ensemble(self, X: np.ndarray, y: np.ndarray):
        """تدريب النموذج المجمع"""
        X_scaled = self.scaler.fit_transform(X)
        self.ensemble.fit(X_scaled, y)
        
        # تقييم كل نموذج منفرد
        for name, model in self.models.items():
            model.fit(X_scaled, y)
            score = model.score(X_scaled, y)
            print(f"{name} accuracy: {score:.3f}")
    
    def predict_with_confidence(self, X: np.ndarray):
        """التنبؤ مع مستوى الثقة"""
        X_scaled = self.scaler.transform(X)
        
        # احتماليات من النموذج المجمع
        ensemble_proba = self.ensemble.predict_proba(X_scaled)[0]
        
        # احتماليات من كل نموذج منفرد
        individual_probas = {}
        for name, model in self.models.items():
            individual_probas[name] = model.predict_proba(X_scaled)[0]
        
        # حساب مستوى الثقة (تشتت الآراء)
        predictions = [proba[1] for proba in individual_probas.values()]
        confidence = 1 - np.std(predictions)  # كلما قل التشتت، زادت الثقة
        
        return {
            'prediction': ensemble_proba[1],
            'confidence': confidence,
            'individual_predictions': individual_probas
        }
```

## 2. مؤشرات فنية متقدمة

### مؤشرات إضافية
```python
import pandas_ta as ta

class AdvancedTechnicalAnalysis:
    @staticmethod
    def calculate_advanced_indicators(df: pd.DataFrame) -> pd.DataFrame:
        """حساب مؤشرات فنية متقدمة"""
        df = df.copy()
        
        # مؤشرات الزخم
        df['stoch_k'] = ta.stoch(df['high'], df['low'], df['close'])['STOCHk_14_3_3']
        df['stoch_d'] = ta.stoch(df['high'], df['low'], df['close'])['STOCHd_14_3_3']
        df['williams_r'] = ta.willr(df['high'], df['low'], df['close'])
        df['cci'] = ta.cci(df['high'], df['low'], df['close'])
        
        # مؤشرات الاتجاه
        df['adx'] = ta.adx(df['high'], df['low'], df['close'])['ADX_14']
        df['aroon_up'] = ta.aroon(df['high'], df['low'])['AROONU_14']
        df['aroon_down'] = ta.aroon(df['high'], df['low'])['AROOND_14']
        
        # مؤشرات الحجم
        df['obv'] = ta.obv(df['close'], df['volume'])
        df['ad'] = ta.ad(df['high'], df['low'], df['close'], df['volume'])
        df['cmf'] = ta.cmf(df['high'], df['low'], df['close'], df['volume'])
        
        # مؤشرات التقلب
        df['atr'] = ta.atr(df['high'], df['low'], df['close'])
        df['keltner_upper'] = ta.kc(df['high'], df['low'], df['close'])['KCUe_20_2']
        df['keltner_lower'] = ta.kc(df['high'], df['low'], df['close'])['KCLe_20_2']
        
        # مؤشرات مخصصة
        df['price_position'] = (df['close'] - df['low'].rolling(20).min()) / (df['high'].rolling(20).max() - df['low'].rolling(20).min())
        df['volume_sma_ratio'] = df['volume'] / df['volume'].rolling(20).mean()
        
        return df
    
    @staticmethod
    def generate_advanced_signals(df: pd.DataFrame) -> dict:
        """توليد إشارات متقدمة"""
        latest = df.iloc[-1]
        signals = {}
        
        # إشارات الزخم
        if latest['stoch_k'] > 80 and latest['stoch_d'] > 80:
            signals['stoch'] = 'overbought'
        elif latest['stoch_k'] < 20 and latest['stoch_d'] < 20:
            signals['stoch'] = 'oversold'
        else:
            signals['stoch'] = 'neutral'
        
        # إشارات الاتجاه
        if latest['adx'] > 25:
            if latest['aroon_up'] > latest['aroon_down']:
                signals['trend_strength'] = 'strong_bullish'
            else:
                signals['trend_strength'] = 'strong_bearish'
        else:
            signals['trend_strength'] = 'weak'
        
        # إشارات الحجم
        if latest['cmf'] > 0.1:
            signals['volume_flow'] = 'bullish'
        elif latest['cmf'] < -0.1:
            signals['volume_flow'] = 'bearish'
        else:
            signals['volume_flow'] = 'neutral'
        
        # إشارة مجمعة
        bullish_signals = sum([
            signals['stoch'] == 'oversold',
            signals['trend_strength'] == 'strong_bullish',
            signals['volume_flow'] == 'bullish'
        ])
        
        bearish_signals = sum([
            signals['stoch'] == 'overbought',
            signals['trend_strength'] == 'strong_bearish',
            signals['volume_flow'] == 'bearish'
        ])
        
        if bullish_signals >= 2:
            signals['overall'] = 'bullish'
        elif bearish_signals >= 2:
            signals['overall'] = 'bearish'
        else:
            signals['overall'] = 'neutral'
        
        return signals
```

## 3. نظام Backtesting متقدم

### اختبار الاستراتيجيات
```python
import backtrader as bt
from datetime import datetime

class EllenStrategy(bt.Strategy):
    params = (
        ('rsi_period', 14),
        ('rsi_upper', 70),
        ('rsi_lower', 30),
        ('stop_loss', 0.02),
        ('take_profit', 0.04),
    )
    
    def __init__(self):
        self.rsi = bt.indicators.RSI(self.data.close, period=self.params.rsi_period)
        self.order = None
        self.entry_price = None
    
    def next(self):
        if self.order:
            return
        
        if not self.position:
            # إشارة شراء
            if self.rsi[0] < self.params.rsi_lower:
                self.order = self.buy()
                self.entry_price = self.data.close[0]
        else:
            # إشارة بيع أو وقف خسارة
            current_price = self.data.close[0]
            pnl_pct = (current_price - self.entry_price) / self.entry_price
            
            if (self.rsi[0] > self.params.rsi_upper or 
                pnl_pct <= -self.params.stop_loss or 
                pnl_pct >= self.params.take_profit):
                self.order = self.sell()

class BacktestEngine:
    def __init__(self):
        self.cerebro = bt.Cerebro()
        self.results = {}
    
    def run_backtest(self, data: pd.DataFrame, strategy_class, **strategy_params):
        """تشغيل اختبار خلفي للاستراتيجية"""
        # تحضير البيانات
        data_feed = bt.feeds.PandasData(dataname=data)
        self.cerebro.adddata(data_feed)
        
        # إضافة الاستراتيجية
        self.cerebro.addstrategy(strategy_class, **strategy_params)
        
        # إعدادات التداول
        self.cerebro.broker.setcash(10000.0)
        self.cerebro.broker.setcommission(commission=0.001)  # 0.1% عمولة
        
        # إضافة محللات الأداء
        self.cerebro.addanalyzer(bt.analyzers.SharpeRatio, _name='sharpe')
        self.cerebro.addanalyzer(bt.analyzers.DrawDown, _name='drawdown')
        self.cerebro.addanalyzer(bt.analyzers.Returns, _name='returns')
        self.cerebro.addanalyzer(bt.analyzers.TradeAnalyzer, _name='trades')
        
        # تشغيل الاختبار
        results = self.cerebro.run()
        
        # استخراج النتائج
        strategy_result = results[0]
        
        self.results = {
            'final_value': self.cerebro.broker.getvalue(),
            'total_return': (self.cerebro.broker.getvalue() - 10000) / 10000,
            'sharpe_ratio': strategy_result.analyzers.sharpe.get_analysis().get('sharperatio', 0),
            'max_drawdown': strategy_result.analyzers.drawdown.get_analysis()['max']['drawdown'],
            'total_trades': strategy_result.analyzers.trades.get_analysis()['total']['total'],
            'win_rate': strategy_result.analyzers.trades.get_analysis()['won']['total'] / 
                       strategy_result.analyzers.trades.get_analysis()['total']['total'] if 
                       strategy_result.analyzers.trades.get_analysis()['total']['total'] > 0 else 0
        }
        
        return self.results
    
    def optimize_strategy(self, data: pd.DataFrame, strategy_class, param_ranges: dict):
        """تحسين معاملات الاستراتيجية"""
        best_result = None
        best_params = None
        best_sharpe = -999
        
        # توليد جميع التركيبات الممكنة للمعاملات
        import itertools
        
        param_names = list(param_ranges.keys())
        param_values = list(param_ranges.values())
        
        for combination in itertools.product(*param_values):
            params = dict(zip(param_names, combination))
            
            try:
                result = self.run_backtest(data, strategy_class, **params)
                
                if result['sharpe_ratio'] > best_sharpe:
                    best_sharpe = result['sharpe_ratio']
                    best_result = result
                    best_params = params
                    
            except Exception as e:
                print(f"Error with params {params}: {e}")
                continue
        
        return {
            'best_params': best_params,
            'best_result': best_result,
            'best_sharpe': best_sharpe
        }
```

## 4. نظام تقييم النماذج

### مراقبة أداء النماذج
```python
class ModelPerformanceMonitor:
    def __init__(self, db_session):
        self.db = db_session
        self.metrics_history = []
    
    def evaluate_model_performance(self, model, test_data: pd.DataFrame, predictions: np.ndarray):
        """تقييم أداء النموذج"""
        from sklearn.metrics import accuracy_score, precision_score, recall_score, f1_score, roc_auc_score
        
        # الحصول على النتائج الفعلية
        actual_results = self.get_actual_results(test_data)
        
        if len(actual_results) != len(predictions):
            return None
        
        metrics = {
            'accuracy': accuracy_score(actual_results, predictions > 0.5),
            'precision': precision_score(actual_results, predictions > 0.5),
            'recall': recall_score(actual_results, predictions > 0.5),
            'f1_score': f1_score(actual_results, predictions > 0.5),
            'auc_roc': roc_auc_score(actual_results, predictions),
            'timestamp': datetime.utcnow()
        }
        
        self.metrics_history.append(metrics)
        return metrics
    
    def get_actual_results(self, test_data: pd.DataFrame) -> list:
        """الحصول على النتائج الفعلية للمقارنة"""
        # هذه الدالة تحتاج لتطبيق حسب منطق العمل
        # مثال: مقارنة التنبؤات مع الحركة الفعلية للأسعار
        actual_results = []
        
        for i in range(len(test_data) - 3):
            current_price = test_data.iloc[i]['close']
            future_price = test_data.iloc[i + 3]['close']
            actual_return = (future_price - current_price) / current_price
            actual_results.append(1 if actual_return > 0.01 else 0)
        
        return actual_results
    
    def detect_model_drift(self, recent_performance: dict, historical_avg: dict, threshold: float = 0.1):
        """اكتشاف تدهور أداء النموذج"""
        drift_detected = False
        drift_metrics = []
        
        for metric in ['accuracy', 'precision', 'recall', 'f1_score']:
            if metric in recent_performance and metric in historical_avg:
                performance_drop = historical_avg[metric] - recent_performance[metric]
                if performance_drop > threshold:
                    drift_detected = True
                    drift_metrics.append(metric)
        
        return {
            'drift_detected': drift_detected,
            'affected_metrics': drift_metrics,
            'recommendation': 'retrain_model' if drift_detected else 'continue_monitoring'
        }
    
    def generate_performance_report(self) -> dict:
        """توليد تقرير أداء شامل"""
        if not self.metrics_history:
            return {'error': 'No performance data available'}
        
        recent_metrics = self.metrics_history[-10:]  # آخر 10 تقييمات
        
        avg_metrics = {}
        for metric in ['accuracy', 'precision', 'recall', 'f1_score', 'auc_roc']:
            values = [m[metric] for m in recent_metrics if metric in m]
            avg_metrics[metric] = np.mean(values) if values else 0
        
        return {
            'average_performance': avg_metrics,
            'total_evaluations': len(self.metrics_history),
            'recent_evaluations': len(recent_metrics),
            'performance_trend': self.calculate_trend(),
            'last_updated': self.metrics_history[-1]['timestamp']
        }
    
    def calculate_trend(self) -> str:
        """حساب اتجاه الأداء"""
        if len(self.metrics_history) < 5:
            return 'insufficient_data'
        
        recent_accuracy = np.mean([m['accuracy'] for m in self.metrics_history[-5:]])
        older_accuracy = np.mean([m['accuracy'] for m in self.metrics_history[-10:-5]])
        
        if recent_accuracy > older_accuracy + 0.02:
            return 'improving'
        elif recent_accuracy < older_accuracy - 0.02:
            return 'declining'
        else:
            return 'stable'
```
# Autonomous Dynamic Multi-Agent Trading Network (ADMATN)

## Objective
A decentralized network of self-reinforcing AI agents that dynamically model market behaviors and adapt trading strategies in real-time through autonomous communication and collaboration.

## Strategy
Implement a multi-agent framework using neuroevolution for continuous learning, coupled with reinforcement learning for strategy adaptation. Agents will communicate via a decentralized network, sharing insights and evolving collectively without human intervention.

## Execution Output
SUMMARY: Designed and implemented the core architectural foundation for the Autonomous Dynamic Multi-Agent Trading Network (ADMATN). Created a modular, production-ready system with robust error handling, comprehensive logging, and Firebase-based state management. The system features a Master Orchestrator agent that dynamically coordinates specialized trading agents with adaptive strategy management, real-time communication via Firestore, and market data integration.

OUTPUT:

### FILE: requirements.txt
```
# Core Dependencies
python>=3.9
firebase-admin>=6.0.0
pandas>=2.0.0
numpy>=1.24.0
ccxt>=4.0.0
requests>=2.31.0
websockets>=11.0.0

# ML/Analytics
scikit-learn>=1.3.0
statsmodels>=0.14.0

# Utilities
python-dotenv>=1.0.0
structlog>=23.0.0
pydantic>=2.0.0
redis>=4.6.0

# Development
black>=23.0.0
mypy>=1.5.0
pytest>=7.4.0
```

### FILE: config.py
```python
"""
ADMATN Configuration Manager
Centralized configuration with environment-aware settings and validation
Architecture Choice: Pydantic for runtime type validation and environment separation
"""

import os
from typing import Dict, List, Optional
from enum import Enum
from dataclasses import dataclass
from pydantic import BaseSettings, Field, validator
import structlog

logger = structlog.get_logger(__name__)


class AgentType(str, Enum):
    """Agent classification for dynamic routing and specialization"""
    MASTER_ORCHESTRATOR = "master_orchestrator"
    MARKET_ANALYST = "market_analyst"
    EXECUTION_AGENT = "execution_agent"
    RISK_MANAGER = "risk_manager"
    STRATEGY_ADAPTOR = "strategy_adaptor"
    SENTIMENT_ANALYZER = "sentiment_analyzer"


class ExchangeType(str, Enum):
    """Supported exchange enumeration for type safety"""
    BINANCE = "binance"
    COINBASE = "coinbase"
    KRAKEN = "kraken"


@dataclass
class AgentConfig:
    """Individual agent runtime configuration"""
    agent_id: str
    agent_type: AgentType
    max_parallel_tasks: int = 5
    heartbeat_interval_sec: int = 30
    retry_attempts: int = 3
    memory_window_hours: int = 24


class SystemConfig(BaseSettings):
    """
    Main system configuration with environment variable fallbacks
    Validates all critical parameters before runtime
    """
    
    # Firebase Configuration
    firebase_project_id: str = Field(..., env="FIREBASE_PROJECT_ID")
    firebase_credentials_path: str = Field("./credentials/firebase_key.json", env="FIREBASE_CREDENTIALS_PATH")
    
    # Agent Network
    max_concurrent_agents: int = Field(50, env="MAX_CONCURRENT_AGENTS")
    agent_healthcheck_timeout_sec: int = Field(60, env="AGENT_HEALTHCHECK_TIMEOUT")
    communication_timeout_ms: int = Field(5000, env="COMMUNICATION_TIMEOUT_MS")
    
    # Trading Parameters
    supported_exchanges: List[ExchangeType] = Field([ExchangeType.BINANCE], env="SUPPORTED_EXCHANGES")
    default_timeframe: str = Field("1h", env="DEFAULT_TIMEFRAME")
    max_position_size_usd: float = Field(10000.0, env="MAX_POSITION_SIZE_USD")
    max_drawdown_percent: float = Field(15.0, env="MAX_DRAWDOWN_PERCENT")
    
    # Risk Management
    risk_free_rate: float = Field(0.02, env="RISK_FREE_RATE")
    var_confidence_level: float = Field(0.95, env="VAR_CONFIDENCE_LEVEL")
    max_correlation_threshold: float = Field(0.7, env="MAX_CORRELATION_THRESHOLD")
    
    # Firebase Collections
    firebase_collections: Dict[str, str] = Field(
        default_factory=lambda: {
            "agent_state": "admatn_agent_state",
            "market_data": "admatn_market_data",
            "trading_signals": "admatn_trading_signals",
            "risk_metrics": "admatn_risk_metrics",
            "communication": "admatn_communication",
            "strategy_logs": "admatn_strategy_logs"
        }
    )
    
    # Logging
    log_level: str = Field("INFO", env="LOG_LEVEL")
    enable_structured_logging: bool = Field(True, env="ENABLE_STRUCTURED_LOGGING")
    
    class Config:
        env_file = ".env"
        env_file_encoding = "utf-8"
        case_sensitive = False
    
    @validator("firebase_credentials_path")
    def validate_firebase_credentials(cls, v: str) -> str:
        """Validate Firebase credentials file exists"""
        if not os.path.exists(v):
            logger.error("firebase_credentials_missing", path=v)
            raise FileNotFoundError(f"Firebase credentials not found at {v}")
        
        # Validate JSON structure
        try:
            import json
            with open(v, 'r') as f:
                json.load(f)
        except json.JSONDecodeError as e:
            logger.error("firebase_credentials_invalid", error=str(e))
            raise ValueError(f"Invalid JSON in Firebase credentials: {e}")
        
        return v
    
    @validator("max_concurrent_agents")
    def validate_max_agents(cls, v: int) -> int:
        """Ensure reasonable agent limits"""
        if v < 1 or v > 1000:
            raise ValueError("max_concurrent_agents must be between 1 and 1000")
        return v
    
    @validator("max_position_size_usd")
    def validate_position_size(cls, v: float) -> float:
        """Ensure position size is positive and reasonable"""
        if v <= 0 or v > 1000000:
            raise ValueError("max_position_size_usd must be between 0 and 1,000,000")
        return v


def load_config() -> SystemConfig:
    """
    Initialize and validate system configuration
    Includes fallback to environment variables for containerized deployment
    """
    try:
        config = SystemConfig()
        logger.info("configuration_loaded", 
                   project_id=config.firebase_project_id[:8] + "..." if config.firebase_project_id else None,
                   max_agents=config.max_concurrent_agents)
        return config
    except Exception as e:
        logger.critical("configuration_failed", error=str(e))
        # Attempt to load minimal config from environment as fallback
        os.environ.setdefault("LOG_LEVEL", "ERROR")
        return SystemConfig(_env_file=None)


# Global configuration instance
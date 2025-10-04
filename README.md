# � MetaTrader 5 API Bridge - Corretora Clear

**API de transição de dados** entre MetaTrader 5 da **Corretora Clear** e outros sistemas externos. Permite acesso programático aos dados de mercado e informações de conta através de uma interface REST moderna.

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![FastAPI](https://img.shields.io/badge/FastAPI-0.100+-green.svg)
![MetaTrader5](https://img.shields.io/badge/MetaTrader5-Clear-orange.svg)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)

## 📋 Índice

- [📖 O que é este projeto](#-o-que-é-este-projeto)
- [🏗️ Arquitetura](#️-arquitetura)  
- [⚡ Quick Start](#-quick-start)
- [🖥️ Parte 1: Servidor (API Bridge)](#️-parte-1-servidor-api-bridge)
- [💻 Parte 2: Cliente (Consumer)](#-parte-2-cliente-consumer)
- [🔧 Configurações](#-configurações)
- [📊 Exemplos de Uso dos Dados Clear](#-exemplos-de-uso-dos-dados-clear)
- [⚠️ Limitações e Casos de Uso](#️-limitações-e-casos-de-uso)
- [🛡️ Segurança](#️-segurança)
- [🐛 Troubleshooting](#-troubleshooting)

---

## 📖 O que é este projeto

Este **NÃO é um sistema completo de trading**. É uma **API de ponte** que permite:

### 🎯 **Funcionalidade Principal**
- 🌉 **Bridge de Dados**: Conecta MT5 da Clear com outros sistemas
- 📊 **Exposição de Dados**: Disponibiliza dados de mercado via REST API
- 🔌 **Integração Externa**: Permite que outros sistemas consumam dados MT5
- � **Dados em Tempo Real**: Cotações, símbolos e informações de conta
- 🔄 **Formato Padronizado**: JSON estruturado para fácil consumo

### ❌ **O que NÃO faz**
- ❌ Não é um sistema de trading completo
- ❌ Não executa estratégias automatizadas
- ❌ Não gerencia portfólios
- ❌ Não é um robô de investimentos

### ✅ **O que FAZ**
- ✅ Conecta com MetaTrader 5 da Corretora Clear
- ✅ Expõe dados de mercado via API REST
- ✅ Fornece informações de símbolos disponíveis
- ✅ Disponibiliza cotações históricas e atuais
- ✅ Permite consulta de informações da conta
- ✅ Facilita integração com sistemas externos

### 🛠️ **Tecnologias**
- **API Server**: FastAPI + MetaTrader5 (Clear)
- **Client Library**: Python com aiohttp
- **Arquitetura**: Clean Architecture + SOLID
- **Autenticação**: API Keys + BasicAuth (docs)
- **Documentação**: Swagger UI + ReDoc automático

---

## 🏗️ Arquitetura

```
MT5 API Bridge (Corretora Clear)
├── 🖥️  API SERVER               ← Ponte de dados MT5→REST
│   ├── Clear MT5 Connection     ← Conexão com MT5 da Clear
│   ├── Data Endpoints           ← Cotações, símbolos, conta
│   ├── JSON Standardization     ← Padronização de dados
│   └── REST API Interface       ← HTTP/JSON para sistemas externos
│
├── 🔌 EXTERNAL SYSTEMS          ← Seus sistemas que consomem dados
│   ├── Trading Bots            ← Robôs que usam os dados
│   ├── Analytics Platforms     ← Sistemas de análise
│   ├── Portfolio Managers      ← Gerenciadores de carteira
│   └── Custom Applications     ← Suas aplicações customizadas
│
└── 💻 PYTHON CLIENT LIBRARY     ← Biblioteca para facilitar consumo
    ├── Async/Sync Interface     ← Suporte a diferentes paradigmas
    ├── Clean Architecture       ← Código organizado e testável
    └── Error Handling           ← Tratamento robusto de falhas
```

---

## ⚡ Quick Start

### 🚀 **Configuração Rápida (5 minutos)**

```bash
# 1️⃣ Configure credenciais da Clear no servidor
cd server
# Edite o .env com suas credenciais da Clear

# 2️⃣ Inicie a ponte de dados (PRIMEIRO)
./start.bat                    # Windows - Inicia automaticamente
# OU
python app.py                  # Execução direta

# 3️⃣ Teste a conexão de dados
cd ../client
pip install -r requirements.txt
python examples/exemplo_basico.py
```

**🎉 Pronto!** API Bridge funcionando na porta 8000, dados MT5 da Clear disponíveis via REST!

---

## 🖥️ Parte 1: Servidor (API Bridge)

O servidor é a **ponte de dados** - conecta com MetaTrader 5 da Clear e expõe dados via REST API.

### 📂 Estrutura do Servidor

```
server/
├── app.py                 # 🎯 Arquivo principal (tudo integrado)
├── start.bat             # 🚀 Script de inicialização automática
├── requirements.txt      # 📦 Dependências do servidor
├── .env                  # 🔐 Suas credenciais (não committar)
├── .env.example          # 📋 Template de configuração
└── examples/             # 📚 Exemplos de uso da API
```

### 🚀 **1. Instalação e Configuração**

#### **Método 1: Automático (Recomendado)**
```bash
cd server
./start.bat
```

#### **Método 2: Manual**
```bash
cd server

# Criar ambiente virtual
python -m venv venv
venv\Scripts\activate      # Windows
# source venv/bin/activate  # Linux/Mac

# Instalar dependências  
pip install -r requirements.txt

# Configurar credenciais
cp .env.example .env
# Editar .env com suas credenciais MT5
```

### ⚙️ **2. Configuração do .env**

```bash
# =============================================================================
# MetaTrader 5 Credentials (OBRIGATÓRIO)
# =============================================================================
USERCLEAR=1001585107                    # Seu login MT5
PASSCLEAR=sua_senha_mt5                 # Sua senha MT5
MT5_SERVER=ClearInvestimentos-CLEAR     # Servidor da corretora

# =============================================================================
# API Security (Autenticação dupla)
# =============================================================================
# BasicAuth para documentação (/docs)
DOCS_USERNAME=homelab                   # Usuário para acessar docs
DOCS_PASSWORD=homelab123                # Senha para acessar docs

# API Keys para endpoints (separadas por vírgula)
API_KEYS=cb9c4299c9ac5437d74c22fad0314cc16e3615c4c802855fdc1287eb69dd57b4

# =============================================================================
# Server Configuration
# =============================================================================
HOST=0.0.0.0                          # IP do servidor
PORT=8000                              # Porta do servidor
LOG_LEVEL=info                         # Nível de log
```

### 🚀 **3. Executar o Servidor**

```bash
cd server

# Opção 1: Script automático
./start.bat

# Opção 2: Direto com Python
python app.py

# Opção 3: Com uvicorn  
uvicorn app:app --host 0.0.0.0 --port 8000 --reload
```

### 📊 **4. Verificar se Funcionou**

```bash
# ✅ Verificar se a ponte está funcionando
curl http://localhost:8000/health        # Status da conexão MT5
curl http://localhost:8000/              # Info da API Bridge

# 📚 Acessar documentação dos dados disponíveis
# http://localhost:8000/docs
# Usuário: homelab
# Senha: homelab123
```

### 🔍 **5. Logs do Servidor**

```
✅ MetaTrader5 disponível
🚀 Iniciando MT5 API Bridge...
✅ MT5 inicializado com sucesso  
✅ Login Clear realizado: 1001585107
📊 Conta Clear: SEU NOME
💰 Saldo: 10000.00
🔢 Alavancagem: 100x
🌟 Ponte de dados MT5→REST ativa!
INFO:     Uvicorn running on http://0.0.0.0:8000
```

### 📚 **6. Acessos do Servidor**

| Recurso | URL | Autenticação |
|---------|-----|--------------|
| **API Info** | `http://localhost:8000/` | ❌ Pública |
| **Health Check** | `http://localhost:8000/health` | ❌ Pública |
| **Documentação** | `http://localhost:8000/docs` | ✅ BasicAuth (homelab/homelab123) |
| **API Endpoints** | `http://localhost:8000/GetSymbols/` | ✅ API Key (AcessKey header) |

---

## 💻 Parte 2: Cliente (Consumer)

O cliente Python permite que **seus sistemas** consumam os dados do MT5 da Clear através da API Bridge.

### 📂 Para que serve o Cliente

O cliente Python facilita o consumo dos dados MT5 da Clear pelos seus sistemas:

```
Seus Sistemas                MT5 Client Library        API Bridge Server
├── Trading Bot      ────────┤                   ├─────────► MT5 Clear
├── Analytics        ────────┤   HTTP Client     ├─────────► Dados Mercado  
├── Portfolio Mgr    ────────┤   + Retry Logic   ├─────────► Info Símbolos
└── Custom App       ────────┤   + Type Safety   ├─────────► Cotações
```

### 📦 **Estrutura do Cliente**

```
client/
├── mt5_client/              # 📦 Biblioteca de consumo
│   ├── domain/             # 🎯 Modelos de dados MT5
│   ├── application/        # 📋 Lógica de consumo da API
│   ├── infrastructure/     # 🔧 HTTP client + configuração
│   └── presentation/       # 🖥️ Interface pública simples
├── examples/               # 📚 Exemplos de integração
└── requirements.txt        # 📦 Dependências mínimas
```

### 🚀 **1. Instalação do Cliente**

```bash
cd client

# Instalar dependências
pip install -r requirements.txt

# Opção: Instalar como pacote editável
pip install -e .
```

### ⚙️ **2. Configuração do Cliente**

#### **Método 1: Via código**
```python
from mt5_client import MT5TradingClient

client = MT5TradingClient(
    api_url="http://localhost:8000",  # URL do servidor
    api_key="cb9c4299c9ac5437d74c22fad0314cc16e3615c4c802855fdc1287eb69dd57b4",
    timeout=30
)
```

#### **Método 2: Via .env (cliente)**
```bash
# Criar .env no diretório client/
echo "MT5_API_URL=http://localhost:8000" > .env
echo "MT5_API_KEY=cb9c4299c9ac5437d74c22fad0314cc16e3615c4c802855fdc1287eb69dd57b4" >> .env
```

### 🚀 **3. Executar o Cliente**

#### **Exemplo Básico**
```bash
cd client
python examples/exemplo_basico.py
```

#### **Exemplo com Análise**
```bash
python examples/exemplo_analise_mercado.py
```

#### **Menu Interativo**
```bash
python examples/executar_exemplos.py
```

### 💡 **4. Uso Programático**

#### **Interface Assíncrona (Recomendada)**
```python
import asyncio
from mt5_client import MT5TradingClient

async def seu_sistema_trading():
    # Conectar com a ponte MT5 da Clear
    client = MT5TradingClient(
        api_url="http://servidor-mt5-clear:8000",
        api_key="sua-api-key-aqui"
    )
    
    async with client:
        # Verificar se a ponte está ativa
        health = await client.check_health()
        print(f"Bridge Status: {health.status}")
        
        # Obter símbolos disponíveis na Clear
        symbols = await client.get_symbols()
        print(f"Símbolos Clear: {len(symbols)}")
        
        # Consumir dados de mercado para seu sistema
        petr4_data = await client.get_market_data("PETR4")
        print(f"PETR4 (Clear): {petr4_data.current_price}")

# Integrar em seu sistema
asyncio.run(seu_sistema_trading())
```

#### **Interface Síncrona (Simples)**
```python
from mt5_client import SimpleMT5Client, create_simple_client

# Para sistemas síncronos simples
client = SimpleMT5Client("http://servidor-clear:8000")
symbols = client.get_symbols()
print(f"Símbolos Clear: {len(symbols)}")

# Configuração automática via .env
with create_simple_client() as client:
    health = client.check_health()
    print(f"Clear Bridge Status: {health.status}")
```

### 📊 **5. Casos de Uso Completos**

#### **Trading Completo**
```python
async def exemplo_trading_completo():
    client = MT5TradingClient(api_url="http://localhost:8000")
    
    async with client:
        # 1. Verificar saúde
        health = await client.check_health()
        if not health.mt5_connected:
            print("❌ MT5 não conectado!")
            return
            
        # 2. Análise de mercado
        symbols = ["EURUSD", "GBPUSD", "USDJPY"]
        analysis = await client.analyze_multiple_markets(symbols)
        
        for symbol_data in analysis:
            print(f"{symbol_data.symbol}: {symbol_data.trend_analysis}")
            
        # 3. Obter dados históricos
        eurusd_history = await client.get_tickers(
            symbol="EURUSD",
            date_from="2024-01-01 00:00:00",
            date_to="2024-01-31 23:59:59", 
            timeframe=1  # M1
        )
        
        print(f"Histórico EURUSD: {len(eurusd_history)} barras")
```

#### **Monitoramento em Tempo Real**
```python
async def monitorar_mercado():
    client = MT5TradingClient(api_url="http://localhost:8000")
    
    async with client:
        symbols = ["EURUSD", "GBPUSD", "USDJPY"]
        
        while True:
            # Obter variação percentual
            changes = await client.get_symbols_pct_change(symbols)
            
            for change in changes:
                status = "📈" if change.pct_change > 0 else "📉"
                print(f"{status} {change.symbol}: {change.pct_change:.4f}%")
            
            await asyncio.sleep(10)  # Atualizar a cada 10s
```

---

## 🔧 Configurações

### 🔐 **Segurança da Ponte de Dados**

#### **Servidor (Ponte MT5→REST)**
```bash
# .env para produção da ponte
USERCLEAR=sua_conta_clear
PASSCLEAR=sua_senha_clear
MT5_SERVER=ClearInvestimentos-CLEAR

# Proteger acesso à documentação
DOCS_USERNAME=admin_clear
DOCS_PASSWORD=senha_forte_docs_123!

# Controlar acesso aos dados
API_KEYS=chave-sistema-1,chave-sistema-2,chave-backup

# Configurações SSL para dados sensíveis
FORCE_HTTPS=true
SECURE_COOKIES=true
```

#### **Cliente (Seus Sistemas)**
```python
# Conexão segura com a ponte Clear
client = MT5TradingClient(
    api_url="https://servidor-clear-bridge:8443",
    api_key="chave-do-seu-sistema-aqui",
    timeout=60,  # Timeout adequado para dados financeiros
    max_retries=5,  # Retry para garantir recepção dos dados
    ssl_verify=True  # Verificar certificados para dados sensíveis
)
```

### ⚡ **Performance da Ponte**

#### **Configurações do Servidor Bridge**
```bash
# Otimização para alta frequência de dados
LOG_LEVEL=warning  # Reduzir overhead de logs
HOST=0.0.0.0
PORT=8000

# Produção com múltiplos workers (para muitos consumidores)
gunicorn app:app -w 4 -k uvicorn.workers.UvicornWorker --bind 0.0.0.0:8000
```

#### **Configurações dos Sistemas Consumidores**
```python
# Cliente otimizado para alta frequência de dados
client = MT5TradingClient(
    api_url="http://servidor-clear:8000",
    connection_pool_size=20,  # Para muitas requisições concorrentes
    timeout=30,  # Balance entre responsividade e estabilidade
    max_retries=3  # Retry rápido para dados em tempo real
client = MT5TradingClient(
    api_url="http://localhost:8000",
    timeout=10,          # Timeout menor
    max_retries=3,       # Menos tentativas
    connection_pool=20,  # Pool de conexões
    log_level="WARNING"  # Menos logs
)
```

### 🌐 **Rede e Deploy**

#### **Docker (Servidor)**
```dockerfile
# Dockerfile para o servidor
FROM python:3.11-slim

WORKDIR /app
COPY server/ .

RUN pip install -r requirements.txt

EXPOSE 8000
CMD ["python", "app.py"]
```

#### **Docker Compose**
```yaml
# docker-compose.yml
version: '3.8'
services:
  mt5-api:
    build: ./server
    ports:
      - "8000:8000"
    environment:
      - USERCLEAR=${USERCLEAR}
      - PASSCLEAR=${PASSCLEAR}
    volumes:
      - ./server/.env:/app/.env
```

---

## 📊 Exemplos de Uso dos Dados Clear

### 🎯 **Como Seus Sistemas Podem Consumir os Dados**

#### **1. Sistema de Análise que Consome Dados Clear**
```python
# sistema_analise_clear.py
import asyncio
from mt5_client import MT5TradingClient

class AnalisadorClear:
    def __init__(self):
        # Conectar com a ponte de dados Clear
        self.client = MT5TradingClient("http://servidor-clear-bridge:8000")
    
    async def analisar_acoes_brasileiras(self):
        async with self.client:
            while True:
                # Consumir dados das ações Clear
                petr4 = await self.client.get_market_data("PETR4")
                vale3 = await self.client.get_market_data("VALE3")
                itub4 = await self.client.get_market_data("ITUB4")
                
                # Seu algoritmo de análise
                if petr4.current_price > petr4.moving_average:
                    print("📈 PETR4: Acima da média móvel")
                    # Enviar sinal para seu sistema de trading
                    self.enviar_sinal("PETR4", "COMPRA")
                
                await asyncio.sleep(300)  # Análise a cada 5min
    
    def enviar_sinal(self, symbol, action):
        """Integrar com seu sistema de execução"""
        print(f"🤖 Sinal gerado: {action} {symbol}")

# Integrar em seu sistema
analisador = AnalisadorClear()
asyncio.run(analisador.analisar_acoes_brasileiras())
```

#### **2. Dashboard Consumindo Dados Clear**
```python
# dashboard_clear.py  
import asyncio
from mt5_client import MT5TradingClient

async def dashboard_clear():
    # Conectar com ponte Clear
    client = MT5TradingClient("http://servidor-clear:8000")
    
    async with client:
        # Principais ações da Clear para monitorar
        symbols = ["PETR4", "VALE3", "ITUB4", "BBDC4", "ABEV3"]
        
        print("📊 DASHBOARD AÇÕES CLEAR")
        print("=" * 50)
        
        while True:
            # Limpar tela para atualização
            import os
            os.system('cls' if os.name == 'nt' else 'clear')
            
            # Header do dashboard
            from datetime import datetime
            print("📊 DASHBOARD AÇÕES CLEAR")
            print(f"🕒 {datetime.now().strftime('%H:%M:%S')}")
            print("=" * 50)
            
            # Consumir dados de cada ação da Clear
            for symbol in symbols:
                try:
                    data = await client.get_symbol_info(symbol)
                    print(f"📈 {symbol}: R$ {data.get('last_price', 'N/A')}")
                except Exception as e:
                    print(f"❌ {symbol}: Erro ao obter dados")
            
            await asyncio.sleep(10)  # Atualizar a cada 10s

# Executar dashboard
asyncio.run(dashboard_clear())
```

#### **3. Sistema de Portfolio Usando Dados Clear**
```python
# portfolio_clear.py
from mt5_client import MT5TradingClient
import asyncio

class PortfolioManagerClear:
    def __init__(self):
        self.client = MT5TradingClient("http://servidor-clear:8000")
        self.portfolio = ["PETR4", "VALE3", "ITUB4", "BBDC4"]
        
    async def monitorar_portfolio(self):
        """Monitora carteira usando dados da Clear"""
        async with self.client:
            while True:
                print("\n📊 PORTFOLIO CLEAR - Análise")
                total_value = 0
                
                for symbol in self.portfolio:
                    # Consumir dados atuais da Clear
                    info = await self.client.get_symbol_info(symbol)
                    price = info.get('bid', 0)
                    
                    # Simular quantidade em carteira
                    quantidade = 100  # 100 ações de cada
                    valor_posicao = price * quantidade
                    total_value += valor_posicao
                    
                    print(f"💰 {symbol}: R$ {price:.2f} | Posição: R$ {valor_posicao:.2f}")
                
                print(f"\n💎 Total Portfolio: R$ {total_value:.2f}")
                await asyncio.sleep(300)  # Atualizar a cada 5min

# Usar em seu sistema de gestão
portfolio = PortfolioManagerClear()
asyncio.run(portfolio.monitorar_portfolio())
            timeframe=16385  # H1
        )
        
        # Extrair preços de fechamento
        closes = np.array([t.close for t in tickers])
        
        # Calcular médias móveis
        sma_20 = np.convolve(closes, np.ones(20)/20, mode='valid')
        sma_50 = np.convolve(closes, np.ones(50)/50, mode='valid')
        
        # Verificar cruzamento
        if len(sma_20) > 0 and len(sma_50) > 0:
            if sma_20[-1] > sma_50[-1]:
                print("📈 SMA 20 acima da SMA 50 - Tendência de alta")
            else:
                print("📉 SMA 20 abaixo da SMA 50 - Tendência de baixa")

asyncio.run(analise_avancada())
```

---

## ⚠️ Limitações e Casos de Uso

### ✅ **Para que SERVE esta API**
- 🔄 **Ponte de Dados**: Conectar MT5 Clear com seus sistemas
- 📊 **Consulta de Mercado**: Obter cotações e dados de símbolos  
- 📈 **Feed de Dados**: Alimentar dashboards e análises
- 🤖 **Integração**: Conectar com bots e sistemas de terceiros
- 📱 **Apps Mobile**: Fornecer dados para aplicações móveis

### ❌ **Para que NÃO serve**
- ❌ **Sistema de Trading Completo**: Não faz gestão de ordens
- ❌ **Execução Automática**: Não executa trades automaticamente  
- ❌ **Gestão de Risco**: Não controla stop loss/take profit
- ❌ **Backtest**: Não executa backtests de estratégias
- ❌ **Conta Demo**: Funciona apenas com conta real Clear

### 🎯 **Casos de Uso Ideais**

| Cenário | Adequado | Razão |
|---------|----------|-------|
| **Alimentar Dashboard** | ✅ Excelente | Dados em tempo real via API |
| **Bot que Consome Dados** | ✅ Excelente | Interface REST padronizada |
| **Sistema de Análise** | ✅ Excelente | Dados estruturados JSON |
| **App Mobile de Cotações** | ✅ Excelente | API REST consumível |
| **Trading Automatizado** | ⚠️ Parcial | Apenas dados, não execução |
| **Sistema de Ordens** | ❌ Inadequado | API não executa ordens |

### 🔄 **Fluxo de Integração Típico**

```
1. Seus Sistemas      2. Esta API        3. MT5 Clear
   (Consomem dados)  ←  (Ponte de dados) ←  (Fonte dos dados)
   
   📱 App Mobile     ←   🌉 REST API    ←   🏦 Conta Clear
   🤖 Trading Bot   ←   📊 JSON Data   ←   📈 Cotações
   📊 Dashboard     ←   🔄 Real-time   ←   💰 Símbolos
```

---

## 🛡️ Segurança

### 🔐 **Sistema de Autenticação Dupla**

#### **1. BasicAuth para Documentação**
- **URL**: `/docs`, `/redoc`, `/openapi.json`
- **Credenciais**: Configuráveis via `.env`
- **Padrão**: `homelab` / `homelab123`
- **Uso**: Proteger documentação Swagger/ReDoc

#### **2. API Keys para Endpoints**  
- **Header**: `AcessKey` ou `Authorization`
- **Formato**: String longa criptografada
- **Configuração**: Via `.env` (múltiplas chaves suportadas)
- **Uso**: Proteger todos os endpoints da API

### 🛡️ **Práticas de Segurança**

```bash
# ✅ FAZER
- Alterar credenciais padrão antes do deploy
- Usar HTTPS em produção
- Rotacionar API keys periodicamente  
- Monitorar logs de acesso
- Implementar rate limiting

# ❌ NÃO FAZER
- Committar arquivo .env no git
- Usar credenciais padrão em produção
- Expor API sem autenticação
- Usar HTTP em produção
- Compartilhar API keys por e-mail
```

### 🔒 **Configuração Segura**

```bash
# .env para produção
DOCS_USERNAME=admin_$(date +%s)        # Username único
DOCS_PASSWORD=$(openssl rand -base64 32)  # Senha aleatória  
API_KEYS=$(openssl rand -hex 64),$(openssl rand -hex 64)  # Chaves aleatórias

# Configurações SSL
FORCE_HTTPS=true
SECURE_COOKIES=true
ENVIRONMENT=production

# Rate limiting
RATE_LIMIT_REQUESTS=100
RATE_LIMIT_WINDOW=60
```

---

## 🐛 Troubleshooting

### ❌ **Problemas Comuns**

#### **1. Servidor não inicia**
```bash
# Sintomas
❌ Erro: Python não está instalado
❌ ModuleNotFoundError: No module named 'MetaTrader5'
❌ Connection refused on port 8000

# Soluções
✅ Instalar Python 3.8+
✅ pip install -r requirements.txt
✅ Verificar se porta 8000 está livre
✅ Executar start.bat como administrador
```

#### **2. MT5 não conecta**
```bash  
# Sintomas
❌ Falha ao inicializar MT5
❌ Falha no login MT5
❌ MT5 não está conectado no servidor

# Soluções  
✅ Verificar se MT5 está instalado
✅ Confirmar credenciais no .env
✅ Testar login manual no MT5
✅ Verificar se servidor da corretora está online
```

#### **3. Cliente não conecta**
```bash
# Sintomas
❌ Connection timeout
❌ API key inválida
❌ 401 Unauthorized

# Soluções
✅ Verificar URL do servidor (http://ip:porta)
✅ Confirmar API key no cliente
✅ Testar health check: curl http://localhost:8000/health
✅ Verificar firewall/rede entre client e server
```

#### **4. Documentação não carrega**
```bash
# Sintomas
❌ 401 Unauthorized no /docs
❌ Prompt de login não aparece
❌ Credenciais não funcionam

# Soluções
✅ Usar credenciais: homelab / homelab123
✅ Limpar cache do browser
✅ Tentar modo incógnito
✅ Verificar DOCS_USERNAME e DOCS_PASSWORD no .env
```

### 🔧 **Diagnósticos**

#### **Verificar Servidor**
```bash
# Testar componentes
curl http://localhost:8000/health                    # API básica
curl http://localhost:8000/                          # Info geral

# Com autenticação
curl -H "AcessKey: sua-chave" http://localhost:8000/GetSymbols/

# Logs detalhados
python app.py --log-level debug
```

#### **Verificar Cliente**
```python
# Teste de conectividade
import asyncio
from mt5_client import MT5TradingClient

async def test():
    client = MT5TradingClient("http://localhost:8000")
    
    try:
        async with client:
            health = await client.check_health()
            print(f"✅ Conexão OK: {health.status}")
    except Exception as e:
        print(f"❌ Erro: {e}")

asyncio.run(test())
```

### 📞 **Suporte e Logs**

#### **Logs do Servidor**
```bash
# Localização dos logs
server/logs/app.log              # Logs da aplicação
server/logs/mt5.log              # Logs do MetaTrader5
server/logs/access.log           # Logs de acesso HTTP

# Visualizar logs em tempo real
tail -f server/logs/app.log
```

#### **Logs do Cliente**
```python
# Ativar debug no cliente
import logging
logging.basicConfig(level=logging.DEBUG)

client = MT5TradingClient(
    api_url="http://localhost:8000",
    log_level="DEBUG"  # Logs detalhados
)
```

#### **Contatos**
- 🐛 **Issues**: Reportar problemas técnicos
- 📚 **Documentação**: Consultar READMEs específicos
- 💡 **Melhorias**: Sugestões e feedback

---

## 📝 Resumo de Comandos

### 🖥️ **Servidor**
```bash
cd server
./start.bat                     # Iniciar servidor (automático)
python app.py                   # Iniciar servidor (manual)
curl http://localhost:8000/health  # Testar servidor
```

### 💻 **Cliente** 
```bash
cd client
pip install -r requirements.txt  # Instalar deps
python examples/exemplo_basico.py  # Testar cliente
python examples/executar_exemplos.py  # Menu interativo
```

### 🔧 **Configuração**
```bash
# Servidor
cp server/.env.example server/.env  # Configurar servidor
# Editar server/.env com suas credenciais

# Cliente (opcional)
echo "MT5_API_URL=http://localhost:8000" > client/.env
echo "MT5_API_KEY=sua-chave" >> client/.env
```

---

## 🎉 Conclusão

Este projeto oferece uma **solução completa de trading** com MetaTrader 5:

- ✅ **Servidor robusto** com autenticação dupla
- ✅ **Cliente flexível** com Clean Architecture  
- ✅ **Documentação completa** e exemplos práticos
- ✅ **Segurança em produção** e performance otimizada

**🚀 Comece agora:** Execute `server/start.bat` e `client/examples/exemplo_basico.py`

---

**📄 Licença:** MIT  
**🐍 Versão Python:** 3.8+  
**📊 MetaTrader:** 5.0+  
**⚡ FastAPI:** 0.100+  

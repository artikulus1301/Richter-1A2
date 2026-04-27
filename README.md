# RICHTER - RAG + LLM Telegram Bot

> Telegram-бот с пайплайном: SpaCy / Natasha → Neo4j → InternetAgent → Ollama Qwen 3:8B → Верификатор

## Архитектура

```
Запрос → SpaCy для английского и Natasha для русского (морфо-семантика) 
       → Neo4j (поиск по графу знаний)
       → InternetAgent (SearXNG + trafilatura)
       → Neo4j (сохранение концептов/связей)
       → Qwen 3:8B (генерация ответа)
       → Верификатор:
           • Энтропия Шеннона (z-score vs медиана)
           • MiniLM семантическая когерентность
           • Эвристики (неуверенность, физ. константы)
           • Биграммная перплексия
       → [Fallback: raw parse → Qwen reformat]
       → SpaCy → Neo4j обогащение
       → Telegram ответ
```

## Быстрый старт

### 1. Клонировать и настроить

```bash
cp .env.example .env
# Заполнить TELEGRAM_TOKEN (получить у @BotFather)
nano .env
```

### 2. Запустить

```bash
make up
```

Первый старт занимает ~5-10 минут (скачивает Qwen 3:8B ~5GB).

### 3. Проверить статус

```bash
make health
make logs
```

## Сервисы

| Сервис | Порт | Описание |
|--------|------|----------|
| Telegram Bot | — | Aiogram 3 polling |
| Neo4j Browser | 7474 | Веб-интерфейс графа |
| Ollama API | 11434 | REST API моделей |
| SearXNG | 8080 | Метапоисковик |

## Требования

- Docker + Docker Compose v2
- 8GB RAM минимум (16GB рекомендовано для Qwen 3:8B)
- GPU (опционально, ускоряет инференс в 10-20x)

### С GPU (NVIDIA)

Убедитесь что установлен `nvidia-container-toolkit`:

```bash
# Ubuntu
distribution=$(. /etc/os-release;echo $ID$VERSION_ID)
curl -s -L https://nvidia.github.io/libnvidia-container/gpgkey | sudo apt-key add -
curl -s -L https://nvidia.github.io/libnvidia-container/$distribution/libnvidia-container.list | \
  sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list
sudo apt-get update && sudo apt-get install -y nvidia-container-toolkit
sudo systemctl restart docker
```

### Без GPU (CPU only)

Удалить секцию `deploy.resources` из `docker-compose.yml` для сервиса `ollama`.

## Конфигурация верификатора

| Переменная | По умолчанию | Описание |
|------------|-------------|----------|
| `ENTROPY_Z_THRESHOLD` | 2.0 | Максимальное z-отклонение энтропии |
| `SEMANTIC_SIMILARITY_THRESHOLD` | 0.35 | Минимальная семантическая связность |
| `PERPLEXITY_THRESHOLD` | 500.0 | Максимальная перплексия |
| `VERIFIER_ENTROPY_WINDOW` | 50 | Размер окна истории |

## Команды бота

| Команда | Действие |
|---------|---------|
| `/start` | Приветствие |
| `/status` | Состояние Neo4j, Ollama |
| `/clear` | Сброс истории верификатора |

## Безопасность

> **Внимание:** никогда не коммитьте файл `.env` в репозиторий.  
> Перед первым запуском скопируйте `.env.example → .env` и подставьте **свой** `TELEGRAM_TOKEN`.

## Локальный запуск (Windows)

Если Docker Desktop доступен, можно запустить инфраструктуру в контейнерах, а бота — локально:

```powershell
.\run_local.ps1
```

Скрипт сам создаст `.env` из `.env.example`, поднимет `neo4j`, `ollama`, `searxng` и установит зависимости в `venv`.

## Структура проекта

```
rag_bot/
├── app/
│   ├── pipeline/
│   │   ├── spacy_analyzer.py   # Морфо-семантический анализ
│   │   ├── natasha_analyzer.py # Русский NLP (Natasha)
│   │   ├── ollama_client.py    # LLM клиент (streaming)
│   │   └── rag_pipeline.py     # Оркестратор
│   ├── graph/
│   │   └── neo4j_client.py     # Граф знаний
│   ├── agent/
│   │   └── internet_agent.py   # Поиск + извлечение текста
│   ├── verifier/
│   │   └── verifier.py         # Многосигнальная верификация
│   ├── bot.py                  # Aiogram 3 хэндлеры
│   └── main.py                 # Точка входа
├── config/
│   └── settings.py             # Pydantic-settings
├── docker/
│   └── searxng/
│       └── settings.yml
├── docker-compose.yml
├── Dockerfile
├── requirements.txt
├── Makefile
├── run_local.ps1               # Windows-скрипт локального запуска
├── .env.example
└── LICENSE
```

## Лицензия

[MIT](LICENSE)

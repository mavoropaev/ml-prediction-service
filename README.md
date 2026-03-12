# ML Prediction Service

Сервис для машинного обучения с REST API.

## Структура проекта
ml-prediction-service
│
├ model/ # Модели и скрипты обучения
├ api/ # FastAPI эндпоинты
├ schemas/ # Pydantic модели
├ preprocessing/ # Обработка данных
├ tests/ # Тесты
└ requirements.txt
## Установка

```bash
python -m venv venv
source venv/bin/activate  # для Linux/Mac
pip install -r requirements.txt
Запуск
# Обучить модель
python model/train.py

# Запустить API
uvicorn api.main:app --reload
API Endpoints
GET /health - проверка статуса

POST /predict - получение предсказания

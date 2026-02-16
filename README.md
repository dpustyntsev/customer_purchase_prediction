# Предсказание совершения покупки в ближайшее время

## Описание
Разработка решения для предсказания совершения покупки клиентом в ближайшее время. Заказчик - интернет-магазин.

## Используемая модель и результаты
- Модель: CatBoost
- Метрика ROC-AUC на валидационной выборке: 0.752
- Метрика ROC-AUC на тестовой выборке: 0.766

## Требования
- Python 3.9.21
- Все зависимости указаны в `requirements.txt`

## Установка

1. Клонируйте репозиторий:
```bash
git clone https://github.com/dpustyntsev/customer_purchase_prediction.git
cd purchases_prediction
```

2. Создайте и активируйте окружение Conda:

   Официальный сайт: `https://www.anaconda.com/products/distribution`
```bash
conda create -n practicum python=3.9.21
conda activate practicum
```

3. Установите зависимости:
```bash
pip install -r requirements.txt
```
# 1. Використовуємо офіційний Python образ
FROM python:3.10-slim

# 2. Встановлюємо робочу директорію всередині контейнера
WORKDIR /app

# 3. Копіюємо файли додатку в контейнер
COPY . .

# 4. Встановлюємо залежності
RUN pip install -r requirements.txt

# 5. Вказуємо команду для запуску Flask
CMD ["python", "app.py"]

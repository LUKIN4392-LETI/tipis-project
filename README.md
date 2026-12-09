# Проект: Выявление отказного состояния металлообрабатывающего станка по показаниям технологических датчиков
**Автор:** Лукин Владислав (Группа 4392)

## Описание
Проект посвящен бинарной классификации: предсказанию поломки станка (Machine failure) на основе датчиков температуры, скорости вращения и износа.

## Данные
Используется открытый датасет [AI4I 2020 Predictive Maintenance](https://archive.ics.uci.edu/dataset/601/ai4i+2020+predictive+maintenance+dataset). 
Входные признаки: температура воздуха, температура процесса, скорость вращения, крутящий момент, износ инструмента.

## Методы
Использован алгоритм Random Forest Classifier с балансировкой классов (`class_weight='balanced'`), так как целевая переменная несбалансирована (поломок ~3%). Сравнение проводилось с базовым прогнозом (всегда предсказывать "исправен").

## Запуск
1. Установите зависимости: `pip install -r requirements.txt`
2. Файл с данными `predictive_maintenance.csv` должен лежать в корневой папке.
3. Запустите Jupyter Notebook `project.ipynb` последовательно с начала до конца.

## Источники и материалы

*   **Данные:** Открытый набор данных AI4I 2020 Predictive Maintenance Dataset. 
    Ссылка: https://archive.ics.uci.edu/dataset/601/ai4i+2020+predictive+maintenance+dataset
*   **Научная статья (описание датасета):** S. Matzka. Explainable Artificial Intelligence for Predictive Maintenance Applications // 2020 Third International Conference on Artificial Intelligence for Industries (AI4I). IEEE, 2020.
*   **Инструменты:** Язык Python 3.12. Библиотеки: pandas, scikit-learn (модель Random Forest и метрики), matplotlib, seaborn (визуализация), joblib (сохранение модели).
*   **Код:** Написан самостоятельно в Google Colab; заимствованный код не использовался.
# Распознавание русского рукописного текста

## 1. Исследовательская работа

[trocr-model-comparison.ipynb](trocr-model-comparison.ipynb) — сравнение TrOCR RU и TrOCR Cyrillic. Цель работы — выяснить, какая модель лучше распознаёт русский рукописный текст. Обе модели получают одни и те же фрагменты строк. Результаты сравниваются по посимвольной ошибке (CER).

## 2. Ноутбук для проверки

[russian-handwriting-colab-interface.ipynb](russian-handwriting-colab-interface.ipynb) — форма для проверки на своём фото.

[Открыть форму в Google Colab](https://colab.research.google.com/github/V0v1k100/russian-handwriting/blob/main/russian-handwriting-colab-interface.ipynb)

1. Выберите **Среда выполнения → Выполнить всё**.
2. Под последней ячейкой нажмите **Загрузить фото**, выберите снимок страницы и нажмите **Распознать**.
3. Текст появится в поле результата, а ниже отобразится фото с рамками строк.

При первом запуске Colab загрузит веса TrOCR Cyrillic. На CPU распознавание страницы может занять несколько минут.

# Segmentation Experiments: SegNet vs UNet

[Файл google colab](https://colab.research.google.com/drive/1cch7SFEqMiCzLypeLjLMxqLCBXL98FR6?usp=sharing)

## Описание проекта

В данном проекте реализованы и исследованы две архитектуры для задачи семантической сегментации:

- **SegNet**
- **UNet**

Также проведено сравнение различных функций потерь:

- Binary Cross-Entropy (BCE)
- Dice Loss
- Focal Loss

Цель работы — сравнить влияние архитектуры модели и функции потерь на качество сегментации и скорость обучения.

## Визуальные результаты
<img width="937" height="922" alt="image" src="https://github.com/user-attachments/assets/791075a8-1f98-4943-bbf7-abc30cf9a8d7" />
<img width="936" height="917" alt="image" src="https://github.com/user-attachments/assets/0053a99a-6fd2-4926-a2cf-9829d1523eaf" />



## Реализованные модели

### SegNet
- Encoder-decoder архитектура
- Использует MaxPooling с сохранением индексов
- Восстановление карты признаков через MaxUnpooling
- Последовательные блоки Conv + BatchNorm + ReLU

### UNet
- Классическая U-Net архитектура
- Skip-connections между encoder и decoder
- Upsampling через ConvTranspose2d
- Улучшенная детализация границ объектов

## Используемые функции потерь

### 1. BCE Loss
- Покомпонентная бинарная кросс-энтропия
- Базовый стандарт для сегментации

### 2. Dice Loss
- Основан на коэффициенте перекрытия масок
- Лучше работает при дисбалансе классов

### 3. Focal Loss
- Усиливает вклад сложных пикселей
- Эффективен при сильном дисбалансе классов

## Эксперименты

Для каждой комбинации:

- SegNet + BCE / Dice / Focal
- UNet + BCE / Dice / Focal

были проведены следующие шаги:

- Обучение модели
- Валидация по loss и IoU
- Визуальная оценка предсказаний
- Сравнение скорости сходимости

## Метрики

Использовались следующие метрики:

- Loss (BCE / Dice / Focal)
- IoU (Jaccard Index)

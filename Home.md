# Welcome to the edu-kinect wiki!

## Links: 
1. http://zarvox.org/kinect/docs/libfreenect_8h.html#a9e3804b8320ea44d6814c1b6bd478b2a (discription of all classes, functions and constants)
2. https://github.com/OpenKinect/libfreenect/blob/master/examples/hiview.c (example)
3. http://openkinect.org/wiki/Protocol_Documentation#Cameras (openkinect-wiki)
2. http://habrahabr.ru/post/55665/
5. http://blog.jozilla.net/2012/03/29/getting-up-and-running-with-the-kinect-in-ubuntu-12-04/ (how to test kinect camera)
6. https://groups.google.com/forum/#!topic/openkinect/qdCWdXGxIog <-- https://github.com/code-iai/iai_kinect2/blob/master/README.md (change permission for kinect devices)

## Plans:
0) Windows/Ubuntu
libfreenect -> http://habrahabr.ru/post/123588/

1) Определить формат выходных файлов Kinnect. Научиться считывать их в динамическую память с помощью программы.

2) Определение характеристик точности измерений глубины
  1. Вычисление ближайшего значения к реальному из множества измерений одной "картины" и средней погрешности.
    - Способы усреднения(дисперсия, вероятности и тд и тп)
    - Вычисление средней погрешности.
    - Реализация
  2. Экспериментальное измерение погрешности в зависимости от глубины и угла наклона.
    - Применить алгоритм для разных экспериментальных состояний. Собирать данные. Составить матрицу. 
  3. Раскраска в зависимости от погрешности.
    - Раскраска в зависимости от матрицы. Где-то. Язык?

3) Модель 3D
  - Язык?
    4.Изучение. Явно, не С++, кажется, там сложно с этим.
  - 5.Конструирование по данным. Возможно, в этом языке есть такое?
  - 6.Аппроксимация?

4) Визуализация.
  - Тот же язык, что и в предыдущем пункте?
  - 7.Добавление цвета. ?
  - 8.Какая-то дорисовка?

5) 9...Быть может, какая-то работа под андроид? Та же визуализация? 
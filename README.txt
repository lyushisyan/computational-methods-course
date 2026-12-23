Вычислительные методы · Практикум на Python

Для трёх лекций нужна одна среда numcalc с Python 3.12. Для установки
библиотек выберите команду в пункте 3. Для обучения сетей достаточно
процессора.

1. Скачайте материалы

Откройте https://github.com/lyushisyan/computational-methods-course
и выберите Code → Download ZIP. Распакуйте архив. В папке с тремя файлами
.ipynb должен лежать requirements.txt. Если папка уже есть, работайте в ней.

Скачать ZIP напрямую
https://github.com/lyushisyan/computational-methods-course/archive/refs/heads/main.zip

2. Откройте папку курса в терминале

Установите Miniconda для своей системы, если conda ещё не установлена.
https://www.anaconda.com/docs/getting-started/miniconda/install

В Windows выберите Just Me и Create shortcuts, оставьте PATH без изменений.
Откройте Anaconda Prompt через меню «Пуск». В macOS и Linux откройте
терминал. Проверьте установку командой conda --version.

Если архив распакован в «Загрузки», перейдите в папку следующей командой.
Для другого расположения подставьте свой путь.

Windows (Anaconda Prompt)
    cd /d "%USERPROFILE%\Downloads\computational-methods-course-main"

macOS и Linux
    cd ~/Downloads/computational-methods-course-main

3. Настройте среду один раз

Введите команды по одной в том же терминале. Если среда numcalc с Python
3.12 уже существует, пропустите создание среды. Для подтверждения установки
в conda введите y и нажмите Enter.

На Windows x64, macOS и Linux создайте среду командой

    conda create -n numcalc python=3.12 pip

Только на Windows 11 с процессором ARM64 выберите среду x64 для PyTorch.
В этом случае команда создания среды будет такой

    conda create --platform win-64 -n numcalc python=3.12 pip

Активируйте среду и проверьте версию Python (3.12.x)

    conda activate numcalc
    python --version

Выберите одну команду установки для своего компьютера.

Windows, Linux и Mac с Apple Silicon

    python -m pip install -r requirements.txt

Только Mac с процессором Intel

    python -m pip install numpy==1.26.4 matplotlib==3.10.0 notebook==7.5.0 ipykernel==6.29.5 torch==2.2.2

При повторном обучении нейросетей значения ошибок
могут немного отличаться от слайдов даже с теми же начальными числами
генератора. Для регрессии ориентир на тестовой выборке — MAE около
1,03 и RMSE около 1,30 Вт/(м·К).

Проверить установку можно командой

    python -c "import numpy, matplotlib, notebook, ipykernel, torch; print(numpy.arange(3))"

Если вы видите [0 1 2], запускайте Jupyter.

4. Запустите Jupyter

    jupyter notebook

Оставьте терминал открытым. Если браузер не открылся автоматически,
перейдите по локальной ссылке из терминала. Выберите файл и выполняйте
ячейки сверху вниз с помощью Shift+Enter. Номера в скобках соответствуют
слайдам. Пояснения написаны по-русски, комментарии в коде даны на русском
и китайском языках.

    lecture_1_python.ipynb
    Python, массивы NumPy и графики Matplotlib. В примере со слайда 31
    файл curves.png сохраняется в рабочей папке.

    lecture_2_monte_carlo.ipynb
    Случайные величины, интегрирование и диффузия. В модели теплопереноса
    в плёнке метод EMC позволяет проследить, как со временем меняются
    число частиц, температура и тепловой поток. На слайде 38 приведены
    результаты для 22 толщин. Для полного пересчёта задайте recompute = True.

    lecture_3_machine_learning.ipynb
    Персептрон и XOR, обучение нейронной сети, прогноз теплопроводности
    по температуре и толщине плёнки. В последнем разделе сеть PINN решает
    одномерное уравнение теплопроводности.

Для сохранения нажмите Ctrl+S (в macOS — Cmd+S). Чтобы остановить Jupyter,
нажмите Ctrl+C в терминале и подтвердите остановку.

5. На следующем занятии

Откройте папку курса в терминале, как в пункте 2, и выполните

    conda activate numcalc
    jupyter notebook

Если возникла ошибка

• Не найден requirements.txt. Проверьте, что вы распаковали архив и открыли
  папку с файлами .ipynb. Для просмотра файлов введите dir в Windows или
  ls в macOS и Linux.
• ModuleNotFoundError. Проверьте путь к Python в ячейке блокнота.

    import sys
    print(sys.executable)

  Путь должен указывать на Python среды numcalc. Выберите соответствующее
  ядро или перезапустите Jupyter из активированной среды. Если пакет
  отсутствует, повторите установку по пункту 3 и перезапустите ядро.
• Если в старой среде при импорте PyTorch возникает ошибка OpenMP,
  создайте отдельную среду по пункту 3. В командах create и activate
  замените numcalc на numcalc-course. Повторите установку по пункту 3
  и запускайте Jupyter из новой среды.

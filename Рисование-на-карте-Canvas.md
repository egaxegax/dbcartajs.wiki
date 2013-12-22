Рисование на карте Canvas с помощью dbCartajs.

Создаем в скрипте виджет с картой:

    /**
     * Параметры
     * cfg - конфиг конструктора {
     *   pid: id контейнера (body если не задан)
     *   width, height: размеры canvas
     *   viewportx, viewporty: границы смещения для centerCarta в градусах
     *   scalebg: цвет для +-
     * }
     */
    var dw = new dbCarta({
      id: 'cont-russ',
      viewportx: 220,
      viewporty: 220,
      scalebg: 'rgba(100,200,100,0.2)'
     });

Создаем объекты. Объект на карте должен быть определен как массив координат X,Y (долгота,широта в градусах) и другой доп.информацией.
Пример:

    // [[Слой, ИД, Координаты, Надпись, Центр, Признак наведения],...]
    var MLEGEND = [
        ['r1', '1_legend', [
            [-120,70],[-115,70]
          ], 'М-1 "Беларусь"', [-114,69]
        ]
    ];

Также для объекта должен быть определен слой, то есть заданы настройки вывода: цвета, толщина линий и др. Например для слоя legend это:

    /**
     * Опции слоя {
     *   cls:  класс {Polygon|Line|Dot|Rect}
     *   fg: : цвет линии (stroke)
     *   bg: - цвет подложки (fill)
     *   dash: - шаблон пунктира [1,2]
     *   join: lineJoin
     *   cap: lineCap
     *   width: lineWidth
     *   size: радиус для arc radii или длина для rect
     *   labelcolor - цвет надписи
     *   labelscale: масштабируемые надписи [0|1]
     *   anchor: text pos [textAlign, textBaseline]
     *   rotate: text rotate
     * }
     */
    dw.extend(dw.mopt, {
      'legend': {cls: 'Polygon', fg: 'rgba(63,152,170,0.1)', bg: 'rgba(103,152,170,0.1)'}
    });

После этого загружаем информацию об объекте в массив вывода и рисуем все объекты на карте:

    dw.loadCarta(MLEGEND);
    dw.draw();

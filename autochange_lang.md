# Автопереключение языка для слоя символов (ZMK, Lily58)

Инструкция по правке `lily58.keymap`: слой символов работает одинаково в английской и русской раскладках ОС.

## Принцип работы

Клавиатура помнит, какой язык сейчас включён в ОС. Это хранят два служебных слоя-флага: `ru_lin_state` (Linux) и `ru_mac_state` (Mac). Если флаг RU поднят, то клавиша Symbols при нажатии шлёт переключение на English, включает слой символов, а при отпускании возвращает RU. В английской раскладке она работает как обычный `&mo 1`.

Меняются четыре места.

## 1. Макросы

Добавил в блок `macros { ... }`:

```
        // Клавиши смены языка: шлют сочетание ОС и переключают флаг состояния
        lang_lin: lang_lin {
            compatible = "zmk,behavior-macro";
            #binding-cells = <0>;
            bindings =
                <&macro_tap &kp LA(LSHIFT)>,
                <&macro_tap &tog 5>;
        };

        lang_mac: lang_mac {
            compatible = "zmk,behavior-macro";
            #binding-cells = <0>;
            bindings =
                <&macro_tap &kp LC(SPACE)>,
                <&macro_tap &tog 6>;
        };

        // Symbols при включённом RU: -> EN, слой символов, пока держим, затем -> RU
        sym_ru_lin: sym_ru_lin {
            compatible = "zmk,behavior-macro";
            #binding-cells = <0>;
            wait-ms = <40>;
            tap-ms = <40>;
            bindings =
                <&macro_tap &kp LA(LSHIFT)>,
                <&macro_press &mo 1>,
                <&macro_pause_for_release>,
                <&macro_release &mo 1>,
                <&macro_tap &kp LA(LSHIFT)>;
        };

        sym_ru_mac: sym_ru_mac {
            compatible = "zmk,behavior-macro";
            #binding-cells = <0>;
            wait-ms = <40>;
            tap-ms = <40>;
            bindings =
                <&macro_tap &kp LC(SPACE)>,
                <&macro_press &mo 1>,
                <&macro_pause_for_release>,
                <&macro_release &mo 1>,
                <&macro_tap &kp LC(SPACE)>;
        };
```

## 2. Базовый слой

Две клавиши смены языка заменяются на макросы:

- `&kp LC(SPACE)` на `&lang_mac`
- `&kp LA(LSHIFT)` на `&lang_lin`

Клавиша `&mo 1` остаётся как есть.

## 3. Два слоя-флага

Вставил их после `numpad_layer` (они получат индексы 5 и 6, порядок важен), перед закрывающей `};` блока `keymap`:

```
        ru_lin_state {
            // Служебный слой: активен, когда на Linux включён RU.
            // Подменяет только клавишу Symbols (вторая слева в ряду больших пальцев).

            display-name = "RU Linux";
            bindings = <
&trans  &trans  &trans  &trans  &trans  &trans                         &trans  &trans  &trans  &trans  &trans  &trans
&trans  &trans  &trans  &trans  &trans  &trans                         &trans  &trans  &trans  &trans  &trans  &trans
&trans  &trans  &trans  &trans  &trans  &trans                         &trans  &trans  &trans  &trans  &trans  &trans
&trans  &trans  &trans  &trans  &trans  &trans  &none    &none         &trans  &trans  &trans  &trans  &trans  &trans
                        &trans  &sym_ru_lin  &trans  &none    &none    &trans  &trans  &trans
            >;
        };


        ru_mac_state {
            // Служебный слой: активен, когда на Mac включён RU.

            display-name = "RU Mac";
            bindings = <
&trans  &trans  &trans  &trans  &trans  &trans                         &trans  &trans  &trans  &trans  &trans  &trans
&trans  &trans  &trans  &trans  &trans  &trans                         &trans  &trans  &trans  &trans  &trans  &trans
&trans  &trans  &trans  &trans  &trans  &trans                         &trans  &trans  &trans  &trans  &trans  &trans
&trans  &trans  &trans  &trans  &trans  &trans  &none    &none         &trans  &trans  &trans  &trans  &trans  &trans
                        &trans  &sym_ru_mac  &trans  &none    &none    &trans  &trans  &trans
            >;
        };
```

## 4. Ручная синхронизация на слое Adjust

Если состояние рассинхронизировалось (переключили язык мышью, перезагрузили клавиатуру при включённом RU), нужен способ поправить флаг.

'''
        adjust_layer
             ------------------------------------------------------------------------------------------------------------
             |BT_CLR |BT_SEL0|BT_SEL1|BT_SEL2|BT_SEL3|BT_SEL4|                  |  MAC  | LIN   |  ---  | ---  |  ---  | ---  |
             |OUT_TOG| ---  |  ---  |  ---  |  ---  |  ---  |                   |  ---  |  ---  |  ---  | ---  |  ---  | ---  |
             |RESET  | BOOT |  ---  |  ---  |  ---  |  ---  |                   |  ---  |  ---  |  ---  | ---  |  ---  | ---  |
             |  ---  | ---  |  ---  |  ---  |  ---  |  ---  |  n/a   |  |  n/a  |  ---  |  ---  |  ---  | ---  |  ---  | ---  |
                                    |  ---  |  ---  |  ---  |  n/a   |  |  n/a  |  ---  |  ---  |  ---  |
             Reached via tri-layer: hold layers 2(Symbols)+3(Nav) together
'''

Флаги сбрасываются в EN при перезагрузке клавиатуры. Если вы включили RU в ОС, а клавиатура этого не знает, зажмите Symbols+Nav и нажмите `LIN` (Linux) или `MAC` (Mac). Если флаг поднят, а в ОС английский, нажмите тот же тоггл ещё раз.

## Ограничения

- Пользуйтесь на каждой ОС только её клавишей смены языка. Если нажимать обе, оба флага поднимутся и схема запутается.
- После отпускания Symbols в RU возврат языка занимает около 40 мс плюс время реакции ОС. Если сразу начать печатать русский текст, первая буква может уйти латиницей.
- Работает только при двух раскладках в системе.


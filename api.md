# CelestialLib — API и руководство по интеграции

> Документация к `Library_CelestialLib_HUD.lua`. Библиотека — клиентский UI-модуль для Roblox на Luau. Подключать через `LocalScript`; это не серверная система и не средство защиты игровой логики.

## 1. Что делает библиотека

- Создаёт окно Celestial с вкладками, карточками модулей и панелями настроек.
- Поддерживает темы, поиск, уведомления и встроенный HUD.
- Даёт элементы настроек: Toggle, Slider, Dropdown.
- Сохраняет и загружает конфигурацию в виде Lua-таблицы; встроенная вкладка Configs умеет работать с локальным списком конфигов и JSON-импортом/экспортом.
- Обрабатывает клавишу открытия окна и клавиши биндов модулей.
- Поддерживает мышь и сенсорный ввод. На узких/сенсорных экранах переключается на компактную раскладку.

## 2. Установка и запуск

1. Поместить файл как `ModuleScript`, например `ReplicatedStorage.CelestialLib`.
2. Вызвать `require` только из `LocalScript`.
3. Создать окно через `Celestial.new(config)`.
4. Добавить вкладки, модули и элементы настроек.
5. Подписать Callback-функции на изменения UI.

```lua
local Celestial = require(game:GetService("ReplicatedStorage"):WaitForChild("CelestialLib"))

local Window = Celestial.new({
    Title = "Celestial",
    ToggleKey = Enum.KeyCode.RightShift,
    Blur = true,
    AnimatedTitle = true,
})

local MainTab = Window:AddTab("Main", "◈", "Основные")
local Example = MainTab:AddModule({
    Name = "Example module",
    Description = "Описание того, что делает модуль",
    Enabled = false,
    Bind = Enum.KeyCode.G,
    Callback = function(enabled)
        print("Example module:", enabled)
    end,
})

Example:AddToggle({
    Name = "Enabled option",
    Default = true,
    Callback = function(value)
        print("Toggle:", value)
    end,
})

Example:AddSlider({
    Name = "Distance",
    Min = 1,
    Max = 20,
    Default = 8,
    Step = 0.5,
    Suffix = " m",
    Callback = function(value)
        print("Slider:", value)
    end,
})

Example:AddDropdown({
    Name = "Mode",
    Options = { "Default", "Fast", "Safe" },
    Default = "Default",
    Callback = function(value)
        print("Dropdown:", value)
    end,
})
```

## 3. Конструктор `Celestial.new(config)`

Возвращает объект `Window`.

| Поле | Тип | По умолчанию | Назначение |
|---|---|---:|---|
| `Title` | `string` | `"Celestial"` | Заголовок окна и текст-заглушка логотипа. |
| `Logo` | `string?` | `nil` | Asset ID, например `"rbxassetid://123456"`. |
| `Size` | `Vector2` | `Vector2.new(730, 604)` | Базовый размер окна для desktop. На телефоне размер ограничивается viewport. |
| `ToggleKey` | `Enum.KeyCode` | `RightShift` | Клавиша показа/скрытия окна. |
| `Blur` | `boolean` | `true` | Включает фоновый `BlurEffect`. |
| `AnimatedTitle` | `boolean` | `true` | Анимирует цвет заголовка. |
| `Theme` | `string` | первая встроенная тема | Название стартовой темы. |
| `Parent` | `Instance` | `LocalPlayer.PlayerGui` | Контейнер для ScreenGui. |
| `OnExit` | `function?` | `nil` | Вызывается при нажатии «Выйти». Если не задан, окно уничтожается. |

Пример компактного запуска:

```lua
local Window = Celestial.new({
    Title = "My UI",
    Logo = "rbxassetid://123456",
    Theme = "Супермен",
    ToggleKey = Enum.KeyCode.RightShift,
})
```

## 4. Окно `Window`

### `Window:AddTab(name, icon?, section?) -> Tab`

Добавляет вкладку. `name` обязателен; `icon` — строка/имя значка, `section` — заголовок группы в боковом меню. Если `section` не передан, используется `"Основные"`.

```lua
local Combat = Window:AddTab("Combat", "⚔", "Основные")
local Visuals = Window:AddTab("Visuals", "◉", "Другие")
```

### `Window:SetTheme(nameOrTheme) -> boolean`

Переключает тему по названию либо по таблице темы. Возвращает `true`, если тема распознана и применена.

### `Window:AddTheme(themeTable)`

Регистрирует пользовательскую тему. Минимум: `Name`, `Accent`, `Accent2`.

```lua
Window:AddTheme({
    Name = "Ocean",
    Accent = Color3.fromRGB(40, 150, 255),
    Accent2 = Color3.fromRGB(90, 70, 220),
    Background = Color3.fromRGB(15, 18, 28),
    Surface = Color3.fromRGB(24, 29, 42),
    Field = Color3.fromRGB(30, 36, 52),
    Stroke = Color3.fromRGB(60, 75, 100),
    Text = Color3.fromRGB(245, 248, 255),
    SubText = Color3.fromRGB(175, 190, 215),
    Muted = Color3.fromRGB(115, 130, 155),
})
Window:SetTheme("Ocean")
```

Поддерживаемые цветовые поля: `Accent`, `Accent2`, `Mid`, `Top`, `Bottom`, `Background`, `Surface`, `Field`, `Stroke`, `Text`, `SubText`, `Muted`. Неуказанные поля получают базовые значения; `Mid`, `Top`, `Bottom` могут вычисляться из акцентных цветов.

### `Window:GetConfig() -> table`

Возвращает таблицу текущей темы, состояния модулей, биндов и значений опций.

### `Window:LoadConfig(data) -> boolean, string?`

Применяет таблицу, полученную через `GetConfig`. При неправильной структуре возвращает `false` и причину. Это не файловое хранилище: сохранение таблицы между сессиями должен реализовать вызывающий код или отдельная система.

Формат данных:

```lua
{
    theme = "Ocean",
    modules = {
        ["Main::Example module"] = {
            enabled = true,
            bind = "G",
            options = {
                ["Enabled option"] = true,
                ["Distance"] = 8,
                ["Mode"] = "Fast",
            },
        },
    },
}
```

Ключ модуля строится как `ИмяВкладки .. "::" .. ИмяМодуля`. Поэтому имена вкладок и модулей должны оставаться стабильными, если нужно загружать старые конфиги.

### `Window:SetVisible(state: boolean)`

Показывает (`true`) или скрывает (`false`) окно.

### `Window:Toggle()`

Инвертирует видимость окна.

### `Window:SetLogo(assetId: string?)`

Меняет логотип. `nil` сбрасывает изображение на текстовую заглушку.

### `Window:Notify(title, text?, duration?)`

Показывает уведомление. `duration` — время показа в секундах; если не передано, используется внутреннее значение по умолчанию.

### `Window:Destroy()`

Удаляет интерфейс, встроенный HUD и связанные подключения библиотеки. После вызова старый объект окна использовать не следует.

## 5. Вкладка `Tab`

### `Tab:AddModule(config) -> Module`

Создаёт карточку модуля во вкладке.

| Поле | Тип | Назначение |
|---|---|---|
| `Name` | `string` | Обязательное имя. |
| `Description` | `string?` | Описание карточки. |
| `Enabled` | `boolean?` | Начальное состояние. |
| `Bind` | `Enum.KeyCode?` | Клавиша переключения модуля. |
| `Callback` | `(enabled: boolean) -> ()` | Вызывается при изменении состояния. |

```lua
local Module = Combat:AddModule({
    Name = "Example",
    Description = "Example description",
    Enabled = false,
    Bind = Enum.KeyCode.G,
    Callback = function(enabled)
        if enabled then
            print("Включено")
        else
            print("Выключено")
        end
    end,
})
```

## 6. Методы `Module`

### `Module:SetEnabled(state, silent?)`

Устанавливает состояние. `silent = true` подавляет Callback.

### `Module:Toggle()`

Переключает состояние.

### `Module:SetBind(key: Enum.KeyCode?)`

Назначает клавишу или очищает бинд через `nil`.

### `Module:SetSettingsOpen(state: boolean)` / `Module:OpenSettings()`

Открывает/закрывает панель опций модуля.

### `Module:AddSection(text: string)`

Добавляет визуальный заголовок в панели настроек модуля.

### `Module:AddToggle(config) -> Option`

| Поле | Тип | Назначение |
|---|---|---|
| `Name` | `string` | Название. |
| `Default` | `boolean?` | Начальное значение; по умолчанию `false`. |
| `Callback` | `(value: boolean) -> ()` | Вызывается при изменении. |

Возвращает `Option` с полями `Name`, `Type`, `Value`, `Callback` и методом `Set(value, silent?)`.

### `Module:AddSlider(config) -> Option`

| Поле | Тип | По умолчанию | Назначение |
|---|---|---:|---|
| `Name` | `string` | — | Название. |
| `Min` | `number` | `0` | Нижняя граница. |
| `Max` | `number` | `100` | Верхняя граница; должна быть больше `Min`. |
| `Default` | `number` | `Min` | Начальное значение. |
| `Step` | `number` | `1` | Шаг округления; должен быть больше нуля. |
| `Suffix` | `string` | `""` | Текст после значения. |
| `Callback` | `(value: number) -> ()` | `nil` | Вызывается при изменении. |

Возвращаемый `Option` имеет `Value` и `Set(value, silent?)`. Значение ограничивается диапазоном и округляется к ближайшему шагу. На телефоне ползунок управляется касанием и перетаскиванием.

### `Module:AddDropdown(config) -> Option`

| Поле | Тип | Назначение |
|---|---|---|
| `Name` | `string` | Название. |
| `Options` | `{string}` | Непустой массив доступных значений. |
| `Default` | `string?` | Стартовое значение; если оно отсутствует в массиве, выбирается первый пункт. |
| `Callback` | `(value: string) -> ()` | Вызывается при выборе. |

Возвращаемый `Option` имеет `Name`, `Type`, `Options`, `Value` и `Set(value, silent?)`. `Set` игнорирует значения, которых нет в `Options`.

### Общая работа с Option

```lua
local toggle = Module:AddToggle({ Name = "A", Default = false })
local slider = Module:AddSlider({ Name = "B", Min = 0, Max = 10, Default = 5 })
local dropdown = Module:AddDropdown({ Name = "C", Options = { "One", "Two" } })

toggle:Set(true)          -- обновить UI и вызвать Callback
slider:Set(7.5, true)     -- обновить UI без Callback
 dropdown:Set("Two")
print(toggle.Value, slider.Value, dropdown.Value)
```

## 7. Управление: клавиатура, мышь и телефон

### Desktop

- `ToggleKey` показывает/скрывает всё окно.
- Нажатие на карточку модуля включает/выключает его.
- Кнопка с иконкой бинда на карточке начинает ожидание клавиши.
- Во время ожидания `Escape` или `Backspace` очищает бинд; другая клавиша назначается модулю.
- Поиск фильтрует модули по имени и описанию.
- Панели настроек можно перетаскивать за шапку.

### Телефон / узкий экран

- При сенсорном вводе используется компактная боковая панель шириной 64 px с иконками вместо текстовых названий вкладок.
- Контент занимает оставшуюся ширину экрана; сетка карточек становится одноколоночной.
- Размер окна ограничивается текущим viewport; при повороте/изменении размеров раскладка пересчитывается.
- Кнопки бинда, вкладки и элементы управления имеют увеличенные области нажатия.
- Toggle, Dropdown, поиск, кнопки окна и Slider доступны через касание.
- Когда окно скрыто, на телефоне остаётся плавающая экранная кнопка `C` внизу справа: касание снова открывает окно. Это заменяет недоступный на телефоне `ToggleKey`.
- Клавиатурные бинды по-прежнему требуют физическую клавиатуру. На телефоне не следует строить критичный сценарий управления только на биндах; для таких действий добавляйте отдельный UI Toggle/Button.
- Для прокрутки используйте вертикальный свайп по области списка/страницы, не по интерактивному ползунку.

### Важная оговорка по мобильным устройствам

Адаптация рассчитана на обычные Roblox viewport и сенсорный ввод. Обязательно протестировать портретную и альбомную ориентацию, маленькие экраны, экранную клавиатуру при поиске, а также панели настроек, открытые у края экрана. В текущей реализации панель модуля остаётся отдельным всплывающим окном; если проекту нужна особая UX-схема (например, панель настроек как нижний sheet), это отдельная доработка.

## 8. Callback: когда и в каком потоке

- `Module.Callback(enabled)` вызывается при изменении состояния модуля.
- `Toggle.Callback(value)`, `Slider.Callback(value)` и `Dropdown.Callback(value)` вызываются при изменении соответствующей опции.
- Callback опций запускается через `task.spawn`, поэтому не рассчитывайте на синхронное завершение к моменту возврата `Set`.
- `silent = true` у `Set`/`SetEnabled` обновляет значение и интерфейс без вызова соответствующего Callback.
- При загрузке конфига значения опций применяются через `Set`; callbacks могут быть вызваны, поскольку `silent` не передаётся.
- Callback должен проверять входные значения и не блокировать UI долгими операциями.

## 9. Архитектурные правила для интегратора

1. Библиотека отвечает за интерфейс и локальное состояние.
2. Не помещать секреты, токены или доверенную логику в LocalScript/ModuleScript, доступный клиенту.
3. Любые изменения игрового состояния (урон, валюта, инвентарь, права, прогресс) валидировать на сервере через RemoteEvent/RemoteFunction и серверные проверки.
4. Не считать `Enabled = true` доказательством того, что действие разрешено сервером.
5. Имена модулей/вкладок/опций держать уникальными внутри соответствующих коллекций: конфиги используют имена как ключи.
6. Для отключения всех ресурсов вызывать `Window:Destroy()`.

## 10. Типичная задача кодеру

**Задача:** подключить CelestialLib как UI-слой для клиентских функций проекта.

- Создать один экземпляр `Window` в LocalScript.
- Разбить функции по вкладкам через `AddTab`.
- Каждую функцию оформить карточкой через `AddModule`.
- Параметры функции вынести в `AddToggle`, `AddSlider`, `AddDropdown`.
- В `Callback` обновлять локальное состояние и отправлять на сервер только необходимые запросы.
- Для мобильного пользователя все критичные действия должны иметь экранные элементы управления; не требовать нажатия клавиш.
- Проверить UI на телефоне в портретной/альбомной ориентации и на desktop.
- Не переписывать внутренние методы библиотеки без необходимости; использовать публичные методы из этого документа.

## 11. Ограничения текущего API

- Публичного `AddButton` в этой версии нет.
- Отдельного API для программного создания/удаления вкладок и модулей после создания окна нет.
- Встроенный список конфигов не является гарантированным постоянным хранилищем между запусками.
- Бинды — клавиатурные `Enum.KeyCode`, не экранные мобильные кнопки.
- `Parent` должен быть GUI-контейнером, подходящим для `ScreenGui`.

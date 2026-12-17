# ❤️ AutoLike — автопоставка и автоснятие лайков

**Это форк [Maxxiim/yandex-music-like-remover](https://github.com/Maxxiim/yandex-music-like-remover), доработанный до ума и совместимый с последней версией сайта Яндекс Музыки.**

Скрипт-помощник для консоли браузера, который автоматически ставит или снимает лайки, пока **вы сами листаете страницу**. Скрипт ничего не скроллит сам — он лишь следит за кнопками лайков в поле видимости и нажимает их за вас.

### Что изменено по сравнению с оригиналом

- 🖱 **Скрипт больше не скроллит страницу сам** — вы листаете в своём темпе, а он реагирует на кнопки в поле видимости.
- ⚙️ **Исправлена работа с последней версией Яндекс Музыки** — обновлён селектор кнопок лайка под актуальную вёрстку.
- 🔄 **Добавлена поддержка виртуального скролла** — новые элементы подхватываются через `MutationObserver`, скрипт не «умирает» после первой подгрузки.
- ➕ **Новый режим автопоставки лайков** — в оригинале было только снятие, теперь есть и обратная функция.
- 🛡 **Защита от повторных и лишних кликов** — `WeakSet` + проверка `aria-pressed` не дают снять только что поставленный лайк.
- ⏹ **Встроенный выключатель** — повторный запуск скрипта останавливает его.

> ⚠️ Скрипт предназначен только для образовательных целей и личного использования. Использование автоматизации на сайтах может нарушать их условия использования. Вы используете скрипт на свой страх и риск.

## Возможности

- 🖱 **Вы листаете сами** — скрипт не захватывает скролл и не мешает навигации.
- 👀 **Реакция на поле видимости** — кнопка нажимается, как только появляется в кадре (`IntersectionObserver`).
- 🔄 **Поддержка виртуального скролла** — новые элементы подхватываются автоматически (`MutationObserver`).
- 🛡 **Защита от повторных кликов** — по каждой кнопке кликается только один раз, лайк не «мигает» туда-сюда.
- ⏹ **Встроенный выключатель** — повторный запуск скрипта останавливает его.

## Установка

1. Откройте страницу с лайками в браузере.
2. Откройте консоль (`F12` → вкладка **Console**).
3. Скопируйте нужный скрипт ниже и вставьте в консоль.
4. Нажмите `Enter`.

## Скрипт 1: автопоставка лайков

Ставит лайк на все записи, у которых его ещё нет, когда они появляются в поле видимости.

```js
(() => {
  // Убираем предыдущий скрипт (и автолайк, и автоснятие), если запущен
  if (window.__autoLikeObserver) {
    window.__autoLikeObserver.disconnect();
    window.__autoLikeMutator.disconnect();
    delete window.__autoLikeObserver;
    delete window.__autoLikeMutator;
    console.log("⛔ Автолайки остановлены.");
    return;
  }

  const SELECTOR =
    'button.CommonControlsBar_likeIcon__YqgZY[aria-pressed="false"]';

  let added = 0;
  let seen = new WeakSet(); // кнопки, по которым уже кликали

  // Наблюдаем: кликаем, когда кнопка попала в зону видимости
  const observer = new IntersectionObserver(
    (entries) => {
      for (const entry of entries) {
        if (!entry.isIntersecting) continue;

        const btn = entry.target;
        observer.unobserve(btn); // больше не следим за этой

        // Защита: кликаем только если лайка ещё нет
        if (btn.getAttribute("aria-pressed") !== "false") continue;
        if (seen.has(btn)) continue;
        seen.add(btn);

        btn.click();
        added++;
        console.log(`❤️ Лайков поставлено: ${added}`);
      }
    },
    {
      root: null, // область видимости окна
      threshold: 0.5, // кнопка должна быть видна хотя бы на 50%
    },
  );

  // Следим за новыми кнопками (виртуальный скролл подгружает DOM)
  const mutator = new MutationObserver(() => {
    document.querySelectorAll(SELECTOR).forEach((btn) => {
      if (!seen.has(btn)) observer.observe(btn);
    });
  });

  // Первичный запуск
  document.querySelectorAll(SELECTOR).forEach((btn) => observer.observe(btn));
  mutator.observe(document.body, { childList: true, subtree: true });

  window.__autoLikeObserver = observer;
  window.__autoLikeMutator = mutator;

  console.log("✅ Автолайки включены. Листай страницу сам — лайки ставятся автоматически.");
  console.log("Остановить: повторно вставь этот скрипт (сработает как выключатель).");
})();
```

## Скрипт 2: автоснятие лайков

Снимает лайк со всех записей, где он уже стоит, когда они появляются в поле видимости.

```js
(() => {
  // Убираем предыдущий скрипт (и автолайк, и автоснятие), если запущен
  if (window.__autoLikeObserver) {
    window.__autoLikeObserver.disconnect();
    window.__autoLikeMutator.disconnect();
    delete window.__autoLikeObserver;
    delete window.__autoLikeMutator;
    console.log("⛔ Автоснятие лайков остановлено.");
    return;
  }

  const SELECTOR =
    'button.CommonControlsBar_likeIcon__YqgZY[aria-pressed="true"]';

  let removed = 0;
  let seen = new WeakSet(); // кнопки, по которым уже кликали

  // Наблюдаем: кликаем, когда кнопка попала в зону видимости
  const observer = new IntersectionObserver(
    (entries) => {
      for (const entry of entries) {
        if (!entry.isIntersecting) continue;

        const btn = entry.target;
        observer.unobserve(btn); // больше не следим за этой

        // Защита: кликаем только если лайк ЕЩЁ стоит
        if (btn.getAttribute("aria-pressed") !== "true") continue;
        if (seen.has(btn)) continue;
        seen.add(btn);

        btn.click();
        removed++;
        console.log(`💔 Снято лайков: ${removed}`);
      }
    },
    {
      root: null, // область видимости окна
      threshold: 0.5, // кнопка должна быть видна хотя бы на 50%
    },
  );

  // Следим за новыми кнопками (виртуальный скролл подгружает DOM)
  const mutator = new MutationObserver(() => {
    document.querySelectorAll(SELECTOR).forEach((btn) => {
      if (!seen.has(btn)) observer.observe(btn);
    });
  });

  // Первичный запуск
  document.querySelectorAll(SELECTOR).forEach((btn) => observer.observe(btn));
  mutator.observe(document.body, { childList: true, subtree: true });

  window.__autoLikeObserver = observer;
  window.__autoLikeMutator = mutator;

  console.log("✅ Автоснятие лайков включено. Листай страницу сам — лайки снимаются автоматически.");
  console.log("Остановить: повторно вставь этот скрипт (сработает как выключатель).");
})();
```

## Управление

| Действие | Как |
|---|---|
| **Запуск** | Вставьте скрипт в консоль и нажмите `Enter` |
| **Остановка** | Вставьте тот же скрипт ещё раз — он сработает как выключатель |
| **Смена режима** | Запустите другой скрипт — он автоматически остановит предыдущий |

> 🔒 Скрипты на постановку и снятие лайков используют общие переменные `window.__autoLikeObserver` и `window.__autoLikeMutator`, поэтому работать одновременно не могут — один всегда выключает другой.

## Настройка под себя

- **`threshold: 0.5`** — порог видимости кнопки. Уменьшите до `0.1` (`0.01` — сработать при самом появлении края кнопки), чтобы лайк ставился раньше, или увеличьте до `0.9`, чтобы клик происходил только когда кнопка почти целиком в кадре.
- **`root: null`** — область видимости = окно браузера. Если список скроллится внутри отдельного контейнера, укажите его: `root: document.querySelector('.my-scroller')`.
- **Селектор кнопок** — константа `SELECTOR` в начале скрипта. Если структура сайта изменится, обновите классы в ней.
- **Задержки** — в текущей версии клики идут без искусственной задержки. При необходимости добавьте паузу, например обернув вызов в `setTimeout(() => btn.click(), 300)`.

## Как это работает

```
Вы листаете страницу
        │
        ▼
IntersectionObserver замечает кнопку лайка в поле видимости
        │
        ▼
Проверка aria-pressed (защита от повторного клика) + WeakSet seen
        │
        ▼
btn.click() → лайк поставлен/снят
        │
        ▼
MutationObserver подхватывает новые кнопки из виртуального скролла
        └──────────► снова в наблюдение
```

## Требования

- Современный браузер (Chrome, Firefox, Edge, Safari — поддерживаются `IntersectionObserver` и `MutationObserver`).
- Доступ к консоли разработчика (`F12`).

## Оригинал и авторство

Этот проект является форком [yandex-music-like-remover](https://github.com/Maxxiim/yandex-music-like-remover) авторства **Maxxiim**. Благодарим за первоначальную идею и реализацию скрипта снятия лайков.

Исходный репозиторий: <https://github.com/Maxxiim/yandex-music-like-remover>

Пожалуйста, ознакомьтесь с лицензией оригинального проекта перед использованием или распространением.

## Лицензия

MIT

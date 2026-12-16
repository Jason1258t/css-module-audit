# css-module-audit

Аудит CSS/CSS Modules в JavaScript и TypeScript проектах. Находит ссылки на отсутствующие классы, неиспользуемые классы, повторяющиеся наборы объявлений и связи между компонентами и стилями. Разбор кода — через TypeScript AST. Node.js 22 или новее.

## Командная строка

```sh
npm install --save-dev css-module-audit
npx css-module-audit --root src --check
npx css-module-audit --root src --unused --json
npx css-module-audit --root src --dupes --min 3
npx css-module-audit --root src --component src/App.tsx
npx css-module-audit --help
```

По умолчанию имена CSS Modules сохраняются (`asIs`). Для проектов с преобразованием ключей:

```sh
npx css-module-audit --root src --locals-convention camelCaseOnly --check
```

`--check` возвращает код 1 при использовании отсутствующего ключа. Неиспользуемые классы выводятся как предупреждение и сами по себе не делают код выхода ненулевым. Остальные команды — исследование, а не строгая проверка.

## API

```js
import { resolve } from 'node:path';
import { buildIndex, checkModules } from 'css-module-audit';
const index = buildIndex(resolve('src'), { localsConvention: 'asIs' });
const { missing, unused } = checkModules(index);
console.log({ missing, unused });
```

Также экспортируются loadCss, loadUsages, parseCss, selectorClasses и другие функции индексации. Файлы не изменяются. В JSON/API используются исходные имена и пути; локализация интерфейса — русский язык.

## Границы анализа

Поддержаны относительные CSS-импорты и `@/` относительно переданного корня. Другие aliases и правила разрешения bundler package exports приняты вне области первой версии: инструмент не подменяет сборщик. CSS/SCSS разбирается компактным собственным анализатором; вычисление Sass mixins/переменных и произвольная генерация классов не выполняются. Динамические имена учитываются эвристически, поэтому результат удаления стилей требует просмотра. Поддержаны соглашения ключей asIs и camelCaseOnly.

## Разработка

`npm ci`, `npm run check`, `npm pack --dry-run`. Сборка не требуется: пакет содержит ESM-модули. TypeScript — runtime-зависимость для разбора TS/TSX; глобальная установка не нужна.

[Происхождение кода](SOURCE.md). Собственный код — [MIT](LICENSE).

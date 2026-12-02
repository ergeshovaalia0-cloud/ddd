# Кыргызча тажвид презентациясы

«Сукундуу н» жана «Танвиндин эрежеси» темаларына арналган интерактивдүү, басып чыгарууга даяр презентация.

## Технологиялар

- React
- Vite
- JSON контент
- Амири араб каллиграфиялык шрифти

## Node.js орнотуу

1. [nodejs.org](https://nodejs.org/) адресинен LTS нускасын жүктөп, орноткуңуз.
2. Орноткондон кийин терминалда `node --version` жана `npm --version` командаларын текшерсеңиз болот.

## Проектти VS Code'до ачуу

1. VS Code кызматын ачыңыз.
2. `File` → `Open Folder` аркылуу проект папкасын тандаңыз.
3. `Terminal` → `New Terminal` менюсун ачыңыз.

## Орнотуу жана иштетүү

```bash
npm install
npm run dev
```

Терминалда көрсөтүлгөн жергиликтүү даректи браузерде ачыңыз (көбүнчө `http://localhost:5173`).

## Башка текшерүүлөр

```bash
npm run build
npm run preview
```

`npm run build` өндүрүмгө даяр файларды `dist` папкасында түзөт.

## Басып чыгаруу жана PDF

Слайд режими боюнча презентацияны ачып, **«PDF / Басып чыгаруу»** баскычын басыңыз. Браузердин басып чыгаруу терезесинде принтер катары `Save as PDF` тандаңыз. Слайддардын ар бири A4 альбом бетине жеке чыгат.

## GitHub'га жүктөө

```bash
git init
git add .
git commit -m "Add Tajweed presentation"
git branch -M main
git remote add origin <СИЗДИН_GITHUB_REPOSITORY_URL>
git push -u origin main
```

Адегенде GitHub'да жаңы Public же Private repository түзүңүз, андан кийин жогорудагы `<СИЗДИН_GITHUB_REPOSITORY_URL>` ордуна ошол repository'нин HTTPS URL'ин коюңуз.

## Vercel аркылуу жаарыялоо

1. [vercel.com](https://vercel.com/) сайтында GitHub аккаунтуңуз менен кириңиз.
2. `Add New` → `Project` басыңыз.
3. Жүктөлгөн GitHub repository'ни тандаңыз.
4. Framework катары `Vite` аныкталат.
5. Build command: `npm run build`
6. Output directory: `dist`
7. `Deploy` басып, бир нече мүнөттөн кийин сайттын дарегин алыңыз.

## Кийинки жаңыртуулар

Өзгөртүү жасаңыз, андан кийин:

```bash
git add .
git commit -m "Update lesson"
git push
```

GitHubга жүктөлгөн өзгөрүүлөр Vercelге туташкан болсо, автоматтык түрдө жаңы версияга деплой болот.

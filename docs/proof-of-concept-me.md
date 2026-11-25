## Розбір сторінки "Про фонд"
Файл	Навіщо
app/[lang]/about-us/page.test.tsx	Тест сторінки
app/types/page/about-us.types.ts	Типи блоків
app/validators/pagesSchemas/pages/about-us.schema.ts	Схема даних
app/shared/components/constants/routes.ts	Константа ABOUT_US: '/about-us'

Q1: Некоректно або невідпрацьовує перекладення блоків.
Станом на зараз існує тільки англійська версія.

Q2: Запит йде до бекенду до PagesDataRepository['getBySlug']) - де Slug - це назва сторінки "about us".
Метод викликається з DI контейнеру в методі - resolvePageData<S extends PageSlug>(slug: S, locale: Locale) де вибирається,
який сервіс за це відповідає та виклає метод selectedPagesService.getPageData(slug, locale)
    - slug: назва сторінки
    - locale: назва мови
Початковий запит відбувається на сторінці викликом ось цього коду

 const [pageResult, t] = await Promise.all([
    resolvePageData('about-us', lang),
    getTranslations('home.liatoshynskyOffice')
  ]);

t - параметр абсолютно немає жодного змісту в коді. Далі він передається, як параметр функції на 70 рядку в секцію інтерфейсу
LiatoshynskyOffice: {blocks.LiatoshynskyOffice && <LiatoshynskyOffice data={blocks.LiatoshynskyOffice} t={t} />}
І схоже, що це блок з архівом, але не зрозумілий параметр для нього.

Сеція питань
1. До замовника:
- скільки мов має підтримувати проект?

2. До розробника
- у випадку невеликої кількості мов: 3 включно, має сенс зберігати переклад
на стороні серверу і клієнт має надсилати виключно один параметр мови. 
Сторінка має розраховуватися з url.

Q3: чому ми маємо фіксований масив slug значень, що відповідають сторінкам і вони 
приймають учать в перекладі?

Q4: яку роль відведено компоненту LiatoshynskyOffice і що таке параметр t
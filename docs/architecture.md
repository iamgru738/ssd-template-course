# Потік від сторінки до бази

Навіщо: видно, який виклик робить сторінка і яка модель MongoDB стоїть за відповіддю.

Діаграма з’єднує сторінки `app/[lang]/` з маршрутами `app/api/`, сервісами `app/services/`, репозиторіями і моделями `app/infrastructure/`. Де сторінці потрібен сервіс, вона або маршрут беруть його через `app/di/container.ts`.

Головна, «Про фонд», життєпис, дослідження і політика конфіденційності не ходять у `app/api/` за текстом сторінки. Вони викликають `resolvePageData.ts`. Той дивиться cookie draft mode і з контейнера бере один сервіс: `createPagesDataService` (колекція `pages`, статус `published`) або `createDraftPagesDataService` (колекція `draftpages`, статус `draft`). Співпраця і `app/api/page/route.ts` завжди беруть опублікований сервіс. `app/api/preview/route.ts` лише вмикає draft mode і колекцію сторінок не читає.

На зворотному шляху репозиторій перевіряє документ повною `PageSchema`. Сервіс знімає службові поля і залишає мову адреси в `schema-factory.ts` (`LocalizeSchema`). Підключення до бази — `MONGO_URL` у `app/infrastructure/db/connect.ts`. Демо-документ у `pages` записує `scripts/seed-memory-mongo.js`.

`collaboration/route.ts` лише приймає форму, а `blob-url/route.ts` віддає файл із `public/` і до репозиторію не звертається. За `SHOW_MODE=production` сторінка повертає заглушку до виклику сервісу. Заголовок вкладки і підписи блоку архіву беруться з `i18n/messages`, не з MongoDB. Мову з адреси ставить `middleware.ts` за `i18n/routing.ts`. Помилку сервісу сторінка віддає в `app/lib/utils/errorPageFactory.tsx`.

```mermaid
flowchart TD
  home["app/[lang]/page.tsx"]
  aboutUs["app/[lang]/about-us/page.tsx"]
  biography["app/[lang]/biography/page.tsx"]
  privacy["app/[lang]/privacy-policy/page.tsx"]
  artistry["app/[lang]/artistry/page.tsx"]
  research["app/[lang]/research/page.tsx"]
  archive["app/[lang]/archive/page.tsx"]
  archiveCase["app/[lang]/archive/[fund]/[case]/page.tsx"]
  contacts["app/[lang]/contacts/page.tsx"]
  cooperation["app/[lang]/cooperation/page.tsx"]
  layout["app/[lang]/layout.tsx"]

  compFilters["app/api/compositions/filters/route.ts"]
  compData["app/api/compositions/data/route.ts"]
  compTitles["app/api/compositions/titles/route.ts"]
  sciFilters["app/api/scientific-works/filters/route.ts"]
  sciData["app/api/scientific-works/data/route.ts"]
  sciTitles["app/api/scientific-works/titles/route.ts"]
  fundsRoute["app/api/funds/route.ts"]
  pageRoute["app/api/page/route.ts"]
  collabRoute["app/api/collaboration/route.ts"]
  blobRoute["app/api/blob-url/route.ts"]

  resolve["app/services/pages-data/resolvePageData.ts"]
  container["app/di/container.ts"]

  artistrySvc["app/services/artistry/artistryService.ts"]
  sciSvc["app/services/scientific-works/scientificWorks.ts"]
  fundsSvc["app/services/funds/fundsService.ts"]
  footerSvc["app/services/footer/footerService.ts"]
  pagesSvc["app/services/pages-data/pagesDataService.ts<br/>createPagesDataService"]
  draftSvc["app/services/pages-data/pagesDataService.ts<br/>createDraftPagesDataService"]
  schemaFactory["app/services/pages-data/schema-factory.ts"]

  compRepo["app/infrastructure/repositories/artistry/compositions.repository.ts"]
  sciRepo["app/infrastructure/repositories/scientific-works/scientificWorks.repository.ts"]
  fundsRepo["app/infrastructure/repositories/funds/funds.repository.ts"]
  navRepo["app/infrastructure/repositories/navigation/navigation.repository.ts"]
  foundationRepo["app/infrastructure/repositories/foundation-info/foundationInfo.repository.ts"]
  pagesRepo["app/infrastructure/repositories/pages-data/pagesData.repository.ts"]

  compModels["app/infrastructure/models/artistry/<br/>artistryGenreData.ts<br/>artistryCategoriesData.ts<br/>artistryTableData.ts<br/>artistryOpusData.ts"]
  sciModels["app/infrastructure/models/scientific-works/<br/>scientificWorksTableData.ts<br/>scientificWorksAuthor.ts"]
  fundModels["app/infrastructure/models/archive/<br/>Fund.ts<br/>Case.ts<br/>Document.ts"]
  navModels["app/infrastructure/models/navigation/<br/>navigation.ts"]
  foundationModels["app/infrastructure/models/foundation-info/<br/>foundationInfoContact.ts<br/>foundationInfoBranding.ts<br/>foundationInfoPublic.ts"]
  pagesModels["app/infrastructure/models/pages/<br/>pages.ts"]
  draftModels["app/infrastructure/models/pages/<br/>draftPages.model.ts"]

  home --> resolve
  aboutUs --> resolve
  biography --> resolve
  privacy --> resolve
  research --> resolve

  artistry --> compFilters
  artistry --> compData
  artistry --> compTitles
  artistry --> blobRoute
  research --> sciFilters
  research --> sciData
  research --> sciTitles
  archive --> fundsRoute
  archiveCase --> container
  contacts --> collabRoute
  contacts --> container
  cooperation --> container
  cooperation --> collabRoute
  layout --> blobRoute
  pageRoute --> container

  compFilters --> container
  compData --> container
  compTitles --> container
  sciFilters --> container
  sciData --> container
  sciTitles --> container
  fundsRoute --> container
  resolve --> container

  container --> artistrySvc
  container --> sciSvc
  container --> fundsSvc
  container --> footerSvc
  container -->|"published"| pagesSvc
  container -->|"draft"| draftSvc

  artistrySvc --> compRepo
  sciSvc --> sciRepo
  fundsSvc --> fundsRepo
  footerSvc --> navRepo
  footerSvc --> foundationRepo
  pagesSvc --> pagesRepo
  draftSvc --> pagesRepo
  pagesSvc --> schemaFactory
  draftSvc --> schemaFactory

  compRepo --> compModels
  sciRepo --> sciModels
  fundsRepo --> fundModels
  navRepo --> navModels
  foundationRepo --> foundationModels
  pagesRepo -->|"колекція pages"| pagesModels
  pagesRepo -->|"колекція draftpages"| draftModels
```

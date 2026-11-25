# Потік від сторінки до бази

Навіщо: видно, який API викликає сторінка і яка модель MongoDB стоїть за відповіддю.

Діаграма з’єднує сторінки `app/[lang]/` з маршрутами `app/api/`, сервісами `app/services/`, репозиторіями і моделями `app/infrastructure/`. Сторінки і маршрути, яким потрібен сервіс, беруть його через `app/di/container.ts`. `collaboration/route.ts` лише приймає форму, а `blob-url/route.ts` віддає файл із `public/` і до репозиторію не звертається.

```mermaid
flowchart TD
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
  collabRoute["app/api/collaboration/route.ts"]
  blobRoute["app/api/blob-url/route.ts"]

  container["app/di/container.ts"]

  artistrySvc["app/services/artistry/artistryService.ts"]
  sciSvc["app/services/scientific-works/scientificWorks.ts"]
  fundsSvc["app/services/funds/fundsService.ts"]
  footerSvc["app/services/footer/footerService.ts"]
  pagesSvc["app/services/pages-data/pagesDataService.ts"]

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
  cooperation --> collabRoute
  cooperation --> container
  layout --> blobRoute

  compFilters --> container
  compData --> container
  compTitles --> container
  sciFilters --> container
  sciData --> container
  sciTitles --> container
  fundsRoute --> container

  container --> artistrySvc
  container --> sciSvc
  container --> fundsSvc
  container --> footerSvc
  container --> pagesSvc

  artistrySvc --> compRepo
  sciSvc --> sciRepo
  fundsSvc --> fundsRepo
  footerSvc --> navRepo
  footerSvc --> foundationRepo
  pagesSvc --> pagesRepo

  compRepo --> compModels
  sciRepo --> sciModels
  fundsRepo --> fundModels
  navRepo --> navModels
  foundationRepo --> foundationModels
  pagesRepo --> pagesModels
```

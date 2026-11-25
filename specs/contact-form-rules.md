# Правила контактної форми

Порожня клітинка означає, що в коді й у розмові із замовником цього немає.

| ID | Правило простою мовою | Файл | Джерело істини | Шар | Є зараз | Має бути | Хто вирішив |
| --- | --- | --- | --- | --- | --- | --- | --- |
| RULE-01 | Ім’я на формі обов’язкове. Після зрізання пробілів по краях — від 2 до 50 символів. Довше ввести не можна. | `ContactForm.tsx` | схема Zod: trim, min(1), min(2), max(50); літерал maxLength: 50 | UI | так | | |
| RULE-02 | На сервері ім’я — рядок від 2 до 50 символів. Пробіли по краях не зрізаються і входять у довжину. | `validateContactData.ts` | константи NAME_MIN_LENGTH = 2, NAME_MAX_LENGTH = 50 у `app/constants/validation.ts` | API | так | | |
| RULE-03 | Email на формі обов’язковий і має бути адресою за правилом Zod. | `ContactForm.tsx` | схема Zod: min(1), email() | UI | так | | |
| RULE-04 | На сервері email проходить окремий шаблон: латиниця й цифри, крапка, дефіс і підкреслення. Плюс у частині до @ не проходить. | `validateContactData.ts` | regexp EMAIL_PATTERN у `app/constants/validation.ts` | API | так | | |
| RULE-05 | Повідомлення на формі обов’язкове. Після зрізання пробілів — від 10 до 1000 символів. | `ContactForm.tsx` | схема Zod: trim, min(1), min(10), max(1000); літерал maxLength: 1000 | UI | так | | |
| RULE-06 | На сервері повідомлення — рядок від 10 до 1000 символів. Пробіли по краях не зрізаються. | `validateContactData.ts` | константи MESSAGE_MIN_LENGTH = 10, MESSAGE_MAX_LENGTH = 1000 у `app/constants/validation.ts` | API | так | | |
| RULE-07 | Телефон на формі можна не заповнювати. Порожній рядок проходить перевірку. | `ContactForm.tsx` | схема Zod: phoneSchema.optional() і літерал z.literal('') | UI | так | Номер телефону обов’язковий | замовник, ця розмова |
| RULE-08 | Якщо номер уведено, неповний номер або невідомий код країни не дає відправити форму. | `useHandlePhoneInput.ts` | константа PHONE_NUMBER_MAX_LENGTH = 16; довідник PHONE_COUNTRY_CODES.minPhoneLength; ContactForm зупиняє submit, коли hasError | UI | так | | |
| RULE-09 | Перед відправкою маска телефону зводиться до «+» і цифр. Не-рядок або рядок без цифр дає порожнє значення. | `normalizePhoneNumberFromMask.ts` | regexp \D; літерал префікса + | shared | так | | |
| RULE-10 | На сервері телефон перевіряється лише коли поле передане і непорожнє. Порожнє значення помилкою не є. | `validateContactData.ts` | умова if (phoneNumber) | API | так | Номер телефону обов’язковий | замовник, ця розмова |
| RULE-11 | Якщо телефон переданий, це рядок із «+» і лише цифр, довжина від 11 до 16 символів разом із «+». | `validateContactData.ts` | regexp PHONE_NUMBER_PATTERN = `/^\+\d+$/`; константи PHONE_NUMBER_MIN_LENGTH = 11, PHONE_NUMBER_MAX_LENGTH = 16 | API | так | | |
| RULE-12 | Ім’я, email, телефон (коли він є) і повідомлення мають бути рядками. Інший тип — помилка. | `validateContactData.ts` | перевірки typeof !== 'string' | API | так | | |
| RULE-13 | Сервер збирає помилки всіх полів за один прохід і повертає їх разом. | `validateContactData.ts` | масив errorsMessages | API | так | | |
| RULE-14 | Успішна перевірка повертає той самий об’єкт, що прийшов. Зайві поля не відсікаються. | `validateRequestData.ts` | повернення { valid: true, value: data } | shared | так | | |
| RULE-15 | Тексти помилок на формі беруться з перекладів contactForm.errors для мови сторінки. Окремого тексту «телефон обов’язковий» немає. | `i18n/messages/uk.json`, `i18n/messages/en.json` | ключі nameRequired, nameMinLength, nameMaxLength, emailRequired, emailInvalid, phoneNumberInvalid, messageRequired, messageMinLength, messageMaxLength, policyRequired | UI | так | | |
| RULE-16 | Тексти помилок сервера завжди англійською, незалежно від мови сторінки. | `app/constants/errors.ts` | літерали NAME_ERROR, EMAIL_ERROR, PHONE_NUMBER_ERROR, MESSAGE_ERROR | API | так | | |
| RULE-17 | Коли ім’я досягло 50 символів або повідомлення 1000, підказка про максимум з’являється і сама зникає. | `ContactForm.tsx` | літерали 50 і 1000; хук useAutoHideMessage | UI | так | | |
| RULE-18 | Помилки полів показуються під час введення, не лише в момент відправки. | `ContactForm.tsx` | літерал mode: 'onChange' | UI | так | | |
| RULE-19 | Згода з політикою конфіденційності спочатку вимкнена. | `ContactForm.tsx` | літерал defaultValues.policy: false | UI | так | | |
| RULE-20 | Форма активна, доки батьківський компонент не передасть disabled. | `ContactForm.tsx` | літерал disabled = false | UI | так | | |
| RULE-21 | Порожнє поле телефону не вважається помилкою маски. | `useHandlePhoneInput.ts` | гілка rawValue.trim() === '' скидає hasError | UI | так | | |
| RULE-22 | Цифри, що починаються з 0, переписуються на код 38 перед пошуком країни. | `useHandlePhoneInput.ts` | літерал `38` у normalizeLeadingCharacters | UI | так | | |
| RULE-23 | Якщо мова сторінки не uk і не en, підписи форми показуються українською. | `i18n/routing.ts`, `i18n/request.ts` | літерал defaultLocale: 'uk'; список locales: ['en', 'uk'] | shared | так | | |
| RULE-24 | Без увімкненої згоди форму відправити не можна. | `ContactForm.tsx` | схема Zod: z.boolean().refine((val) => val); текст policyRequired | UI | так | | |
| RULE-25 | Біля прапорця є посилання на сторінку політики конфіденційності мовою сторінки. | `ContactForm.tsx` | константа ROUTES.PRIVACY_POLICY; ключі policyText і policyLink | UI | так | | |
| RULE-26 | Прапорець згоди на сервер не відправляється, і сервер його не перевіряє. | `OfferCollaborationForm.tsx` | літерал тіла JSON: name, email, phoneNumber, message. У ContactFormData поля policy немає | UI | так | | |
| RULE-27 | Після закриття вікна підтвердження згода знову вимикається, поля очищаються. | `ContactForm.tsx` | setValue('policy', false) і reset() у handleCloseModal | UI | так | | |
| RULE-28 | Вікно «запит надіслано» відкривається, щойно onSubmit завершився без винятку. Помилка API, яку батько лише логує, вікно не скасовує. | `ContactForm.tsx` | await onSubmit(data); setIsModalOpen(true). У OfferCollaborationForm catch не кидає далі | UI | так | | |
| RULE-29 | Відвідувач не може прикріпити документ. Поля файлу у формі немає. | `ContactForm.tsx` | схема Zod без поля файлу; серед полів лише name, email, phoneNumber, message, policy | UI | ні | Можна прикріпити документ (CV або портфоліо) | замовник, ця розмова |
| RULE-30 | Запит читається як JSON. Файла в тілі немає. | `app/api/contact/route.ts` | виклик request.json(); тип ContactFormData без файлу | API | так | | |
| RULE-31 | Успішна відповідь контакту — статус 200 і ті самі перевірені дані. Запису в базу немає. | `app/api/contact/route.ts` | successResponse({ data: value, success: true }); статус 200 за замовчуванням у apiResponse.ts | API | так | | |
| RULE-32 | Помилка валідації — статус 400 і тіло з success: false та списком errors. | `app/lib/utils/apiResponse.ts` | літерал статусу 400; форма { success: false, errors }. Маршрут контакту викликає errorResponse без свого статусу | shared | так | | |
| RULE-33 | Шаблон листа додає телефон лише якщо номер передали. Рядка про вкладений документ немає. Тип форми за замовчуванням — Contact. | `app/services/email/emails/emails.ts` | умова phoneNumber ? блок : ''; літерал formType = 'Contact'. Те саме для generateCollaborationEmail, без formType | shared | частково: телефон є, якщо переданий; документа немає | Сповіщення мають відображати нове поле (документ) | замовник, ця розмова |
| RULE-34 | Сервіс листа будує текст і повертає успіх. Лист нікуди не йде. Маршрути контакту й співпраці цей сервіс не викликають. | `app/services/email/emailService.ts` | sendEmail ігнорує options і повертає літерал { success: true }. У route.ts виклику emailService немає | shared | так | | |
| RULE-35 | Сторінка контактів відправляє ту саму форму на /api/collaboration, не на /api/contact. | `OfferCollaborationForm.tsx` | літерал fetch('/api/collaboration') | UI | так | | |

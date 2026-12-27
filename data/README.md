# Данные

Файл `catalog.csv` — неизменённая копия замороженного каталога Naitii из соревнования [MEPhI: NLP: IR Task](https://www.kaggle.com/competitions/mephi-nlp-ir-task/data). Описание соревнования: «Frozen Naitii catalog (2026-09-02, before reindex)».

В задании Яндекс Практикума указан файл `students_homework/data/search_kaggle/catalog.csv (freeze 2026-09-02; product_id, title, photo)`. Совпадение с ним предполагается по дате и источнику и требует подтверждения: см. `Разработка/Открытые_вопросы.md`, В1.

| Параметр | Значение |
|---|---|
| Строк данных | 35 247 |
| Столбцов | 11 |
| Размер | 18 944 915 байт |
| MD5 | `c690a858f4a0409a906635c6f46f6f37` |
| SHA-256 | `57acf35d20029a2d7be0f68a0a7586f6bf6eed090f9bc31b6bebec2e8ce06def` |
| Кодировка | UTF-8 |

Столбцы: `product_id`, `title`, `description`, `shop_name`, `subject`, `category`, `color`, `length`, `material`, `price`, `first_photo_url`.  
`color`, `length`, `material` — строки с JSON-списками. Фото находится в `first_photo_url`.

Лицензия: в описании данных Kaggle указана CC BY-NC 4.0, в метаданных — License: Unset.

Планируемый адрес автоматической загрузки после публикации репозитория:
`https://raw.githubusercontent.com/avolkon/avo_ai_stylist/main/data/catalog.csv`

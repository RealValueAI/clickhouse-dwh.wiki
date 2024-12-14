
## v_listings_actual added columns release 1.1

```sql

    object_id UInt64 -- Уникальный идентификатор объекта
    predicted_price Float64 -- Предсказанная цена
```
***

## listings_actual Schema release 1.1

```sql

    listing_id UInt64, -- Уникальный идентификатор объявления
    listing_url String, -- URL объявления
    price Decimal(18, 2), -- Стоимость объекта недвижимости
    price_per_sqm Decimal(18, 2), -- Цена за квадратный метр
    mortgage_rate Float32 DEFAULT 0, -- Ставка ипотеки
    address String, -- Адрес объекта недвижимости
    address_id UInt64, -- Идентификатор адреса
    area Float64, -- Площадь недвижимости 
    rooms UInt8, -- Количество комнат
    floor UInt8, -- Этаж недвижимости
    description String DEFAULT '', -- Описание объекта недвижимости
    published_date DateTime DEFAULT '1970-01-01', -- Дата публикации (изменен тип)
    updated_date DateTime DEFAULT '1970-01-01', -- Дата обновления (изменен тип)
    seller_id UInt64, -- Идентификатор продавца
    seller_name_hash String, -- Хэш имени продавца
    company_name String DEFAULT '', -- Название компании
    company_id UInt64, -- Идентификатор компании
    property_type Enum8('flat' = 1, 'layout' = 2, 'house' = 3, 'room' = 4, 'townhouse' = 5, 'Unknown' = 6), -- Тип недвижимости
    category Enum8('living' = 1, 'Unknown' = 2), -- Категория недвижимости
    house_floors UInt8, -- Количество этажей в доме
    deal_type Enum8('Unknown' = 1, 'sale' = 2, 'lease' = 3, 'rent' = 4) DEFAULT 'Unknown', -- Тип сделки
    discount_status Enum8('Unknown' = 1, 'None' = 2, 'Active' = 3, 'Expired' = 4, 'discount_received' = 5) DEFAULT 'Unknown', -- Статус скидки
    discount_value Float64 DEFAULT 0, -- Значение скидки (изменен тип)
    placement_paid Bool DEFAULT False, -- Признак платного размещения (изменен тип)
    big_card Float64, -- Флаг большого карточного размещения (изменен тип)
    pin_color Bool, -- Признак цвета пина (изменен тип)
    longitude Float64, -- Долгота объекта недвижимости
    latitude Float64, -- Широта объекта недвижимости
    subway_distances Array(Float64), -- Расстояния до ближайших станций метро в порядке subway_names 
    subway_names Array(String), -- Названия ближайших станций метро
    photo_urls Array(String), -- Массив ссылок на фотографии объекта
    monthly_payment Decimal(18, 2) DEFAULT 0, -- Ежемесячный платеж
    advance_payment Decimal(18, 2) DEFAULT 0, -- Авансовый платеж
    auction_status Float64, -- Статус аукциона (изменен тип)
    uid UUID, -- Уникальный идентификатор записи (новое поле)
    platform_id UInt8, -- Идентификатор платформы размещения
    created_at DateTime, -- Время создания записи в ETL
    seller_type Enum8('DEVELOPER' = 1, 'AGENCY' = 2, 'OWNER' = 3, 'PRIVATE_AGENT' = 4, 'AGENT' = 5, 'UNKNOWN' = 6) DEFAULT 'UNKNOWN', -- Тип продавца
    flat_type Enum8('SECONDARY' = 1, 'NEW_FLAT' = 2, 'NEW_SECONDARY' = 3, 'UNKNOWN' = 4) DEFAULT 'UNKNOWN', -- Тип объекта недвижимости
    height Float64, -- Высота потолков (новое поле)
    area_rooms Float64, -- Площадь комнат (новое поле)
    previous_price Float64, -- Предыдущая стоимость (новое поле)
    renovation_offer String, -- Состояние ремонта (новое поле)
    subway_time Map(String, Tuple(String, Int32)), -- Время до ближайших станций метро (новое поле)
    balcony_type Enum8('BALCONY' = 1, 'LOGGIA' = 2, 'TWO_LOGGIA' = 3, 'BALCONY__LOGGIA' = 4, 'TWO_BALCONY' = 5, 'UNKNOWN' = 6) DEFAULT 'UNKNOWN', -- Тип 
    балкона (новое поле)
    window_view Enum8('YARD' = 1, 'YARD_STREET' = 2, 'STREET' = 3, 'UNKNOWN' = 4) DEFAULT 'UNKNOWN', -- Вид из окна (новое поле)
    built_year_offer UInt8, -- Год постройки (новое поле)
    building_state Enum8('UNFINISHED' = 1, 'HAND_OVER' = 2, 'UNKNOWN' = 3) DEFAULT 'UNKNOWN', -- Состояние здания (новое поле)
    type_house_offer Enum8('MONOLIT' = 1, 'BRICK' = 2, 'MONOLIT_BRICK' = 3, 'PANEL' = 4, 'WOOD' = 5, 'UNKNOWN' = 6) DEFAULT 'UNKNOWN' -- Тип дома (новое 
    поле)


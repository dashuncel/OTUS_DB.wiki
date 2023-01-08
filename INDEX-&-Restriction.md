# Индексы и ограничения

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-3958a238-7fff-5f2d-72eb-1456cfa82952"><div dir="ltr" style="margin-left:0pt;" align="left">
<h2>Запросы и ограничения</h2>
<p>
* В таблице указаны только триггерные ограничения. FK/check/Not null/Unique/PK и т.п. описаны на схеме данных ниже.
 
</p>

№ | Таблица | Название | Возможные запросы | Ограничения на поля таблицы* 
-- | -- | -- | -- | --
1 | person | Человек | Все запросы к данной таблице будут всегда джойниться со связанными с ней таблицами (студент, преподаватель, родитель, менеджер). Все возможные запросы перечислены в дочерних к person сущностях. | * RST-1.1 Возраст человека от 0 до 100 лет <br/>* RST-1.2 Возраст человека от 0 до 100 лет <br/>
2 | pupil | Ученик | * SL-2.1 Географическое распределение студентов <br/>* SL-2.2 Возрастные группы студентов <br/>* SL-2.3 Гендерное студентов распределение <br/>* SL-2.4 студенты одной группы  <br/> | * RST-2.1 ТК онлайн-образовательная платформа для школьников, возраст человека от 6 до 20 лет.<br/>
3 | teacher | Преподаватель | * SL-3.1 Географическое распределение преподавателей <br/>* SL-3.2 Возрастные группы преподавателей <br/>* SL-3.3 Распределение преподавателей по квалификациям <br/> | * RST-3.1 Должен быть старше 18 лет <br/>* RST-3.2 Должен иметь хотя бы одну подтвержденную квалификацию (связанную запись в таблице <br/>
4 | parent | Родитель | * SL-4.1 Выбор родителей с заданным количеством детей <br/> | * RST-4.1 Должен быть связан хотя бы с одним учеником  <br/>* RST-4.2 Должен быть старше своего ребенка минимум на 18 лет <br/>
5 | manager | Менеджер | * SL-5.1 Выбор менеджеров <br/> | * RST-5.1 Должен быть старше 18 лет <br/>
6 | pupil_order | Заказ | * SL-6.1 Объемы заказов за период в распределении по менеджерам <br/>* SL-6.2 Объемы заказов за период в распределении по студентам <br/>* SL-6.3 Объем неоплаченных/оплаченных заказов за период <br/> | * RST-6.1 Дата заказа >= связанного предложения (если есть связь, связь не обязательная) <br/>* RST-6.2 Дата заказа >= связанного предложения (если есть связь, связь не обязательная) <br/>
7 | supply | Предложение | * SL-7.1 Незакрытые предложения в распределении по менеджерам за период <br/> |  
8 | pupil_payment | Платеж | * SL-8.1 Объем принятых платежей за период <br/> | * RST-8.1 Карта платежа должна принадлежать person, для которого сделан связанный order <br/>
9 | lesson | Урок | * SL-9.1 Список уроков ученика за период <br/>* SL-9.2 Список уроков по преподавателю за период <br/>* SL-9.3 Расписание уроков <br/> | * RST-9.1 Дата урока >= текущей дате <br/>
10 | homework | Домашние работы | * SL-10.1 все домашние работы одного ученика <br/>* SL-10.2 домашние работы одной группы за период времени <br/>* SL-10.3 домашние работы, взятые на проверку одним преподавателем <br/> |  
11 | group | Группы | * SL-11.1 Список групп, действующих на дату  <br/>* SL-11.2 Список групп по факультету <br/> |  
12 | group_pupil | Состав группы | * SL-12.1 Список студентов группы <br/> |  
13 | department | Факультет | * SL-13.1 Список факультетов <br/>* SL-13.2 Список всех преподавателей, имеющих квалификацию работать на факультете <br/>* SL-13.3 Список обучающихся на факультете <br/> |  
14 | person_photo | Фото человека | * SL-14.1 Фото-галерея одного человека <br/> |  
15 | person_address | Адреса человека | * SL-15.1 Адреса одного человека<br/>* SL-15.2 Распределение учеников / преподавателей по регионам <br/> |  
16 | pupil_diploms | Дипломы студента | * SL-16.1 Дипломы одного студента  <br/> |  
17 | person_card | Карты человека | * SL-17.1 Список карт клиента  <br/> |  
18 | teacher_depart | Квалификация преподавателя | * SL-18.1 Компетенции преподавателей  <br/>* SL-18.2 Преподаватели без нагрузки с учетом компетенций  <br/> |  

</div></b><!--EndFragment-->

<h2>Схема данных и внешние ключи</h2>

<br/>

![Схема](https://drive.google.com/uc?export=view&id=1JCzJf4oemf06Je7WNPzh1yTWBKGoyAE7) <br/>

![Схема](https://drive.google.com/uc?export=view&id=1JCzJf4oemf06Je7WNPzh1yTWBKGoyAE7) <br/>

<br/>

<h2>Индексы</h2>

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-90dd09a4-7fff-196c-943a-d4bd3ce33491"><div dir="ltr" style="margin-left:-8.25pt;" align="left">

№ | Таблица | Индексы | Кардинальность полей
-- | -- | -- | --
1 | person | idx_primary_person (idperson) <br/>idx_names (last-name + first-name + patronymic) <br/>idx_birthdate (birthdate) <br/> | gender = 2Остальные поля  <= N
2 | pupil | idx_primary_pupil (idpupil) <br/>idx_people (idperson) <br/> |  
3 | teacher | idx_primary_teacher (idteacher)  <br/>idx_people (idperson)  <br/> |  
4 | parent | idx_primary_parent (idparent)  <br/>idx_people (idperson)  <br/> |  
5 | manager | idx_primary_manager (idmanager)  <br/>idx_people (idperson)  <br/> |  
6 | pupil_order | idx_primary (idmanager)  <br/>idx_people (idperson)  <br/> |  
7 | supply | idx_primary_supply (idsupply)  <br/> |  
8 | pupil_payment | idx_primary_payment (idpayment)  <br/> |  
9 | lesson | idx_primary_lesson (idlesson)  <br/>idx_group (idgroup + lessondate)  <br/>idx_teache (idteacher)  <br/> |  
10 | homework | idx_primary_homework (idhomework)  <br/> |  
11 | group | idx_primary_group (idgroup)  <br/> | iddepartment  [20..100] (соответствует кол-ву факультетов школы)
12 | group_pupil | idx_primary_grpupil (idgrppupil)  <br/> |  
13 | department | idx_primary_department (iddepartment)  <br/> |  
14 | person_photo | idx_primary_photo (idphoto)  <br/> |  
15 | person_address | idx_primary_address (idaddress)idx_region (town) | region = 80town > 1000street > 10000
16 | pupil_diploms | idx_primary_diploms (iddiploms) |  
17 | person_card | idx_primary_card (idcard)  <br/> |  
18 | teacher_depart | idx_primary_tdep (idteacher_depart)  <br/> | iddepartment  [20..100] (соответствует кол-ву факультетов школы)

</div><br /></b><!--EndFragment-->
</body>
</html>

</body>
</html>
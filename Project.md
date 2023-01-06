# Интернет сервис предоставления услуг репетиторов
## Требования к проекту
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-8226ea15-7fff-c5c8-9841-938dfd381644"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Реализуется образовательная платформа для реализации услуг репетиторов (наподобие tutoronline).&nbsp;</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Бизнес-требования:</span></p><ul style="margin-top:0;margin-bottom:0;padding-inline-start:48px;"><li dir="ltr" style="list-style-type:disc;font-size:11pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Занятия проводятся онлайн. За каждым преподавателем закреплена виртуальная комната на платформе. &nbsp;</span></p></li><li dir="ltr" style="list-style-type:disc;font-size:11pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Один преподаватель обучает единовременно только одного ученика  или одну группу. </span></p></li><li dir="ltr" style="list-style-type:disc;font-size:11pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Предполагается как групповой, так и индивидуальный формат обучения. Группа - это два и более ученика, единовременно изучающих один предмет у одного преподавателя.</span></p></li><li dir="ltr" style="list-style-type:disc;font-size:11pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Предполагается гибкая системы оплаты: по занятиям, пакетами. Скидка зависит от выбранного пакета и статуса ученика. Статус считается автоматически платформой либо корректируется вручную менеджером. &nbsp;</span></p></li><li dir="ltr" style="list-style-type:disc;font-size:11pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Реализуется система лояльности: чем больше куплено курсов через платформу, тем больше накопительная скидка</span></p></li><li dir="ltr" style="list-style-type:disc;font-size:11pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Оплата труда преподавателя осуществляется в % отношении от отработанных часов. Оклад не предполагается.</span></p></li><li dir="ltr" style="list-style-type:disc;font-size:11pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Оплата труда менеджера по продажам % от продаж. Оклад не предполагается.&nbsp;</span></p></li><li dir="ltr" style="list-style-type:disc;font-size:11pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Менеджер платформы работает на основании трудового договора с Платформой по фиксированной оплате труда.</span></p></li><li dir="ltr" style="list-style-type:disc;font-size:11pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Предполагается хранение персональных данных студентов.</span></p></li></ul><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Функциональные требования к задаче (требует декомпозиции, будет дорабатываться в процессе работы над проектом)</span></p><br /><div dir="ltr" style="margin-left:-2.25pt;" align="left">

Код требования | Описание требования
-- | --
ФТ-1 | Необходимо реализовать личный кабинет преподавателя. В личном кабинете преподавателя доступна следующая функциональность:Корректировка доступных для репетиторства часовКорректировка расписанияКорректировка резюме и профиля в целомРабота с отзывами, отправка отзывов на модерацияРасчет оплаты труда преподавателя (% от проведенных уроков)Проверка ДЗ учеников
ФТ-2 | Необходимо реализовать личный кабинет менеджера по продажам. В личном кабинете менеджера по продажам доступна следующая функциональность: Ведение воронки продажКорректировка расписания преподавателяКорректировка расписания ученикаРасчет оплаты труда менеджера (% от продаж)
ФТ-3 | Необходимо реализовать личный кабинет ученика. В личном кабинете ученика доступна следующая функциональность:Расписание ученикаПодбор преподавателяАнкетирование	ОплатаСписок проведенных занятий с записьюОтзыв, оценка пройд	енного занятияИнтерфейс для сдач	и ДЗ
ФТ-4 | Необходимо реализовать личный кабинет менеджера платформы. В личном кабинете менеджера платформы доступна следующая функциональность:Проверка и активация аккаунта преподавателяМодерация отзывовФормирование управленческой и финансовой отчетностиРабота с обращениями ученика и преподавателя
</div></b><!--EndFragment-->

<span style="font-size:11pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Нефункциональные требования</span></p><br /><div dir="ltr" style="margin-left:-2.25pt;" align="left">

Код требования | Описание требования
-- | --
НФТ-1 | Необходимо обеспечить 98% доступность микросервиса "Учебка" и 95% доступность микросервиса CRM в режиме круглосуточной работы.
НФТ-2 | Необходимо обеспечить одновременное подключение до 10000 сессий. 
НФТ-3 | Необходимо предусмотреть возможность отслеживать и предотвращать возможные сбои в системе: наличие логирования запросов к БД на создание и изменение записей, связанных с персональными данными студентов и их оплат. Должна быть реализована система оповещения о сбоях.
НФТ-4 | Необходимо заложить возможность географического масштабирования. На этапе MVP это 3 часовых пояса. В дальнейшем предполагаются клиенты со всех часовых поясов России и стран ближнего зарубежья.
НФТ-5 | Необходимая доступность данных "Учебки" - 2 года. 
</div></b><!--EndFragment-->
</body>
</html>

## ER-Diagram

[Ссылка](https://drive.google.com/uc?export=view&id=1TuvI2zRrunNcxoRtg6ymRbAFcVVOHvz5)<br/>

![ERD](https://drive.google.com/uc?export=view&id=1TuvI2zRrunNcxoRtg6ymRbAFcVVOHvz5)


<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-1baa327f-7fff-2e97-edfd-60e93bb79560"><h3 dir="ltr" style="line-height:1.38;margin-top:16pt;margin-bottom:4pt;"><span style="font-size:13.999999999999998pt;font-family:Arial;color:#434343;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Список сущностей</span>

Сущность | Назначение
-- | --
student | Учащийся
teacher | Преподаватель
parent | Родитель
payment | Платеж
packet | Пакет
lesson | Урок
subject | Предмет
homework | Домашняя работа
worktime | Рабочее время преподавателя
review | Отзыв
pipeline | Воронка продаж
measure | Мероприятие воронки продаж
manager | Менеджер
interview | Опрос
question | Вопрос из опроса
group | Группа
department | Отделение

</div></b><!--EndFragment-->
</body>
</html>

## Архитектура и выбор СУБД</br>
*(в процессе доработки)*

Предлагается реализовать 2 микросервиса: CRM и "учебка".
Для микросервиса "учебка" использовать документную СУБД MongoDB. Для CRM - реляционную СУБД PostgreSQL.
Поскольку в микросервисе "CRM" предполагается хранение персональных данных, необходимо развертывание локальной серверной инфраструктуры.

Предполагается **интеграция** со следующими внешними сервисами:
* Google Pay в части приема платежей через платформу от физлиц
* 1С:Бухгалтерия в части:
    + передачи принятых платежей от клиентов 
    + передача количества часов за период по преподавателям (расчет % ЗП Преподавателя)
    + Передача объема продаж Менеджеров по продажам (расчет % ЗП Менеджера)

## Рекомендации к использованию репликации
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
</head>
<body link="#0563C1" vlink="#954F72">
Исходя из расчета нагрузки и типа распределения запросов на базу (чтение 60%, запись 40%) необходимо Multimaster решение с 2 активными мастерами.     
Для построения сложных аналитических отчетов добавим еще один сервер реплику. В итоге получаем 3 сервера (multimaster with one slave).
</body>

</html>

[Репликация](https://drive.google.com/uc?export=view&id=1DKiRckdg-vIUx3ipRoqmDp_V5mtlUzlp)<br/>

![Репликация](https://drive.google.com/uc?export=view&id=1DKiRckdg-vIUx3ipRoqmDp_V5mtlUzlp)


## Рекомендации по резервированию БД

Для микросервиса "CRM", реализованного в СУБД PostgreeSQL предполагаются внепиковые периоды:
* 16.00 - 23.00 GMT с понедельника по пятницу
* 00.00 - 23.00 GMT суббота, воскресенье

Для микросервиса "Учебка", реализованного в СУБД MongoDb предполагаются внепиковые периоды:
* 20.00 - 23.00 GMT ежедневно

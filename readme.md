# Программ хангамжийн чанарын баталгаа ба туршилт - Лаб 11
B232270105 - Б.Хан-Эрдэнэ
<hr>

java -version:
```
java version "23.0.2" 2025-01-21
Java(TM) SE Runtime Environment (build 23.0.2+7-58)
Java HotSpot(TM) 64-Bit Server VM (build 23.0.2+7-58, mixed mode, sharing)
```

mvn -version:
```
Apache Maven 3.9.9 (8e8579a9e76f7d015ee5ec7bfcdc97d260186937)
Maven home: C:\Program Files\apache-maven-3.9.9
Java version: 23.0.2, vendor: Oracle Corporation, runtime: C:\Program Files\Java\jdk-23
Default locale: en_US, platform encoding: UTF-8
OS name: "windows 11", version: "10.0", arch: "amd64", family: "windows"
```
<hr>

## Эхний хэмжилт

```
>> Line Coverage (for mutated classes only): 25/25 (100%)
>> Generated 63 mutations Killed 17 (27%)
```

Line coverage нь нийт ажилласан кодыг илэрхийлнэ. Mutation coverage нь нийт үүсгэсэн мутантуудаас хэд нь тестүүд алдааг олж, мутантыг алсан хувыг илэрхийлнэ.

## Хэсэг A

|Мөр|Мутаци|Ангилал|Арга Хэмжээ|
|---|------|-------|-----------|
|20|`changed conditional boundary`|Тест дутуу, хилийн утга|Зааг утгын тест, аssertion нэмнэ, `-1`, `0`, `100`, `101` утгуудыг тус тусад нь шалгана|
|23|`replaced return value with ""`<br>`changed conditional boundary`<br>`removed conditional - true/false`|Тест дутуу, Буцаах утга / салаа / хилийн утга|Зааг утгын тест, аssertion нэмнэ, 90 → `"A"`; 89.99 → `"B"`-ийг баталгаажуулна|
|24|`changed conditional boundary`<br>`removed conditional - true/false`<br>`replaced return value with ""`|Тест дутуу, Буцаах утга / салаа / хилийн утга|Зааг утгын тест, аssertion нэмнэ, 80 → `"B"`; 79.99 → `"C"`-ийг баталгаажуулна|
|25|`changed conditional boundary`<br>`removed conditional - true/false`<br>`replaced return value with ""`|Тест дутуу, Буцаах утга / салаа / хилийн утга|Зааг утгын тест, аssertion нэмнэ,70 → `"C"`; 69.99 → `"D"`-ийг баталгаажуулна|
|26|`changed conditional boundary`<br>`removed conditional - true/false`<br>`replaced return value with ""`|Тест дутуу, Буцаах утга / салаа / хилийн утга|Зааг утгын тест, аssertion нэмнэ,60 → `"D"`; 59.99 → `"F"`-ийг баталгаажуулна|
|27|`replaced return value with ""`|Тест дутуу, Буцаах утга|Assertion нэмнэ, 0 болон 59.99 оноонд `"F"` буцаахыг шалгана|
|36|`Changed switch default to be first case`|Тест дутуу, Switch урсгал|Assertion нэмнэ, Анхдагч/тодорхойгүй оноон дахь GPA-г бүх дүнгийн хослолтоор шалгана|
|38|`Replaced double addition with subtraction`|Тест дутуу, Арифметик|Assertion нэмнэ, `B` үнэлгээний 3 оноог нь зөв нэмж тооцохыг шалгана|
|40|`Replaced double addition with subtraction`|Тест дутуу, Арифметик|Assertion нэмнэ, `D` үнэлгээний 1 оноог нь зөв нэмж тооцохыг шалгана|
|44|`replaced double return with 0.0d`|Тест дутуу, Буцаах утга|Assertion нэмнэ, голчийн хуваалт/дундаж утгыг тодорхой жишээнүүдээр шалгана|
|48|`changed conditional boundary`<br>`removed conditional - true/false`|Тест дутуу, Оролтын хязгаар / салаа|Зааг утгын тест, аssertion нэмнэ, `gpa = -0.01`, `gpa = 4.01`, `credits = -1`-д exception үүсэх, `0` ба `4`-ийг зөвшөөрөхийг шалгана|
|51|`removed equality check - true/false`|Тест дутуу, Сахилгын төлөвийн салаа|Assertion нэмнэ, `hasViolation=true` үед үргэлж 0, `false` үед энгийн дүрмээр тэтгэлэг олгохыг шалгана|
|52|`replaced int return with 0`<br>`changed conditional boundary`<br>`removed conditional - true/false`|Тест дутуу, Буцаах утга / хязгаар / салаа|Зааг утгын тест, аssertion нэмнэ, `(3.8,15)` = 100 ба нэг нэгж буурах/бадаг тохиолдлуудыг шалгана|
|53|`replaced int return with 0`<br>`changed conditional boundary`<br>`removed conditional - true/false`|Тест дутуу, Буцаах утга / хязгаар / салаа|Зааг утгын тест, аssertion нэмнэ, `(3.4,12)` = 70 ба хязгаарын өмнөх утгуудыг шалгана|
|54|`replaced int return with 0`<br>`changed conditional boundary`<br>`removed conditional - true/false`|Тест дутуу, Буцаах утга / хязгаар / салаа|Зааг утгын тест, аssertion нэмнэ, `(3.0,11)` = 50 ба 3.0-аас доош утгууд 0 болохыг шалгана|

- changed conditional boundary: хилийн утгад өөрчлөлт гарсныг олоогүй тул тест дутуу
- replaced return value with "": хоосон утга гаргахыг олоогүй учраас тест дутуу
- removed conditional - true/false: үргэлж true, эсвэл false утга буцаахад алдаа олоогүй тул тест дутуу
- Changed switch default to be first case: switch илэрхийлэлд хамгийн эхний утгыг үргэлж буцаах үед алдаа олоогүй тул тест дутуу
- Replaced double addition with subtraction: нэмэх үйлдлийг хасах үйлдлээр орлуулахад алдаа олоогүй тул тест дутуу
- replaced double return with 0.0d: үргэлж 0.0 буцаахад алдаа олоогүй тул тест дутуу
- replaced int return with 0: үргэлж 0 буцаахад алдаа олоогүй тул тест дутуу
- removed equality check - true/false: утга харьцуулалтад үргэлж true, эсвэл false утга буцаахад алдаа олоогүй тул тест дутуу

## Хэсэг B

Эхлэл:
```
>> Line Coverage (for mutated classes only): 25/25 (100%)
>> Generated 63 mutations Killed 17 (27%)
```

B1:
```
>> Line Coverage (for mutated classes only): 25/25 (100%)
>> Generated 63 mutations Killed 45 (71%)
```

B2:
```
>> Line Coverage (for mutated classes only): 25/25 (100%)
>> Generated 63 mutations Killed 63 (100%)
```

## Хэсэг C

`gpa >= 3.8`-г `gpa > 3.8` болгоход 1 тест унав.

Унасан тест: scholarship_returnsCorrectlyForBoundaryCases
Алдааны мөрийн тоо: ScholarshipcalculatorTest:100

### Equivalent мутант

Эх код:
```java
default:
    break;
```

Мутант:
```java
case "F":
    break;
default:
    break;
```

gpa()-д letterGrade() буцааж болох утгуудыг case-ээр бүрэн авч байгаа тул "F"-ийг шинэ case-аар тодорхойлох нь өмнөх default: break-тэй утгаараа ижил. Энэ мутант нь тестүүдийг унагаахад хүргэхгүй.

## Дүгнэлт

Энэ лабораторын хичээлээр эх кодыг бага зэрэгээр өөрчилж, үр дүнд бичсэн тест үнэхээр алдааг барьж авч байна уу эсэхийг шалгадаг PITest багажтай танилцав. 
Лабораторид хоёр төрлийн coverage тоо байсан; энэ нь line coverage ба mutation coverage байсан. Line coverage-нь нийт ажилласан кодын тоог илэрхийлэх бол mutation coverage нь PIT-н нийт үүсгэсэн мутантаас хэд нь баригдсан тоог илэрхийлнэ. Mutation score тестийн assertion-ийн чанар, мутацад хариу урвалуудыг ажиглан, тестийг илүү үнэн зөв тодорхойлох боломжтой.
AI-гаар тест бичүүлбэл автоматаар үүссэн тестүүдийг mutation score-оор шалган, сул талуудыг илрүүлэх хэрэгтэй. Үүгээр шаардлага хангасан, үнэхээр алдааг барьж чаддаг тестүүдийг AI-р бичиж болно.
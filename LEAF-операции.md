# Операции LEAF

|оп|смысл|приоритет|тип слева|тип справа|тип результата|
|:---:|------|:-----:|------:|:------|:---------:|
|**-**|инверсия|наивысший||INTEGER, REAL, COMPLEX|INTEGER, REAL, COMPLEX|
|**!**|умножение на _i_|наивысший||INTEGER, REAL|COMPLEX|
|**~**|логическое **НЕ**|наивысший||BOOLEAN, TRILEAN|BOOLEAN, TRILEAN|
|**+!**|приведение к комплексному числу _i_|высший|INTEGER, REAL|INTEGER, REAL|COMPLEX|
|**-!**|приведение к комплексному числу _-i_|высший|INTEGER, REAL|INTEGER, REAL|COMPLEX|
|**^** |возведение в степень|высокий|INTEGER, REAL, COMPLEX|INTEGER, REAL, COMPLEX|INTEGER, REAL, COMPLEX|
|**\***|умножение|выше среднего|INTEGER, REAL, COMPLEX|INTEGER, REAL, COMPLEX|INTEGER, REAL, COMPLEX|
|**/**|деление|выше среднего|INTEGER, REAL, COMPLEX|INTEGER, REAL, COMPLEX|REAL, COMPLEX|
|**//**|целочисленное деление|выше среднего|INTEGER|INTEGER|INTEGER|
|**%**|остаток от целочисленного деления|выше среднего|INTEGER|INTEGER|INTEGER|
|**&**|логическое **И**|выше среднего|BOOLEAN, TRILEAN|BOOLEAN, TRILEAN|BOOLEAN, TRILEAN|
|**+**|сложение|средний|INTEGER, REAL, COMPLEX, CHAR, STRING|INTEGER, REAL, COMPLEX, CHAR, STRING|INTEGER, REAL, COMPLEX, CHAR, STRING|
|**-**|вычитание|средний|INTEGER, REAL, COMPLEX|INTEGER, REAL, COMPLEX|INTEGER, REAL, COMPLEX|
|**\|**|логическое **ИЛИ**|средний|BOOLEAN, TRILEAN|BOOLEAN, TRILEAN|BOOLEAN, TRILEAN|
|**=**|равно|низкий|ATOM, BOOLEAN, TRILEAN, INTEGER, REAL, COMPLEX, CHAR, STRING|ATOM, BOOLEAN, TRILEAN, INTEGER, REAL, COMPLEX, CHAR, STRING|ATOM, BOOLEAN, TRILEAN, INTEGER, REAL, COMPLEX, CHAR, STRING|
|**#**|неравно|низкий|ATOM, BOOLEAN, TRILEAN, INTEGER, REAL, COMPLEX, CHAR, STRING|ATOM, BOOLEAN, TRILEAN, INTEGER, REAL, COMPLEX, CHAR, STRING|ATOM, BOOLEAN, TRILEAN, INTEGER, REAL, COMPLEX, CHAR, STRING|
|**<**|меньше|низкий|INTEGER, REAL, COMPLEX, CHAR, STRING|INTEGER, REAL, COMPLEX, CHAR, STRING|INTEGER, REAL, COMPLEX, CHAR, STRING|
|**<=**|меньше или равно|низкий|INTEGER, REAL, COMPLEX, CHAR, STRING|INTEGER, REAL, COMPLEX, CHAR, STRING|INTEGER, REAL, COMPLEX, CHAR, STRING|
|**>**|больше|низкий|INTEGER, REAL, COMPLEX, CHAR, STRING|INTEGER, REAL, COMPLEX, CHAR, STRING|INTEGER, REAL, COMPLEX, CHAR, STRING|
|**=>**|больше или равно|низкий|INTEGER, REAL, COMPLEX, CHAR, STRING|INTEGER, REAL, COMPLEX, CHAR, STRING|INTEGER, REAL, COMPLEX, CHAR, STRING|
|**\ident**|инфиксный вызов|низкий|любой тип|любой тип|любой тип|
|**IS**|проверка типа|низкий|ANY|идентификатор типа, ATOM|TRILEAN|
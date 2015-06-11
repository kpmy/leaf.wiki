# Сложные типы

## Ассоциативные массивы
     
    VAR m MAP OF INTEGER, STRING

    TYPE
        TypedMap MAP OF INTEGER, STRING
        
        TypedMapWithMethods MAP OF INTEGER, STRING WITH
			FindKey PROCEDURE
				THIS m TypedMapWithMethods
				IN key STRING
			END
		END
        
		MapWithFieldsAndMethods MAP WITH
			oddCount- INTEGER
			keyCount INTEGER
			PushFront PROCEDURE
				THIS l ListWithMethods
				IN item INTEGER
           END			
		END

Технически, все предопределенные "поля" это всего лишь элементы определенного типа. 
## Списки

    VAR l LIST OF INTEGER

    TYPE
        List LIST OF INTEGER
        
        StaticList LIST 3 OF INTEGER
        
        StaticMatrix LIST 3, 3 OF INTEGER
        
        ListWithMethods LIST OF INTEGER WITH
           oddCount- INTEGER
           
           PushFront PROCEDURE
              THIS l ListWithMethods
              IN item INTEGER
           END
        END
Технически, список с "методами" и "полями" это MAP замаскированный под LIST.
 
## Множества

    VAR s SET OF INTEGER
    
    TYPE
        Set SET OF INTEGER
        
        PredefinedSet SET OF INTEGER WITH
            0..31, -1
        END
Для SET не нужны методы и поля, так как это скорее математическое понятие. Для них определен набор базовых операций, некоторые встроенные функции. Остальное может быть реализовано в виде инфиксного вызова процедуры.

## Указатели
	
	VAR x POINTER TO INTEGER
	VAR z POINTER TO MAP OF INTEGER, STRING

	TYPE 
		PointerToList POINTER TO LIST OF INTEGER

		List LIST OF INTEGER
		
		PList POINTER TO List
	
## Обобщенные 
	
	VAR x ANY
	VAR m ANYMAP
	VAR l ANYLIST
	VAR p ANYPTR 
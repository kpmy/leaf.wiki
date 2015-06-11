# Сложные типы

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

## Множества

    VAR s SET OF INTEGER
    
    TYPE
        Set SET OF INTEGER
        
        PredefinedSet SET OF INTEGER WITH
            0..31, -1
        END

## Ассоциативные массивы
     
    VAR m MAP OF INTEGER, STRING

    TYPE
        TypedMap MAP OF INTEGER, STRING
        
        TypedMapWithMethods MAP OF INTEGER, STRING WITH
         
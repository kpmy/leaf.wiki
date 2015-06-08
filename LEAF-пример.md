Версия языка 2015-06-04

	MODULE Phonebook ["repo" : "none"]
		
		IMPORT Errors, Log := ConsoleLog
		
		CONST
			One*
			Two*
			Three*
			
		CONST
			count* = 45
			real = 0.1
			hello* = "Hello, world!"
			hello2 = 'Hello, world!'
		
		TYPE
			Item* POINTER TO NodeDesc
			ItemDesc* MAP 
				depth* INTEGER
				name* STRING
				phone* STRING
				tags* SET OF ATOM
					One; Two; Three
				END
				type- ATOM
				parent- List
				Update- PROCEDURE
					THIS item Item
				END
			END
			
			List* POINTER TO LIST OF Item
				
				Contains- PROCEDURE 
					THIS list List
					IN item Item
					OUT contains BOOLEAN
					PRE item # NIL
				END
				
				CreateAndAdd- PROCEDURE
					THIS list List
					OUT item Item
					POST item # NIL
					POST item.parent = list
				END
				
			END
			
		PROCEDURE Contains
			THIS list List
			IN item Item
			OUT contains BOOLEAN
			PRE item # NIL
			VAR i INTEGER
		BEGIN
			i := 0
			WHILE i<LEN(list) & ~contains DO
				contains := list[i] = item
				INC(i)
			END
		END Contains
		
		PROCEDURE CreateAndAdd
			THIS list List
			OUT item Item
			POST item # NIL
			POST item.parent = list
			VAR idx INTEGER
		BEGIN
			idx := LEN(list);
			RESIZE(list, LEN(list)+1)
			list[idx] := (NewItem list)
		END CreateAndAdd
		
		PROCEDURE Remove
			THIS list List
			IN item Item
			PRE item#NIL 
			PRE item.parent = list
			POST ~(list.Contains item) && item.parent = NIL
		BEGIN
			REMOVE(list, item)
			item.parent = NIL
		END Remove
		
		PROCEDURE Update 
			THIS item Item
		BEGIN
			HALT(Errors.notImplemented)
		END Update
		
		PROCEDURE NewItem
			IN parent List
			OUT i Item	
			PRE parent # NIL
			POST i # NIL & i.parent = parent
		BEGIN
			NEW(i)
			i.parent = parent
			i.Update = Update
		END NewItem
				
		PROCEDURE NewList
			OUT l List
			POST l#NIL
		BEGIN
			NEW(l)
			l.Contains = Contains
			l.CreateAndAdd = CreateAndAdd
			l(MAP).SET(Delete, Remove)
		END NewList
		
		PROCEDURE Init
			VAR l List; i Item
		BEGIN
			NewList(l)
			l.CreateAndAdd(i)
			i.name := "Moses"
			i.phone := "223322"
			i.tags := {One, Three}
			i(MAP).ITEM(surname, "Go Down")
			Log.String(i.name + " " + i.surname)
			i.tags := i.tags + {Two}
			i.Update;
		END Init
		
	BEGIN
		DO(Init)
	END Phonebook.
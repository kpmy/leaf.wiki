# LEAF язык программирования
## РБНФ схема

Identifier := letter {digit | letter}.

IdentifierDef := Identifier ["*" | "+" | "-"]

DelimiterQuant := ";" | newline.

Delimiter := DelimiterQuant {DelimiterQuant}.

SeparatorQuant := " " | tab.

Separator := SeparatorQuant {SeparatorQuant}.

Expression := SimpleExpression [Relation SimpleExpression].

SimpleExpression := ["+" | "-"] Term {AddOp Term}.

Term := Factor {MulOp Factor}.

Factor := Designator | number | character | string | NIL | Set | "(" Expression ")" | "~" Factor.

Set := "{" [Element {"," Element}]"}".

Element := Expression [".." Expression].

Relation := "=" | "#" | "<" | "<=" | ">" | ">=" | "IN" | "IS".

AddOp := "+" | "-" | "|".

MulOp := " * " | "/" | "//" | "%" | "&".

Designator := Qualident {"." Identifier | "[" ExprList "]" | "^" | "(" Qualident ")" | "(" [ExprList] ")"}.

ExprList := Expression {"," Expression}.

Qualident := [Identifier "."] Identifier.

AtomDecl := IdentifierDef.

ConstDecl := AtomDecl | (IdentifierDef Separator Expression).
```plantuml
@startuml

left to right direction
actor "Funcionário" as A1
actor "Gerente" as A2

rectangle "Sistema de Loja de Conveniência"{

usecase "Registrar venda" as uc1
usecase "Registrar Estoque" as uc2
usecase "Registrar Novos Produtos" as uc3
usecase "Gerar relatório de Vendas do Dia" as uc4

usecase "Aplicar cupom" as uc5
usecase "Logar no Sistema" as uc6
}

A2 --> A1
A1 -- uc1
A1 -- uc2

A2 -- uc3
A2 -- uc4


uc1 ..> uc6 :<<include>>
uc2 ..> uc6 :<<include>>
uc3 ..> uc6 :<<include>>
uc4 ..> uc6 :<<include>>
uc1 <.. uc5 :<<extends>>



 

@enduml
```
````
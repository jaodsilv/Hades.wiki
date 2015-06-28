**Geral**

1. Arrumar o menu para emissão de notas não quebrar (arrumar o fluxo/barra de progresso)
1. Refatoração: Falecido e Contratante devem ser Pessoas
1. Colocar 'não' como padrão para os sim/nãos da tela de falecido
1. Botão voltar não está funcionando
1. Botão cancelar não está funcionando
1. Mudar as rotas para dar fetch (tirar a id do endereço)
1. Fazer uma tela de erro bonitinha

-------

**Login**

1. Bootstrap it

-----------

**Filtro**

1. O footer sobrepõe a caixa de seleção quando resolução é baixa

-----------


**Contratante**

1. RG -> órgão emissor
1. CEP -> trazer informações
1. CPF -> trazer informações
1. Validar cpf -> temos função para o front, **__falta para o back__**
1. A rotina que busca a pessoa pelo cpf não está funcionando; arrumar
1. Fazer o registro da pessoa que for buscado no banco ser atualizado (não pode inserir um novo) – uma pessoa pode mudar o nome (ou seja, um CPF pode ter o nome associado alterado)
1. Fazer questionamento quanto a e-mail
1. Transformar primeiras letras de campos em maiúsculas

-----------

**Cadastro de falecido / Dados Óbito**

1. Verificar CPF válido
1. Typo {masculino}
1. CEP
1. Campo IA opção ignorar
1. Nº benefício
1. Dados dos pais -> Filiação
1. Nome "ignora" nos pais ou checkbox ignora
1. Falecido, não salvar os campos de info
1. Endereço dos pais
1. Tab final leva pro botão
1. Mudar ordem da data
1. PROAIM - 8 ou 9 dígitos
1. CRM - Busca
1. **_Datas:_** saída de óbito está sem futuro
1. Hora **_prevista_** para sepultamento

-----------------

**Escolha de produtos**

1. Remoção local falecimento -> erro (contrário)
1. Véu/flores - são opções a partir da escolha do enfeite

------

**Pagamento**

1. Tela de pagamento: restringir parcelamento até 3x
1. Tela de pagamento: quando seleciona 'dinheiro', continua tendo a opção de bandeira, tem que desabilitar
1. Colocar máscara para o dinheiro
1. Valores não estão somando
1. x do row de pagamento não está alinhado
1. Colocar o x vermelho
1. Fazer o cálculo do valor restante e valor total
1. Quando criar um novo pagamento, os campos têm que vir vazios (por enquanto está repetindo os campos de cima)
1. Limitar o número de rows de pagamentos
1. Não deixar ficar com uma row de pagamentos sem preencher os campos (pedir para preencher ou excluir)
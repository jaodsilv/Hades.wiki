**Geral**

1. Arrumar o menu para emissão de notas não quebrar (arrumar o fluxo/barra de progresso)
2. Refatoração: Falecido e Contratante devem ser Pessoas
3. ~~Colocar 'não' como padrão para os sim/nãos da tela de falecido~~
4. Botão voltar não está funcionando
5. Botão cancelar não está funcionando
6. Mudar as rotas para dar fetch (tirar a id do endereço)
7. Fazer uma tela de erro bonitinha

-------

**Login**

1. Bootstrap it

-----------

**Filtro**

1. O footer sobrepõe a caixa de seleção quando resolução é baixa

-----------


**Contratante**

1. RG -> órgão emissor
2. ~~CEP -> trazer informações~~
3. ~~CPF -> trazer informações~~
4. Validar cpf -> temos função para o front, **__falta para o back__**
5. ~~A rotina que busca a pessoa pelo cpf não está funcionando; arrumar~~
6. Fazer o registro da pessoa que for buscado no banco ser atualizado (não pode inserir um novo) – uma pessoa pode mudar o nome (ou seja, um CPF pode ter o nome associado alterado)
7. Fazer questionamento quanto a e-mail (checkbox "tem e-mail")
8. Transformar primeiras letras de campos em maiúsculas (Automaticamente)

-----------

**Cadastro de falecido / Dados Óbito**

1. ~~Verificar CPF válido~~
2. ~~Typo {masculino}~~
3. ~~CEP - Buscar dados dos correios~~
4. ~~Campo IA opção ignorar~~
4. ~~Travar campo idade~~
5. Nº benefício (travar se a opção "não" for selecionada)*(doing)
6. ~~Dados dos pais -> Filiação~~
7. Nome "ignora" nos pais ou checkbox ignora, para ignorar o nome caso necessario
8. Falecido, não salvar os campos de info, se os pais forem falecidos (ele já trava, mas queremos não salvar se já tiver algo escrito)
9. Endereço dos pais (precisa adicionar os campos se o cliente quiser mesmo)
10. Tab final leva pro botão (esta levando para o cancelar)
11. ~~Mudar ordem da data~~
12. PROAIM - 8 ou 9 dígitos
13. CRM - Busca
14. ~~**_Datas:_** saída de óbito está sem futuro~~
15. ~~Hora **_prevista_** para sepultamento~~

-----------------

**Escolha de produtos**

1. Remoção local falecimento -> erro (contrário)
2. Véu/flores - são opções a partir da escolha do enfeite

------

**Pagamento**

1. ~~Tela de pagamento: restringir parcelamento até 3x~~
2. ~~Tela de pagamento: quando seleciona 'dinheiro', continua tendo a opção de bandeira e parcelamento, tem que desabilitar~~
3. Colocar máscara para o dinheiro
4. Valores não estão somando
5. x do row de pagamento não está alinhado
6. Colocar o x vermelho
7. Fazer o cálculo do valor restante e valor total
8. Quando criar um novo pagamento, os campos têm que vir vazios (por enquanto está repetindo os campos de cima)
9. Limitar o número de rows de pagamentos
10. Não deixar ficar com uma row de pagamentos sem preencher os campos (pedir para preencher ou excluir)
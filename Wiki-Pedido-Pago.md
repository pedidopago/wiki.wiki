Bem-vindo(a) a wiki do Pedido Pago!

# Orientações gerais 
## Fluxo de desenvolvimento ideal

1. CS/ Mngt/ Marketing: Mapeamento de uma necessidade de nosso cliente (consumidor, gestor, etc..)
2. Eng. Requisitos: especificações adicionais, maiores detalhamentos
3. Design: Construção de wireframe para solucionar esta necessidade
4. Design: Construção da tela em alta fidelidade e completar a lib com demais componentes
5. Front: Proposta de API para servir a tela
6. Eng. Requisitos: mapeamento dos micro-serviços envolvidos, detalhamento das lógicas e informações necessárias, definição de testes
7. Back: Modelar os dados, programar a lógica de negócio e atender as APIs
8. Front: Construir a tela através dos componentes da lib
9. Front: consumir as APIs para trazer as funcionalidades da tela
10. Eng. Requisitos: controle de qualidade, verificação dos testes
11. CS/ Mngt/ Marketing: comunicação com os clientes da funcionalidade entregue, preparar videos explicativos, etc..

# Interfaces do E-commerce

# Interfaces Administrativas
## Financeiro
### Relatórios

"But I must explain to you how all this mistaken idea of denouncing pleasure and praising pain was born and I will give you a complete account of the system, and expound the actual teachings of the great explorer of the truth, the master-builder of human happiness. No one rejects, dislikes, or avoids pleasure itself, because it is pleasure, but because those who do not know how to pursue pleasure rationally encounter consequences that are extremely painful. Nor again is there anyone who loves or pursues or desires to obtain pain of itself, because it is pain, but because occasionally circumstances occur in which toil and pain can procure him some great pleasure. To take a trivial example, which of us ever undertakes laborious physical exercise, except to obtain some advantage from it? But who has any right to find fault with a man who chooses to enjoy a pleasure that has no annoying consequences, or one who avoids a pain that produces no resultant pleasure?"

Links úteis:

Fluxograma:

Tela em alta fidelidade: https://www.figma.com/file/rCk1QpC3pAklZQDrH2qwlV/Painel-Financeiro?node-id=29%3A1058

Sugestão de API:

Swagger (staging): https://swagger.com/pedidopago/financeiro/relatorio

Parent issue:

> [Tela de relatório financeiro da interface administrativa](https://github.com/pedidopago/planning/issues/620)

Related issue: 

> [Proposta de API para servir tela de relatório financeiro](https://github.com/pedidopago/pp-website/issues/21)
>
> [Relacionar as rotas para tela de relatório financeiro](https://github.com/pedidopago/api/issues/394)

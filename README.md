# Razão Bike - sistema de gestão para oficina e loja de bicicletas

Aplicação web para administrar a rotina de uma bicicletaria: pedidos de serviço, clientes, estoque de peças, contas a pagar e receber e equipe, tudo em um só painel.

**App ao vivo:** https://razao-bike-flow.base44.app

---

## Sobre o projeto

A Razão Bike atende ciclistas urbanos , esportistas e de lazer, e divide a operação entre a **oficina** ( serviços ) e a **loja** ( peças e acessórios ). O sistema foi desenhado a partir dessa rotina:

- registrador o que entra no escritório e em que pé está cada serviço;
- saber quanto cada ordem rende e o que ainda falta receber;
- não ficar sem peça de reposição frequente ( câmaras de ar, correntes, pastilhas );
- separar despesas fixa de variável para enxergar o resultado real do mês;
- pagar folhas, encargos e obrigações trabalhistas.

  Interface 100% em português do Brasil, pensada primeiro para o celular (o mecânico consulta na bancada) e igualmente confortável no desktop.

  ---

  ## Módulos

  ### Painel ( `/ `)
  Visão financeira do mês: resultado ( receita menos despesas ), total recebido, total pago, valores a receber e a pagar, variação em relação ao mês anterior, gráficos de fluxo de caixa dos últimos 6 meses, ordens abertas na oficina, próximos vencimentos e alertas de ordem atrasada, peça abaixo do mínimo e conta vencida.

  ### Ordens de serviço ( `/ordens`)
  - Cadastro com cliente, tipo de serviço, descrição, dados de entrada, prazo de entrega, responsável e observações.
  - Composição de valor: mão de obra, peças e desconto, com cálculo total.
  - Andamento por status: orçamento, em andamento, aguardando peça, concluída, entregue e cancelado.
  - Filtros por status e busca por cliente ou número da OS.
  - Página detalhes ( `/ordens/:id`) com a cobrança: **Pix copia e cola** ou **boleto interno**, e o botão de marcar como recebido, que lança automaticamente a receita no financeiro.

    ### Clientes ( `/clientes`)
    Cadastro com nome, telefone, e-mail, CPF/CNPJ, cidade, endereço, bicicleta e observações. Busca por nome, bicicleta ou telefone, edição e exclusão.

    ### estoque ( `/estoque`)
    Peças e materiais com código, categoria, quantidade, estoque mínimo, preço de custo e de venda. Entrada e saída rápida de uma unidade direto na lista, destaques de itens abaixo do mínimo e indicadores de itens cadastrados,  valor em estoque e itens a repor.

### Contas a pagar e receber (`/financeiro`)
Lançamentos de receita e despesa, classificados por natureza ( fixa ou variável ), categoria, vencimento, status ( pendente ou pagamento ), dados de pagamento e forma de pagamento. Totais de recebido, pago, a receber e a pagar.

### Equipe ( `/funcionarios`)
Ficha do funcionário com cargo, departamento, salário base, dados de admissão, situação ( ativo, férias, afastado, desligado ), vale transporte, vale refeição e dependentes. A tela também calcula a folha do mês com encargos ( FGTS, INSS, provisões de 13º e férias ) e lista as obrigações legais com os vencimentos correspondentes.

---

## Cobrança: Pix e Boleto

**Pix copia e cola** é gerado no padrão EMV do Banco central ( BR Code ), com chave, nome do recebedor, cidade, valor, identificador da ordem e CRC16 calculado no navegador. O código pode ser copiado e pago em qualquer aplicativo de banco.

**Boleto interno** é um documento de cobrança da própria loja: gera linha digitável e código de barras ( padrão FEBRABAN de 44 posições ) para impressão e controle. Não é registrado no banco, então não é compensado automaticamente pela instituição financeira.

A chave Pix e os dados do recebedor ficam em `src/lib/pix.js` . Para cobrar a verdade, é necessário conectar um banco ou meio de pagamento.

---

## Tecnologia

| Camada | O que foi usado |
| --- | --- |
| Front - end | React 19 + [ TanStack start ](https://transtack.com/start) ( rotas por arquivo, rederização no servidor ) , JavaScript |
| Estilo | Tailwind CSS, componentes [ shadcn/ui ](https://ui.shadcn.com/ ) e ícones Lucide |
| Gráficos | Tabelas |
| Backend, banco e hospedagem | [ Basse44 ](https://base44.com ) - autorização, entidades com regras de acesso por registro e implantação na borda |

Identidade visual: azul `#0057FF` e laranja `#FF6B00` , tipografia Bricolage Grotrsque ( títulos ) e Manrope ( texto ) .

---

## Estrutura do projeto

```
src/
|-- rotas/
| |--_authed.jsx # portão de login das páginas internas
| |--_autenticado/
| | |-- index.jsx # painel
| | |-- pedidos.index.jsx # lista de pedidos de serviço
| | |-- ordens.$ordemId.jsx # detalhe da OS + cobrança
| | |-- clientes.jsx
| | |-- estoque.jsx
| | |-- financeiro.jsx
| | |-- funcionarios.jsx
| |-- login.jsx `register.jsx ` forgot-password.jsx
| |-- reset-password.jsx `mfa.jsx
| |--__root.jsx # documento HTML e provedores
|-- componentes/
| |-- layout/ # sidebar, cabeçalho mobile, navegação inferior
| |-- dashboard/ # cartões e gráficos do painel
| |-- pedidos/ `clientes/ `estoque/ `financeiro/ `funcionais/
| |-- ui/ # shadcn/ui
|-- lib/
| |-- pix.js # Código BR + CRC16
| |-- boleto.js # linha digitável e código de barras
| |-- dashboard.js # cálculos do painel
| |-- format.js # moeda e dados em pt-BR
| |-- constantes.js # rótulos e núcleos de status
|-- index.css # tokens de cor, tipografia e importados
base44/entidades/ # esquemas das coisas e regras de acesso
```

---

## Modelo de dados

| Entidade | papel |
| --- | --- |
| `Cliente`| Cadastro de clientes e suas bicicletas |
| `Ordemserviço`| Serviços de escritório, valores, situação e pagamento |
| `Peca` | Estoque de peças e materiais |
| `Lancamento` | Contas a pagar e receber ( receitas/despesas ) |
| `Funcionario` | Equipe, cargas e dados de folha |
| `Usuario` | usuários do sistema ( invisíveis na plataforma ) | 

Cada registro é visível para quem o criou e para administradores, definido nas regras dse acessa ( RLS ) de cada entidade em `base44/entidades/` . Para que uma equipe inteira possa verificar os mesmos dados, os funcionários precisam ser cadastrados como administradores em **App Users** ; caso contrário o acesso apenas por convite.

---

## Rodando localmente

```bash
npm ci
login base44 # uma vez por máquina
link base44 # uma vez por clone de repositório
base44 dev # backend + aplicativo juntos
```

## Construir e publicação

```bash
npm run build # gera dist/client (assets) + dist /server (worker)
base44 deploy # ou público pelo editor da base44
``

---

## Observações

- Os dados que aparecem no app são de demonstração ( clientes, ordens, peças, lançamentos e oficiais fictícios ) .
- O boleto é um documento interno de cobrança, sem registro bancário.
- Nenhuma chave secreta ou credencial fica neste repositório: autenticação, o banco e os segredos são gerenciados ela plataforma base44.



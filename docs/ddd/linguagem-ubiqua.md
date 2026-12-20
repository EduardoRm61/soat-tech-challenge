# Contextos delimitados e linguagem ubíqua

Oficina mecânica | Documentação de domínio | Versão inicial — 12/12/2026

## Objetivo

Registrar o vocabulário compartilhado entre especialistas do negócio e desenvolvedores, explicando as responsabilidades de cada contexto delimitado e seus agregados. A linguagem ubíqua deve ser usada nas conversas, requisitos, testes e código, respeitando o significado de cada termo dentro do contexto.

## Mapa da modelagem atual

Ordem de serviço (core) — Diagnóstico; Orçamento; Execução da OS.

Estoque — Item de Estoque.

Catálogos — Serviço; Peça e Insumo.

Atendimentos — Cliente e Veículo.

## Como interpretar

Contexto delimitado: fronteira em que um modelo e seu vocabulário têm significado próprio. Agregado: conjunto de objetos de domínio tratado como unidade de consistência, com uma raiz responsável pelas invariantes. Comando: intenção de realizar uma ação. Evento de domínio: fato ocorrido no negócio. Política: reação a um evento.

## 01 / Ordem de serviço (core)

Contexto central da oficina: acompanha a avaliação do veículo, a proposta ao cliente e a execução do reparo.

### Agregados identificados

Diagnóstico — registra a avaliação técnica. Orçamento — representa a proposta comercial e seu ciclo de aprovação. Execução da OS — controla a realização dos serviços autorizados.

### Linguagem ubíqua

| Termo | Definição proposta |
| --- | --- |
| Diagnóstico | Avaliação técnica dos problemas e necessidades do veículo. |
| Problema identificado | Falha ou condição observada durante a avaliação. |
| Serviço necessário | Trabalho indicado para solucionar um problema. |
| Orçamento | Proposta de serviços, peças, quantidades e valores. |
| Aprovação do orçamento | Aceite do cliente para os serviços propostos. |
| Reprovação do orçamento | Recusa da proposta pelo cliente. |
| Ordem de serviço (OS) | Registro que organiza e acompanha o trabalho autorizado. |
| Execução da OS | Realização dos serviços previstos na ordem. |
| Reparo | Intervenção realizada no veículo. |
| Finalização da OS | Encerramento do trabalho conforme os critérios definidos. |

### Limites e pontos de validação

Validar quando diagnóstico, orçamento e OS podem ser alterados. Uma regra discutida anteriormente é liberar a execução somente após aprovação e confirmação da reserva integral das peças; sua aplicação e exceções precisam ser formalizadas.

## 02 / Estoque

Controla a disponibilidade física e as quantidades comprometidas para os reparos. É um contexto de apoio proposto.

### Agregados identificados

Item de Estoque — controla as quantidades de uma peça ou insumo. Nome alternativo em discussão: Estoque de Peça.

### Linguagem ubíqua

| Termo | Definição proposta |
| --- | --- |
| Item de Estoque | Registro de controle de quantidade de um item identificado no catálogo. |
| Estoque físico | Quantidade existente fisicamente no estoque. |
| Quantidade disponível | Quantidade que pode ser comprometida para novas operações. |
| Quantidade reservada | Quantidade comprometida com uma necessidade de serviço. |
| Reserva de peça | Comprometimento de determinada quantidade para uso futuro. |
| Liberação de reserva | Desfaz o comprometimento e restaura a disponibilidade. |
| Entrada de estoque | Acréscimo de quantidade física. |
| Baixa de estoque | Redução da quantidade física por consumo ou saída. |
| Estoque insuficiente | Condição em que a disponibilidade não atende à quantidade solicitada. |
| Estoquista | Responsável pelas operações de controle de estoque. |

### Limites e pontos de validação

Validar se reservas são totais ou parciais, como são canceladas e em que momento ocorre a baixa. Reserva não é sinônimo de consumo físico. Não permitir saldo negativo é uma invariante candidata, não uma regra confirmada pelo diagrama.

## 03 / Catálogos

Mantém os cadastros de referência utilizados no diagnóstico, orçamento e execução. É um contexto de apoio proposto.

### Agregados identificados

Serviço — representa um tipo de serviço cadastrado. Peça e Insumo — representa os itens de referência utilizados nos reparos.

### Linguagem ubíqua

| Termo | Definição proposta |
| --- | --- |
| Catálogo de serviços | Conjunto de tipos de serviços que a oficina disponibiliza. |
| Serviço | Tipo de trabalho que pode ser solicitado ou executado. |
| Peça | Componente utilizado na manutenção ou substituição de partes do veículo. |
| Insumo | Material utilizado durante a execução de um serviço. |
| Catálogo de peças e insumos | Conjunto de itens cadastrados para uso nas operações da oficina. |
| Cadastro | Inclusão de uma referência no catálogo. |
| Alteração cadastral | Atualização das características de uma referência. |
| Exclusão cadastral | Retirada de uma referência conforme as regras de negócio. |

### Limites e pontos de validação

O catálogo define o que é uma peça ou serviço; não controla, por si só, a quantidade física disponível. Validar se peça e insumo compartilham identidade e regras suficientes para permanecer no mesmo agregado, e como tratar itens já utilizados em orçamentos.

## 04 / Atendimentos

Mantém as informações de clientes e veículos necessárias para iniciar e identificar o atendimento da oficina. É um contexto de apoio proposto.

### Agregados identificados

Cliente e Veículo — nome do agregado apresentado no diagrama; sua fronteira ainda precisa ser validada.

### Linguagem ubíqua

| Termo | Definição proposta |
| --- | --- |
| Cliente | Pessoa ou organização atendida pela oficina. |
| Veículo | Bem identificado que será avaliado ou reparado. |
| Cadastro de cliente | Registro das informações necessárias para identificar o cliente. |
| Cadastro de veículo | Registro das informações necessárias para identificar o veículo. |
| Vínculo cliente–veículo | Relação entre um cliente e um veículo atendido. |
| Atendimento | Interação inicial que identifica a necessidade de serviço do cliente. |

### Limites e pontos de validação

Validar se cliente e veículo possuem ciclos de vida independentes e se um veículo pode trocar de proprietário. Caso tenham invariantes independentes, avaliar a divisão em dois agregados. O documento mantém o agregado original, sem alterar a modelagem.

### Uso compartilhado dos termos

Atendimentos identifica cliente e veículo; Catálogos fornece referências de serviços e peças; Ordem de serviço organiza o trabalho; Estoque controla a disponibilidade e as reservas. Essas responsabilidades são uma proposta de integração, não um contrato técnico definitivo.

---
layout: default
title: "A página de um registo"
parent: Registos
nav_order: 2
translated_from: 5f0fddbb6e89419e624a7e39d98c4767d15231af
---

# A página de um registo
{: .no_toc }

Separadores, ambientes de execução que o nomeiam, e o seu teste
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Separadores

A página de um registo mostra os passos da sua caixa de diálogo como separadores, mais os ambientes de execução que o nomeiam:

| Separador | O que contém |
|---|---|
| Detalhes | O **Nome**, o que o `registry` de um ambiente de execução indica, a **Descrição**, o **Endereço** e a **Verificação TLS**, depois **Ativado** |
| Credenciais | A **Credencial** com que inicia sessão, uma credencial de Ligações > Credenciais do tipo **Registo de contentores**, ou nenhuma para um registo público |
| Usado por | Os ambientes de execução enviados para ele, com a contagem no separador, consulte [Usado por](#used-by) |

Cada separador tem o seu próprio endereço, como `/settings/registries/<id>/used-by`, por isso uma ligação ou um marcador abre-o. A pesquisa da linha
do título filtra todos os separadores de uma vez. Um registo guardado num [repositório git](../repositories/config-as-code.html) mostra esse
repositório no topo do seu separador **Detalhes**.

**Ativado** e **Verificação TLS** são campos como os outros: marcam a página como alterada e são escritos por **Guardar**. No separador
**Credenciais**, **Adicionar credencial** cria uma nova credencial do tipo **Registo de contentores** e escolhe-a. Uma palavra-passe ou token
nunca volta a ser mostrado depois de guardado: altere-o na credencial.

---

## Usado por

O separador **Usado por** lista os ambientes de execução do Designer cujo `registry` nomeia este registo.

Uma linha abre esse ambiente de execução no Designer. Quando não há nenhum, o separador diz
**Nenhum ambiente de execução é enviado para este registo**. Enquanto lista algum, o registo não pode ser eliminado.

---

## Testar ligação e Eliminar

Os botões no canto superior direito atuam sobre o registo tal como está guardado.

**Testar ligação** envia um pedido à API v2 do registo, `https://<host>/v2/`, com o utilizador e a palavra-passe ou token da sua credencial.
A um registo que pede um token, é pedido primeiro um com esse acesso. Sem credencial, basta um registo que
responda à sua API. A mensagem diz **Ligação &lt;name&gt; correta**, ou porque falhou: `the registry refused the login`, ou
`the registry needs a login: choose its credential`. Com a **Verificação TLS** desligada, o certificado não é verificado.

**Eliminar** pergunta primeiro, depois elimina o registo e volta à lista. É recusado enquanto um ambiente de execução o nomear,
nomeando cada um. A sua credencial mantém-se em **Ligações > Credenciais**. Ao lado deles, **Guardar** guarda os separadores Detalhes e Credenciais.

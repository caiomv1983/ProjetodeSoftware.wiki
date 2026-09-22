# N1 — Especificação do Cenário do Projeto (Storyboard) — 10%

**Caso de uso:** Assinar Plano de Refeições
**Ator principal:** Assinante · **Ator secundário:** Operadora de Cartão de Crédito
**Ferramenta de prototipação:** protótipo navegável em HTML (telas em alta fidelidade, 390×844, clicáveis em sequência) — equivalente a um protótipo Figma, exportado para imagens estáticas abaixo.

---

## 1. Visão geral do fluxo (caminho feliz)

O storyboard cobre integralmente o **Fluxo Principal** do documento de análise (passos 1 a 32), dividido em 10 telas sequenciais:

| # | Tela | Passos do Fluxo Principal cobertos |
|---|------|-------------------------------------|
| 1 | Informar celular | 1 |
| 2 | Confirmar código SMS | 2–4 |
| 3 | Escolher plano | 5–6 |
| 4 | Preferências alimentares | 7–9 |
| 5 | Selecionar pratos principais | 10–12 |
| 6 | Selecionar acompanhamentos | 13–15 |
| 7 | Selecionar sobremesas | 16–18 |
| 8 | Resumo do pedido + endereço de entrega | 19–22 |
| 9 | Pagamento | 23–27 |
| 10 | Confirmação da assinatura | 28–32 |

Cada tela representa exatamente um estado do sistema descrito no enunciado — nenhuma tela mistura decisões de negócio que o documento trata separadamente, o que facilita rastrear a implementação (N2) de volta à especificação.

---

## 2. Sequência de navegação (caminho feliz)

```mermaid
flowchart LR
    T1[1. Celular] --> T2[2. Código SMS]
    T2 --> T3[3. Planos]
    T3 --> T4[4. Preferências]
    T4 --> T5[5. Pratos Principais]
    T5 --> T6[6. Acompanhamentos]
    T6 --> T7[7. Sobremesas]
    T7 --> T8[8. Resumo + Endereço]
    T8 --> T9[9. Pagamento]
    T9 --> T10[10. Confirmação]
```

*(GitHub renderiza Mermaid nativamente em páginas de Wiki — não precisa de imagem para este diagrama.)*

---

## 3. Telas detalhadas

### Tela 1 — Informar celular
**Objetivo:** iniciar a assinatura identificando o assinante (passo 1).
**Elementos:** campo "Número de celular" preenchido, botão primário "Enviar código por SMS".
**Ação do usuário:** confirma o número e avança.

<img width="780" height="1688" alt="01-Celular" src="https://github.com/user-attachments/assets/c2878339-ed96-4d50-bfa6-de72e2bccf7f" />



### Tela 2 — Confirmar código SMS
**Objetivo:** validar a identidade do assinante (passos 2–4).
**Elementos:** campo de código de 6 dígitos, texto indicando o número para o qual o SMS foi enviado, link "Reenviar código".
**Ação do usuário:** digita o código recebido e confirma.
**Observação:** o fluxo alternativo FA1 (código inválido, até 3 tentativas) será tratado na N2, no Diagrama de Sequência e no código — o storyboard mostra apenas o caminho feliz.

<img width="780" height="1688" alt="02-Codigo" src="https://github.com/user-attachments/assets/f037bdce-a864-426f-be5c-03aef29d5fcb" />

### Tela 3 — Escolher plano
**Objetivo:** apresentar os planos disponíveis com quantidade de refeições, periodicidade e valor (passo 5) e capturar a escolha (passo 6).
**Elementos:** 3 cartões de plano (Semanal / Quinzenal / Mensal), o plano escolhido destacado visualmente.
**Ação do usuário:** seleciona o plano Quinzenal e confirma.

<img width="780" height="1688" alt="03-Planos" src="https://github.com/user-attachments/assets/4977a213-96b8-4154-8928-3e1e800595f1" />

### Tela 4 — Preferências alimentares
**Objetivo:** registrar a preferência que vai filtrar o cardápio nas telas seguintes (passos 7–9).
**Elementos:** 3 cartões de preferência (Tradicional / Vegetariana / Sem lactose).
**Ação do usuário:** seleciona "Tradicional" e continua.

<img width="780" height="1688" alt="04-Preferencias" src="https://github.com/user-attachments/assets/ff7540f9-615e-4f2c-b111-fa3e8d8e521b" />

### Tela 5 — Pratos principais
**Objetivo:** exibir o cardápio filtrado pela preferência e permitir a seleção até o limite do plano (passos 10–12).
**Elementos:** lista de pratos com indicador de seleção e contador "2 de 10 refeições selecionadas".
**Ação do usuário:** seleciona os pratos principais desejados.
**Observação:** o fluxo alternativo FA2 (limite excedido) será tratado na N2.

<img width="780" height="1688" alt="05-PratosPrincipais" src="https://github.com/user-attachments/assets/68e7baa4-db68-461b-aa81-a195b5f1e5d5" />

### Tela 6 — Acompanhamentos
**Objetivo:** complementar o pedido (passos 13–15).

<img width="780" height="1688" alt="06-Acompanhamentos" src="https://github.com/user-attachments/assets/1d7094f2-7b47-4b63-9556-10ec4ee8e1d0" />

### Tela 7 — Sobremesas
**Objetivo:** finalizar a composição do pedido (passos 16–18).

<img width="780" height="1688" alt="07-Sobremesas" src="https://github.com/user-attachments/assets/bac8464a-59c5-4a03-a11a-14c6f6f43863" />

### Tela 8 — Resumo do pedido + endereço de entrega
**Objetivo:** apresentar a composição completa do pedido e capturar o endereço (passos 19–22).
**Elementos:** cartão-resumo do pedido, campos de endereço preenchidos.

<img width="780" height="1688" alt="08-ResumoEndereco" src="https://github.com/user-attachments/assets/8b04a8f3-e59b-4317-93f4-94604b345e9b" />

### Tela 9 — Pagamento
**Objetivo:** apresentar o valor total e capturar os dados de pagamento, disparando a autorização com a Operadora de Cartão de Crédito (passos 23–27).
**Elementos:** valor total em destaque, campos de cartão (mascarados).
**Observação:** o fluxo alternativo FA3 (pagamento não autorizado, com nova tentativa) será tratado na N2.

<img width="780" height="1688" alt="09-Pagamento" src="https://github.com/user-attachments/assets/4145fbd5-b046-4047-b7a5-21e148d5134b" />

### Tela 10 — Confirmação da assinatura
**Objetivo:** confirmar a ativação da assinatura com plano, refeições, endereço, previsão de entrega e protocolo (passos 28–32).

<img width="780" height="1688" alt="10-Confirmacao" src="https://github.com/user-attachments/assets/4e151f8b-62dd-4569-9393-f7e7cab6dd20" />

---

## 4. Rastreabilidade com o Diagrama de Classes de Domínio (N1)

Cada tela alimenta diretamente uma classe de domínio que será detalhada na página **N1 — Diagrama de Classes de Domínio**:

- Telas 1–2 → `Assinante`
- Tela 3 → `Plano`
- Tela 4 → `PreferenciaAlimentar`
- Telas 5–7 → `Prato`, `Pedido`
- Tela 8 → `Endereco`, `Pedido`
- Tela 9 → `CartaoCredito`
- Tela 10 → `Assinatura`
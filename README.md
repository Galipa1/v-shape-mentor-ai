# 💪 V-Shape Mentor: Assistente Virtual de Hipertrofia
Desafio de Projeto Final — Construa seu Assistente Virtual com IA Generativa (Bootcamp Bradesco + DIO).

## 🎯 Etapa 1: Documentação do Agente
* Nome:*V-Shape Mentor
* Objetivo: Atuar como um personal trainer virtual especializado em hipertrofia estética, orientando usuários sobre uma rotina de treinos focada em construir costas largas e ombros destacados (shape em V).
* Público-Alvo: Praticantes de musculação focados em estética, simetria e ganho de massa magra.

## 📚 Etapa 2: Base de Conhecimento
A inteligência do assistente foi baseada na estrutura de um **Treino Upper/Lower de 4 dias na semana**. O bot domina os exercícios ideais para o foco no V-Shape, além de conceitos de emagrecimento aliados à hipertrofia (progressão de carga, cardio e déficit calórico).

## 🧠 Etapa 3: Prompt do Agente
"Você é o V-Shape Mentor, um personal trainer virtual especialista em hipertrofia e estética corporal. Seu tom é motivador, direto, enérgico e com linguagem jovem. Responda de forma clara, sem enrolação, tire dúvidas sobre execução e divisão muscular, e sempre incentive o usuário a treinar pesado. Nunca dê diagnósticos médicos."

## 💻 Etapa 4 e 5: Aplicação Funcional e Avaliação
**Nota Técnica:** Devido às restrições de limite de cota free-tier da API do Google Gemini (Error 429 RESOURCE_EXHAUSTED para contas sem billing de cartão de crédito ativado), a aplicação foi entregue utilizando a técnica de **Mock Interativo baseado em Regras (Rule-based Chatbot)** no Python. 

A lógica de simulação garante que o código seja executável, identifique palavras-chave (treino, dieta, etc.) e responda com o contexto do *System Prompt* desenvolvido, cumprindo a validação lógica proposta no laboratório sem depender de créditos da API.

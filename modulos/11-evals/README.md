# Módulo 11 — Evals (Avaliação de Prompts, RAGs e Agentes)

## 🎯 Objetivo
Sair do "teste no olhômetro" (*vibe checking*) e medir objetivamente a qualidade do seu sistema de IA com um dataset versionado, graders automáticos e comparação entre versões.

## 📱 Vídeos Curtos
- 🇺🇸 [What Are AI Evals? LLM Evals Explained (Part 1/7)](https://www.youtube.com/shorts/csfGtLtg3-o)
- 🇺🇸 [Explaining AI Evals (Answer Key, Grader, Report Card)](https://www.youtube.com/shorts/H6oR3tVYDdM)
- 🇺🇸 [AI Evals Explained: How to Test LLM Apps Before You Ship](https://www.youtube.com/shorts/8tIfyLK1NsY)
- 🇺🇸 [AI Evals Explained for QA Engineers — in 60 Seconds](https://m.youtube.com/shorts/mSIzcnaa7Tk)

## 🎓 Cursos Gratuitos
- [Introduction to evals — Claude Academy](https://academy.claude.com/courses/introduction-to-evals)
- [AI Evals Email Course (17 aulas grátis) — Hamel Husain & Shreya Shankar](https://ai.hamel.dev/eval-course)
- [AI Evaluations Clearly Explained in 50 Minutes (YouTube)](https://www.youtube.com/watch?v=uiza7wp1KrE)
- [Evaluating AI Agents — DeepLearning.AI](https://www.deeplearning.ai/courses/evaluating-ai-agents)

## 🛠️ Mini-Projeto (3h)
1. Partindo de [`eval_dataset.example.json`](./eval_dataset.example.json), crie 20 casos reais (incluindo 5 pegadinhas/fora de escopo) para seu projeto do Módulo 6 ou Módulo 10.
2. Combine checks determinísticos (código) + LLM-as-a-Judge binário (`PASS`/`FAIL`) calibrado em 10 exemplos revisados por você.
3. Faça uma melhoria no prompt ou chunking e compare a taxa de aprovação `v1 vs. v2`.

## ✅ Critério de Conclusão ("Done")
- [ ] Dataset com 20 casos versionado.
- [ ] Relatório comparativo provando melhoria de `v1` para `v2` sem regressão.

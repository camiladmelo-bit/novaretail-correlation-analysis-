# novaretail-correlation-analysis-
# NovaRetail+ | Análise correlacional do comportamento de clientes

Análise exploratória de 15.000 clientes de uma plataforma de e-commerce da América Latina (2024), para responder:

> **Quais fatores do comportamento do cliente estão mais fortemente associados à renda anual gerada?**

⚠️ **Escopo:** a análise é correlacional e exploratória. Ela identifica associações, **não prova causalidade**.

## Principais achados

1. **Compras mensais e renda (r = 0,967):** relação quase mecânica. Os 30,4% de clientes com renda zero são exatamente os que não compraram no mês. É uma consequência da métrica, não um insight de negócio.
2. **Visitas e gasto em publicidade têm associação fraca com a renda:** `visitas_mes` (Pearson 0,337; Spearman 0,321) e `gasto_publicidade_direcionada` (0,197; 0,185). As duas variáveis são colineares entre si (r = 0,58), o que impede separar o efeito de cada uma.
3. **Clientes premium abandonam menos e geram mais renda, sem comprar mais vezes:**

   | Grupo | Renda média | Compras/mês | Taxa de abandono |
   |---|---|---|---|
   | Premium | 44,58 | 1,22 | 4,4% |
   | Não premium | 35,30 | 1,20 | 16,8% |

   Não é possível afirmar que a assinatura cause esses resultados (viés de autosseleção).
4. **Perfil e segmentos não explicam a renda:** `idade`, `nivel_renda` e `satisfacao` têm correlação próxima de zero (≤ 0,056), e a renda média é praticamente igual entre dispositivos e regiões.

## Recomendações de negócio

* Focar em converter os clientes sem compra (30,4%), em vez de monitorar compras como se fossem um achado.
* Testar em experimento o retorno do gasto em publicidade antes de ampliar o investimento.
* Testar, de forma controlada, ofertas de assinatura premium para reduzir abandono.
* Não priorizar clientes por idade, renda estimada, dispositivo ou região.

## Métodos

| Tipo de relação | Técnica |
|---|---|
| Numérica x numérica | Correlação de Pearson e Spearman |
| Binária x numérica | Correlação ponto bisserial |
| Categórica x categórica | V de Cramér |

Visualizações: heatmap de correlação, pairplot e scatterplots dos pares-chave.

Pearson e Spearman deram resultados muito próximos (diferença máxima de 0,016), então os zeros e a assimetria de `renda_anual` não distorceram de forma relevante a correlação linear.

## Dataset

* **Fonte:** dataset fornecido pelo curso (`novaretail_comportamento_clientes_2024.csv`)
* **Tamanho:** 15.000 linhas e 12 colunas, sem valores nulos
* **Variável-alvo:** `renda_anual` (receita anual gerada pelo cliente para a empresa)

| Coluna | Descrição |
|---|---|
| `id_cliente` | Identificador único |
| `idade` | Idade do cliente |
| `nivel_renda` | Renda anual estimada do cliente |
| `visitas_mes` | Visitas ao app/site no mês |
| `compras_mes` | Compras realizadas no mês |

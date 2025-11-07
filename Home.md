# 🏠 Visão Geral do Projeto

Este projeto tem como objetivo avaliar o desempenho da **API de Pedidos** sob diferentes níveis de carga, identificando gargalos e garantindo estabilidade do backend.

### 🎯 Objetivos
- Validar o tempo de resposta da API sob carga crescente.
- Identificar limites de desempenho e gargalos.
- Garantir que o tempo de resposta esteja dentro dos thresholds definidos.

### 🧰 Ferramentas
- Node.js
- K6
- Mochawesome
- GitLab CI/CD (para execução automatizada)

---

# ⚙️ Execução dos Testes

### 🧩 Pré-requisitos
- Node.js instalado
- K6 instalado globalmente (`npm install -g k6`)

### 🚀 Comandos de Execução

```bash
# Executar teste de login com dashboard
K6_WEB_DASHBOARD=true k6 run tests/load_login_critical.test.js

# Exportar relatório em JSON
k6 run --out json=results.json tests/load_login_critical.test.js


---

### 🧪 **Cenarios-de-Teste.md**

```markdown
# 🧪 Cenários de Teste

| Endpoint | Tipo | Usuários | Threshold | Duração | Status |
|-----------|------|-----------|------------|----------|---------|
| `/api/login` | Carga | 120 | p(95)<1000 | 2m | ✅ |
| `/api/pedidos` | Estresse | 500 | p(95)<2000 | 3m | ⚠️ |

### 📋 Dados de Entrada
- Login com usuários válidos e inválidos.
- Pedidos com diferentes quantidades de itens.

### 📈 Thresholds usados

```js
export const options = {
  thresholds: {
    http_req_failed: ['rate<0.05'],       // Máximo 5% de falhas
    http_req_duration: ['p(95)<1000'],    // 95% abaixo de 1s
  },
};


---

### 📊 **Analise-de-Resultados.md**

```markdown
# 📊 Análise de Resultados

### Indicadores
- **Tempo médio:** 420ms ✅  
- **Falhas sob carga alta:** 22% ⚠️  
- **Gargalo:** Banco de dados em memória.

### Conclusão
A API apresenta bom desempenho médio, porém instabilidade sob carga alta.  
Recomenda-se migrar para um banco persistente e ajustar o ramp-up.

### Próximos Passos
- Implementar monitoramento com Prometheus + Grafana.
- Rodar testes em ambientes de staging e produção.

---

# 🧠 Boas Práticas de Performance

- Evite testar APIs com bancos em memória — use persistentes.
- Sempre defina thresholds no `options` do K6.
- Use `sleep(1)` entre requisições para simular comportamento humano.
- Automatize a coleta de métricas com Prometheus + Grafana.
- Monitore CPU, memória e logs do servidor durante os testes.

---

# 🧩 Estrutura do Projeto

/tests
├── load_login_critical.test.js
├── load_pedido.test.js
├── results/
│ └── html-report.html
├── README_PERFORMANCE.md
└── utils/


### Descrição
- **tests/** → scripts de teste K6.
- **results/** → relatórios HTML e JSON.
- **utils/** → funções auxiliares e geradores de dados.
- **README_PERFORMANCE.md** → guia principal do projeto.

---

# 🧾 Histórico de Testes

| Data | Endpoint | Resultado | Observações |
|-------|-----------|------------|--------------|
| 07/11/2025 | `/api/login` | ✅ 78% sucesso | Instabilidade sob carga |
| 08/11/2025 | `/api/pedidos` | ⚠️ 60% sucesso | Melhorar ramp-up |

### Ambiente
- CPU: Intel i5
- RAM: 8GB
- Banco: Em memória

---

# 📄 Créditos

- **Autor:** Flavio Silva  
- **Função:** QA / Analista de Testes Automatizados  
- **Ferramentas:** Node.js, K6, Mochawesome, GitLab CI/CD  
- **Última atualização:** 07/11/2025

---



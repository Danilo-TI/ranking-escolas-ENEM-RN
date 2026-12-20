# 📊 Ranking das Escolas do RN — ENEM 2025

Pipeline em **Python puro** (sem dependências externas) desenvolvido para processar os microdados do ENEM 2025 no Rio Grande do Norte, aplicar filtros de consistência estatística e gerar uma página web interativa com o ranking das instituições de ensino.

![Prévia do Ranking das Escolas](review.png)


## 🎯 Sobre o Projeto e Decisões Técnicas

Este projeto percorre um ciclo de Engenharia e Análise de Dados: leitura de bases brutas heterogêneas, tratamento de valores nulos, cruzamento relacional (*join*), filtragem amostral e geração dinâmica de visualização.

### Principais melhorias e critérios aplicados:
* **Filtro de Relevância Estatística (`MIN_ALUNOS = 10`):** Escolas com poucos participantes podem apresentar médias distorcidas (muito altas ou muito baixas devido a uma amostra pequena). Seguindo boas práticas de divulgação educacional, o script filtra e mantém apenas instituições com pelo menos **10 alunos com notas válidas**.
* **Tratamento de Dados Heterogêneos:** Integração entre arquivos com codificações e delimitadores distintos (`latin1` separado por `;` nos resultados e `utf-8` separado por `,` no catálogo de escolas).
* **Tratamento de Faltosos:** Candidatos ausentes nas provas têm notas registradas como `None`, evitando que zeros artificiais puxem a média da escola para baixo.
* **Junção Relacional (Join):** Cruzamento entre os microdados de desempenho e o cadastro oficial de escolas utilizando a chave única `CO_ESCOLA`.


## 💡 Principais Descobertas (Insights)
* **Perfil do topo do ranking:** 
As médias das escolas privadas estão bem a frente das escolas públicas. A escola pública com a maior média é o IFRN campos mossoró com  média de 629.7 na 31º posição. 
A redação é a matéria que tende a puxar a média das notas para cima.

* **Impacto do corte amostral:** A aplicação do filtro mínimo de 10 alunos removeu distorções causadas por escolas com pouquíssimos candidatos, tornando a comparação entre redes de ensino mais consistente.
* **Desempenho por área:** A prova de Redação apresenta as notas mais altas do ranking, enquanto Matemática e Ciências da Natureza concentram as maiores diferenças entre as redes pública e privada.


---

## 📁 Estrutura de Pastas

```text
projeto/
├── main.ipynb                             # Script principal de ETL e geração do HTML
├── template_escolas.html                # Template base da interface web
├── escolas_rn.html                      # Página final gerada automaticamente
└── microdados/
    ├── Microdados_ENEM_2025_RN.csv      # Base de notas dos participantes (RN)
    └── Catalogo_Escolas_RN.csv          # Catálogo com nomes e dependências das escolas
```

---

## 🛠️ Como Executar Localmente

### Pré-requisitos
* **Python 3.10+** instalado (utiliza apenas a biblioteca padrão: `csv`, `json`, `webbrowser`, `pathlib` e `statistics`).

### Passo a passo
1. Clone este repositório para a sua máquina:
   ```bash
   git clone https://github.com
   cd M-dias-das-escolas-Enem-RN
   ```
2. Certifique-se de que os arquivos CSV estejam dentro da pasta `microdados/` com os nomes indicados na estrutura acima.
3. Execute o script principal:
   ```bash
   python main.py
   ```
4. O terminal exibirá a quantidade de escolas válidas processadas, criará o arquivo `escolas_rn.html` e o abrirá automaticamente no navegador padrão.

*(Para alterar o corte mínimo de participantes por escola, basta ajustar a constante `MIN_ALUNOS` no início do arquivo `main.py`).*




![Prévia do Ranking das Escolas](preview.png)

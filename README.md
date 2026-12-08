# SIRAS — Sistema de Interpretação e Recomendação Agronômica de Solo

Trabalho de Conclusão de Curso — Bacharelado em Ciência da Computação
Universidade de Passo Fundo · 2026

**Autor:** Igor Zanette · **Orientador:** Prof. Rafael Rieder

> 📄 **[Ler o artigo final (PDF)](trabalho_de_conclusao/artigo_final_siras_REVISADO.pdf)** ·
> 🎞️ [Apresentação da defesa (PowerPoint)](trabalho_de_conclusao/apresentacao_siras.pptx)

---

## Sobre

Sistema especialista baseado em regras que interpreta análises químicas e físicas de solo,
recomenda calagem e adubação e estima a aptidão edáfica de culturas, segundo o **Manual de
Calagem e Adubação para os estados do Rio Grande do Sul e de Santa Catarina** (CQFS-RS/SC,
11ª edição, 2016). Cobre 61 culturas e grupos de culturas.

Cada número do laudo vem acompanhado da regra e da tabela do Manual que o produziram.

Diferencial em relação às ferramentas existentes: integra, a partir de **uma análise individual
de solo**, a recomendação de manejo e a estimativa de aptidão — combinação não encontrada nos
sistemas disponíveis para o contexto do RS.

## Executando

Requisito único: **Python 3.12 ou superior**.

```bash
py run.py            # Windows
python3 run.py       # Linux e macOS
```

`run.py` cria o ambiente virtual, instala as dependências, sobe o servidor em
<http://127.0.0.1:5000> e abre o navegador. Não é preciso ativar venv nem rodar `pip`.

| Comando | O que faz |
|---|---|
| `py run.py` | sobe o servidor e abre o navegador |
| `py run.py testes` | bancada rápida |
| `py run.py completa` | bancada completa, as duas camadas |
| `py run.py validar` | confere a base de conhecimento contra os schemas |
| `py run.py parar` | encerra o servidor, quando o Ctrl+C não chega |
| `py run.py limpar` | apaga `.venv`, caches e saídas geradas |

Quem tiver `make` pode usar os mesmos atalhos pelo [`Makefile`](Makefile), que só chama o
`run.py`. A lógica mora num lugar só porque `make` não vem instalado no Windows, e Python
tem de estar na máquina de qualquer jeito.

Para encerrar, `Ctrl+C`. Se o terminal não entregar o sinal — acontece no Git Bash
(MinTTY) com programas nativos do Windows —, abra outra janela e rode `py run.py parar`,
que encerra pelo processo que está escutando na porta e não depende de sinal nenhum.

O host é fixo em `127.0.0.1`: o SIRAS roda local e offline, sem banco de dados, sem
autenticação e sem chamada de rede. O fluxo é de três telas — cultura, análise de solo e
laudo —, a análise pode cobrir vários talhões num documento só, e o laudo sai em cores para a
tela ou em A4 preto e branco para impressão.

## Organização

A raiz tem duas metades. Se o arquivo descreve o **sistema**, está em `siras/`; se descreve o
**trabalho sobre o sistema**, está em `trabalho_de_conclusao/`.

```
SIRAS/
├── run.py  Makefile
├── siras/                   # a implementação
│   ├── siras/               #   o pacote Python
│   ├── dados/               #   a base de conhecimento, em JSON
│   ├── testes/              #   a suíte e os casos com gabarito
│   ├── scripts/             #   utilitários de validação e de geração
│   └── docs/                #   decisões, especificação e artes de origem
└── trabalho_de_conclusao/   # proposta, artigo, protocolos e roadmap
```

| Dentro de `siras/` | |
|---|---|
| `siras/dominio/` | Entidades do domínio (análise, cultura, laudo) |
| `siras/conhecimento/` | Carregamento e validação da base |
| `siras/motor/` | Motor de inferência — as regras SE-ENTÃO |
| `siras/relatorio/` | Montagem do laudo |
| `siras/web/` | Camada web (Flask) |
| `siras/validacao/` | Apuração da concordância com o oráculo |
| `dados/` | Tabelas do Manual, por grupo de cultura, mais o catálogo de mercado |
| `testes/casos/` | Casos de teste e valores de referência (o oráculo) |
| `docs/` | Índice em [`siras/docs/README.md`](siras/docs/README.md) |

| Dentro de `trabalho_de_conclusao/` | |
|---|---|
| [`proposta/`](trabalho_de_conclusao/proposta/) | A proposta aprovada |
| [`artigo_final/`](trabalho_de_conclusao/artigo_final/) | O artigo final |
| [`artigo_final/figuras/`](trabalho_de_conclusao/artigo_final/figuras/) | As figuras do artigo (Figma) |
| [`validacao/`](trabalho_de_conclusao/validacao/) | Protocolo e procedimento do oráculo |
| [`usabilidade/`](trabalho_de_conclusao/usabilidade/) | Protocolo e questionário do teste com usuários |
| [`processo/`](trabalho_de_conclusao/processo/) | Roadmap e convenções de trabalho |

## Estado

**Implementação concluída.** Motor, aplicação web, laudo e tabelas do Manual estão prontos; o
estado de cada etapa está no
[roadmap](trabalho_de_conclusao/processo/roadmap.md), e cada decisão não óbvia tem um registro
em [`siras/docs/decisoes/`](siras/docs/decisoes/).

Medido em 11/10/2026:

| | Resultado |
|---|---|
| Concordância da recomendação | 25/25 = 100% · IC 95% de Wilson [86,7%; 100,0%] |
| Conformidade da aptidão | 88/88 = 100% em classe e em fator |
| Suíte | 5391 testes na camada completa, 2679 na rápida |

O limite inferior do intervalo passou os 80% que a hipótese H₁.₁ declara.

**Em andamento:** avaliação de usabilidade e comparação com ferramenta existente (sprints S5 e
S6). **Pendente de terceiros:** recrutamento dos participantes (P8 no roadmap).

**A implementação encerrou em 12/10/2026**, no prazo definido pelo orientador, e a versão
avaliada está na tag `congelamento-v1`. Daí em diante, só testes com usuários e redação do
artigo.

## Ferramentas de desenvolvimento

O trabalho utilizou ferramentas de IA generativa como apoio, sob orientação e revisão do autor,
entre abril e dezembro de 2026:

- **Claude** (Opus 5.5 e Fable 5.2, Anthropic), via Claude Code: arquitetura, implementação do
  código e das bancadas de teste e validação, transcrição inicial das tabelas do Manual para
  JSON, figuras do artigo (conector do Figma) e revisão do texto;
- **GPT 6 Astra** (OpenAI): elementos visuais da interface (logotipos, cena 3D de solos,
  alternativas de design);
- **Gemini** (3.1 Pro, Google): apoio à busca de referências bibliográficas.

Os **dados agronômicos** tiveram transcrição inicial assistida e foram **conferidos manualmente
pelo autor**, tabela a tabela, contra a publicação original, conforme registrado em
[`siras/docs/especificacao/mapa-do-manual.md`](siras/docs/especificacao/mapa-do-manual.md). Os
**valores de referência** dos casos de teste (oráculo) e os gabaritos de conformidade foram
calculados à mão pelo autor, sem IA. A declaração formal, nos termos da IN nº 03/2026/PROACAD/UPF,
está em [`trabalho_de_conclusao/declaracao_ia/`](trabalho_de_conclusao/declaracao_ia/).

## Aviso

O SIRAS é uma ferramenta de apoio à decisão e não substitui a responsabilidade técnica de
profissional habilitado na emissão de recomendações oficiais de correção e adubação.

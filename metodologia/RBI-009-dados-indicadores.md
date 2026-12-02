# RBI-009 — Dicionário de indicadores, fontes e gestão de dados
Versão 1.0 | 02/12/2026 | Catálogo inicial; não contém séries coletadas.

## Indicadores essenciais

| ID | Indicador | Unidade/definição operacional | Fonte candidata |
|---|---|---|---|
| D01 | Valor adicionado industrial e manufatureiro | R$ ou moeda local em volume encadeado/preços constantes; distinguir indústria total e transformação | IBGE SCN/CNT, UNIDO, WDI |
| D02 | Participação da manufatura no PIB | % do PIB a preços correntes; declarar denominador e conceito | IBGE, WDI, UNIDO |
| D03 | Produção física | Índice de volume, base e ajuste sazonal; taxas mês/mês, ano/ano e acumuladas | IBGE PIM-PF, UNIDO |
| D04 | Emprego industrial | Pessoas e % do emprego total, horas trabalhadas, formal/informal | PNAD Contínua, RAIS, Caged, ILOSTAT |
| D05 | Produtividade | VA real por trabalhador ou hora; produtividade multifatorial separada | IBGE, Ipea, OCDE, PWT |
| D06 | Exportações | US$ correntes FOB; volume e composição por SH/ISIC, intensidade tecnológica | Comex Stat, UN Comtrade, UNIDO |
| D07 | Valor adicionado doméstico em exportações | % e valores; encadeamentos para frente e para trás | OECD TiVA, matrizes insumo-produto |
| D08 | Complexidade e diversificação | ECI/PCI, concentração, intensidade tecnológica; método declarado | Atlas de Complexidade, UNIDO |
| D09 | Investimento bruto e líquido | Formação bruta de capital fixo menos consumo de capital fixo, % PIB; por setor institucional e ativo | IBGE SCN, Tesouro, FGV IBRE, Ipea |
| D10 | Política fiscal | Receita/despesa primária, resultado nominal, juros, dívida, investimento e subsídios; universo e metodologia | Tesouro, BCB, orçamento federal, FMI |
| D11 | Juros e custo de capital | Selic meta/efetiva, taxa real ex ante/ex post, crédito por modalidade, spread, WACC estimado | BCB SGS, dados empresariais públicos |
| D12 | Câmbio | Nominal e efetivo real, base, cesta, direção da valorização, volatilidade | BCB, BIS, Ipea, FMI |
| D13 | Fluxos de capital | FDI/IDP, carteira, outros investimentos; fluxos líquidos/brutos, estoque, reinvestimento | BCB BPM6, UNCTAD, FMI |
| D14 | Controle e propriedade | Participação estrangeira, controlador final, ativos, emprego, P&D e VA | BCB Censo Capitais Estrangeiros, IBGE, dados empresariais |
| D15 | Inovação e capacidade tecnológica | P&D/PIB, gastos empresariais, inovação, patentes e pessoal qualificado | PINTEC, MCTI, OCDE, WIPO |
| D16 | Infraestrutura e custos | Logística, energia, conectividade, custo de transporte, tempo | IBGE, ANEEL, ANTT, EPE e fontes setoriais |
| D17 | Trabalho e distribuição | Salário real, formalização, desigualdade, qualificação, recortes regional e demográfico | IBGE, RAIS, ILOSTAT |
| D18 | Sustentabilidade | Emissões por VA, energia, recursos, impactos ambientais e transição justa | SEEG, inventário oficial, IEA, UNFCCC |
| D19 | Execução de políticas | Crédito contratado/desembolsado, orçamento autorizado/empenhado/liquidado/pago, metas e beneficiários agregados | CNDI, MDIC, BNDES, Tesouro, TCU |
| D20 | Contexto macroeconômico | PIB real/per capita, inflação, renda, saldo externo, termos de troca, demografia | IBGE, BCB, WDI, FMI |

## Fontes de entrada
[SIDRA/IBGE](https://sidra.ibge.gov.br/); [Banco Central SGS](https://www.bcb.gov.br/estatisticas/); [Tesouro Transparente](https://www.tesourotransparente.gov.br/); [Comex Stat](https://comexstat.mdic.gov.br/); [Ipeadata](http://www.ipeadata.gov.br/); [UNIDO](https://stat.unido.org/); [WDI](https://databank.worldbank.org/source/world-development-indicators); fontes específicas em RBI-007. Links são pontos iniciais; conferir série, tabela, release e versão.

## Regras de cálculo
Taxa acumulada = 100×(índice final/índice inicial−1), se índices comparáveis. Crescimento anualizado = 100×[(final/inicial)^(1/anos)−1]; não confundir com média aritmética de taxas. Participação em % versus mudança em pontos percentuais. Para séries encadeadas, observar não aditividade. Não comparar manufatura em VA real com produção física sem ressalva. Comércio bruto não equivale a valor adicionado. Juros reais ex ante = (1+i)/(1+inflação esperada)−1, com horizontes compatíveis.

## Registro de cada série
ID, instituição, URL/tabela/código, release, data de extração, frequência, cobertura geográfica e setorial, unidade, moeda, deflator, base, ajuste sazonal, definição, revisão, ausências, transformações, licença, caminho/sha ou checksum quando possível. Dados em data/raw (ou manifest de fontes), data/processed e scripts; criar diretórios quando houver dados reais. Não distribuir dados restritos. Manter arquivo de reprodução e registrar versões de ambiente.

## Prioridade inaugural
Recuperar tabela do vídeo; reconstruir D01/D03 para jan/2023–jun/2026 sem presumir métrica; conferir CNT 2T2026, PIM jun/2026, Selic/Copom, exportações 2025 e FDI vietnamita, investimento público líquido, regime fiscal vigente. Todos os números preservados em RBI-002 aguardam rastreamento independente nesta estrutura.

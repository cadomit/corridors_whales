# Licenças e condições de uso

O painel (`docs/index.html`) reúne material com licenças diferentes. Esta página diz o que vale para cada parte. Em caso de dúvida, vale a licença ou o termo da fonte original.

## 1. Resumo

| Parte | Licença | O que você pode fazer |
|---|---|---|
| Textos, sínteses, traduções, classificações e código do painel, do LEC/UFPR | **CC0 1.0** (arquivo `LICENSE`) | Usar, copiar, alterar e redistribuir sem pedir permissão. A citação é pedida (`CITATION.cff`). As classificações são preliminares. |
| Grade de ocorrências do OBIS no mapa e lista de conjuntos | **Licença de cada conjunto** (seção 3) | A maior parte é **CC BY-NC 4.0**: uso **não comercial** e com **citação** do OBIS e de cada conjunto. A CC0 **não** se aplica a esses dados. |
| Happywhale | Só dentro das contagens do OBIS | CC BY-NC 4.0 nos conjuntos do OBIS e termos da plataforma. Nenhuma foto ou identificação individual. |
| Números e traçados do PMC-BS (Petrobras/IBAMA) | Condições da fonte (seção 4) | Números agregados e traçados redesenhados à mão, com citação dos relatórios. Relatórios originais e posições brutas **não** estão aqui. |
| Contorno dos continentes (Natural Earth, via `world-atlas` 2.0.2) | Domínio público | Uso livre. |
| `topojson-client` 3.1.0 (embutido) e `d3` 7.8.5 (carregado do cdnjs) | ISC | Uso livre, mantendo o aviso de licença de cada pacote. |
| Fontes Sora, IBM Plex Sans, IBM Plex Mono e Source Serif 4 (Google Fonts) | SIL Open Font License 1.1 | Carregadas do Google Fonts ao abrir o painel. |
| Referências bibliográficas da Biblioteca e dos CSV de população | Fatos bibliográficos (autores, ano, título, periódico, DOI) | Uso para citação acadêmica. Os textos dos artigos não estão aqui. |
| Documentos das convenções (IWC, CMS, CCAMLR, ONU/BBNJ) | Termos de cada organização | O painel traz só título, código, resumo próprio e link oficial. |

## 2. Conteúdo produzido com inteligência artificial

As sínteses, classificações, traduções e o código foram preparados com apoio de Claude Opus 5.5 (Anthropic), usado no Claude Code, sob supervisão e revisão do LEC/UFPR. É um **rascunho em validação**: confira os dados nas fontes originais antes de citar ou reutilizar.

## 3. OBIS: conjuntos de dados, licenças e citações

Fonte: OBIS, API v3 (https://api.obis.org/v3), consultada em 29 nov. 2026. Polígono 70°W–30°E, 10°N–78°S; misticetos e cachalote. Grade agregada em células de ~1,4°, só com células de n ≥ 7. A resposta veio truncada: 18 de 56 conjuntos foram lidos por completo.

Ao reutilizar a grade, cite o OBIS e **todos** os conjuntos abaixo e respeite a licença mais restritiva (CC BY-NC 4.0):

> OBIS (2026). Ocean Biodiversity Information System. Intergovernmental Oceanographic Commission of UNESCO. https://obis.org. Consultado em 29 nov. 2026.

| # | Conjunto | Licença | Citação | Link |
|---|---|---|---|---|
| 1 | Biological observations from the Discovery Investigations 1925-1952 | CC0 1.0 | Southwestern Pacific OBIS (2014). Biological observations from the Discovery Investigations 1925-1935. | https://obis.org/dataset/364e5a12-8028-4329-be50-fc548c2d6ce4 |
| 2 | Historical distribution of whales shown by logbook records 1785-1913 | CC BY 4.0 | Woolmer, G. 2013. Historical distribution of whales shown by logbook records 1785-1913. | https://doi.org/10.82144/f3b623de |
| 3 | iNaturalist Research-grade Observations Marine Subset | CC BY-NC 4.0 | iNaturalist contributors, iNaturalist (2026). iNaturalist Research-grade Observations Marine Subset. | https://doi.org/10.17031/0bbcjx |
| 4 | Observation.org, Nature data from around the World Marine Subset | CC BY-NC 4.0 | Observation.org (2026). Observation.org, Nature data from around the World Marine Subset. | https://doi.org/10.17031/knulux |
| 5 | Happywhale - Fin whale in Southern Ocean | CC BY-NC 4.0 | Happywhale. 2026. Happywhale - Fin whale in Southern Ocean. Version 1.5.0. | https://doi.org/10.82144/d8806c0b |
| 6 | Acoustic detections in Northeast and South Atlantic | CC BY-NC 4.0 | Webber, T. 2025. Acoustic detections in Northeast and South Atlantic. Version 1.0.0. | https://doi.org/10.82144/bb6602ee |
| 7 | Happywhale - Sei whale in South Atlantic Ocean | CC BY-NC 4.0 | Happywhale. 2026. Happywhale - Sei whale in South Atlantic Ocean. Version 1.5.0. | https://doi.org/10.82144/6bf5a929 |
| 8 | Happywhale - Bryde's whale in Indian Ocean | CC BY-NC 4.0 | Happywhale. 2026. Happywhale - Bryde's whale in Indian Ocean. Version 1.8.0. | https://doi.org/10.82144/3670b6c1 |
| 9 | Happywhale - Common minke whale in Southern Ocean | CC BY-NC 4.0 | Happywhale. 2026. Happywhale - Common minke whale in Southern Ocean. Version 1.5.0. | https://doi.org/10.82144/4abb57c0 |
| 10 | PGS biota data - mammal and turtle observations - aggregated | CC BY-NC 4.0 | Viana L, Whaley M (2026). PGS biota data - mammal and turtle observations - aggregated. Version 1.4. | https://obis.org/dataset/5a37e141-2b63-4c7a-a531-3a491bea4939 |
| 11 | Happywhale - Bryde's whale in South Atlantic Ocean | CC BY-NC 4.0 | Happywhale. 2026. Happywhale - Bryde's whale in South Atlantic Ocean. Version 1.4.0. | https://doi.org/10.82144/d3fb69fb |
| 12 | Happywhale - Fin whale in South Atlantic Ocean | CC BY-NC 4.0 | Happywhale. 2026. Happywhale - Fin whale in South Atlantic Ocean. Version 1.5.0. | https://doi.org/10.82144/f0641094 |
| 13 | Marine megafauna sightings during Atlantic Odysseys | CC BY-NC 4.0 | de Boer, M. 2025. Marine megafauna sightings during Atlantic Odysseys. Version 1.0.0. | https://obis.org/dataset/5b14a301-2988-4867-b636-e9c5e01808d4 |
| 14 | UK Royal Navy Marine Mammal Observations | CC BY-NC 4.0 | Maughan, B. and K. Arnold. 2010. UK Royal Navy Marine Mammal Observations. Version 2.0.0. | https://doi.org/10.82144/2b9d75fd |
| 15 | Happywhale - Sei whale in South Pacific Ocean | CC BY-NC 4.0 | Happywhale. 2026. Happywhale - Sei whale in South Pacific Ocean. Version 1.5.0. | https://doi.org/10.82144/cdbce078 |
| 16 | Happywhale - Blue whale in Southern Ocean | CC BY-NC 4.0 | Happywhale. 2026. Happywhale - Blue whale in Southern Ocean. Version 1.6.0. | https://doi.org/10.82144/7c840ed0 |
| 17 | Happywhale - Blue whale in South Atlantic Ocean | CC BY-NC 4.0 | Happywhale. 2026. Happywhale - Blue whale in South Atlantic Ocean. Version 1.5.0. | https://doi.org/10.82144/a180a019 |
| 18 | iziko South African Museum - Marine Mammal Collection | CC BY 4.0 | iziko South African Museum - Marine Mammal Collection. | https://obis.org/dataset/2e471257-d3af-40f7-ba72-fccdb460fc2b |

## 4. PMC-BS (Projeto de Monitoramento de Cetáceos da Bacia de Santos)

- Fonte: relatórios anuais públicos do PMC-BS, parte do licenciamento ambiental federal conduzido pelo IBAMA: https://comunicabaciadesantos.petrobras.com.br/projeto-de-monitoramento-de-cetaceos-pmc
- O Vol. I do 10º Relatório Anual (2026) traz a marcação "INTERNA", embora esteja publicado no site. O uso se limita a números agregados e traçados redesenhados.
- Não há posições originais de telemetria, dados brutos ou rotas para download. Os traçados do mapa são **ilustrativos**.
- Ao reutilizar números do PMC-BS, cite o relatório de origem (referências na Biblioteca do painel).

## 5. Dados pessoais (LGPD, Lei nº 13.709/2018)

- Os únicos dados pessoais são nomes de autores em referências publicadas, usados para citação acadêmica (art. 7º, §§ 3º, 4º e 7º; art. 4º, II, "b").
- Não há e-mails, telefones, documentos, fotos de pessoas ou dados de campo com pessoas. O painel não usa cookies; guarda só a escolha de idioma no próprio navegador.
- Os commits deste repositório usam endereços `noreply`.

## 6. Como citar

Use [`CITATION.cff`](CITATION.cff) (botão "Cite this repository" no GitHub) e cite também as fontes que reutilizar: OBIS e conjuntos (seção 3), relatórios do PMC-BS e os artigos originais.

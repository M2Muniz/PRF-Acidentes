Acidentes registrados pela PRF em 2024



Projeto final da disciplina de Técnicas de Programação — DS-PY-004



Integrantes — Matheus, Max e Nivaldo



Objetivo



Analisar as ocorrências de trânsito registradas pela Polícia Rodoviária Federal em 2024 e identificar rodovias, horários e tipos de pista que merecem uma investigação mais detalhada.



Base de dados



Usamos o arquivo de acidentes de 2024 agrupados por ocorrência. A base do projeto tem 73.202 linhas e 30 colunas originais. Cada linha representa um acidente registrado entre 1º de janeiro e 31 de dezembro de 2024



- Dados abertos da PRF: https://www.gov.br/prf/pt-br/acesso-a-informacao/dados-abertos/dados-abertos-da-prf

- Dicionário de variáveis da PRF: https://www.gov.br/prf/pt-br/acesso-a-informacao/dados-abertos/dicionario-acidentes



Perguntas do trabalho



1. Quais foram as cinco BRs com mais acidentes e quantos ocorreram em cada uma?

2. Qual foi a condição meteorológica mais frequente nos acidentes de cada uma dessas BRs?

3. Qual combinação de dia da semana e período do dia concentrou mais acidentes?

4. Qual causa de acidente foi registrada com mais frequência pela PRF?

5. Qual tipo de pista teve mais acidentes? Foi também o que apresentou a maior proporção de acidentes fatais?



Arquivos do projeto



- dados/datatran2024.csv: Base de acidentes utilizada na análise.

- notebooks/analise.ipynb: Notebook com os critérios, o código e os resultados do trabalho.

- .gitignore: Regras para que o Git ignore arquivos temporários e ambientes locais.



Como executar o projeto



Desenvolvemos o projeto em Python, no Jupyter Notebook, com as bibliotecas pandas, NumPy, Matplotlib e Seaborn.



1. Instale as bibliotecas necessárias pelo terminal usando o comando: pip install pandas numpy matplotlib seaborn

2. Certifique-se de que o arquivo datatran2024.csv esteja na pasta dados/ (ou no mesmo caminho indicado na primeira célula do código).

3. Abra notebooks/analise.ipynb e execute todas as células em ordem. O notebook lê o arquivo ../dados/datatran2024.csv com o separador sep=';' e a codificação encoding='latin1'.



Principais resultados



- Rodovias com mais acidentes: A BR-101 liderou em 2024 (12.782 ocorrências), seguida pela BR-116 (11.487), BR-381 (3.471), BR-040 (3.358) e BR-153 (2.742).

- Condição meteorológica: O tempo com Céu Claro foi o mais frequente no momento dos acidentes em todas as cinco rodovias do ranking.

- Dias e horários críticos: A maior concentração de acidentes ocorreu aos domingos à noite (3.723 registros), seguidos por sábados à noite (3.605) e sextas-feiras à tarde (3.544).

- Causas mais frequentes: A reação tardia ou ineficiente do condutor (10.937) e a ausência de reação do condutor (10.670) lideram o ranking, somando 29,52% de todos os registros.

- Tipo de pista e gravidade: As pistas simples concentraram o maior volume de ocorrências (35.318) e também a maior proporção de acidentes fatais (9,92%), mais que o dobro das pistas duplas (4,68%).



Tratamento dos dados



Preservamos os 73.202 registros e acrescentamos quatro colunas à base original.



- periodo — madrugada, manhã, tarde ou noite, conforme o horário do acidente.

- br_rotulo — identificação da rodovia no formato BR-XXX.

- clima_informado — indica se a condição meteorológica foi informada.

- acidente_fatal — indica se houve pelo menos uma morte no acidente.



O notebook apresenta as decisões de tratamento e suas justificativas.



Limitações



A base informa quantos veículos se envolveram em acidentes. Para comparar o risco por viagem entre rodovias, períodos ou condições do tempo, seriam necessários dados sobre o tráfego em cada situação. Além disso, a análise considera apenas o ano de 2024, não permitindo afirmar se os padrões se repetem em outros anos.
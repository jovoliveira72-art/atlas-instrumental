# DSC 2500: de onde veio cada informação

## Documentos do fabricante e guias
- **Discovery DSC Getting Started Guide (TA Instruments):** faixas dos resfriadores (RCS90: −90 a 550 °C), purga típica de 50 mL/min na célula e cerca de 300 mL/min de base, Gas 1 inerte, gás regulado em 140 kPa, avisos sobre hidrogênio e oxigênio (máximo 34 kPa), volume da célula, tampa revestida limitada a 400 °C e os tipos de calibração (T1, Tzero com safiras, constante da célula e temperatura com índio, capacidade calorífica, autosampler).
- **Guia de preparo do local do DSC 25XX:** dimensões com o autosampler (61 × 53 × 51 cm).
- **Guia de início com o TRIOS (laboratório de materiais da UC Santa Barbara):** reset do autosampler, bandeja sem posições de referência marcadas, quadro Sample, Edit Tray Configuration, Procedure, Running Queue, Start e análise.
- **Índio:** fusão em 156,6 °C e 28,45 J/g.
- **Fotos de divulgação do fabricante:** forma do gabinete, da célula, da bandeja, do braço e da prensa Tzero.

## Rotina de uso de um laboratório
Informações de uso diário relatadas por quem opera o equipamento, sem identificação: cadinho Tzero de alumínio com tampa hermética furada com agulha e fechada com a matriz azul; pesagem com tara no suporte da prensa (Pan Mass antes da tara); temperatura final 10 a 20 °C acima da fusão; método de exemplo com N₂ a 50 mL/min, 1 min de isoterma e 10 °C/min; posições 1–49 para amostra e 50–54 para referência como costume; aquecimento de 60 min após ligar; desligamento com espera em 40 °C; limpeza da célula com cotonete e solvente; massas por tipo de medida.

## Escolhas do simulador (não vêm das fontes)
- Todas as amostras, exceto o índio, são fictícias.
- Forma do pico de fusão (dente de serra com condutância calibrada no índio, mais atraso exponencial), efeito do pó solto, recristalização da forma II e desidratação dependentes da taxa e do cadinho, ruído, deriva sem purga e forma da decomposição.
- 3D: interior esquemático; a tampa da célula vai para o lado durante a carga; massas do visor da balança fictícias.
- Anatomia do sinal (Tg, cristalização a frio, fusão) e duas formas com recristalização: formas simplificadas escolhidas para ensinar (degrau suave na Tg, curva em S na cristalização, reta seguida de volta exponencial na fusão); temperaturas e proporções fictícias. A explicação física (calor latente, capacidade calorífica, cristalização cinética, onset independente da massa) segue a literatura de análise térmica; os números não vêm de dados reais.
- A equação Tzero e os nomes das variáveis do TRIOS na jornada foram escritos a partir da literatura da TA e merecem conferência.

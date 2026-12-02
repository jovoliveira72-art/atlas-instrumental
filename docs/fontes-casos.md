# Estudos de caso: fontes e escolhas

Prévia (v0.5), fora do índice, pendente de revisão técnica.

## Caso 1: mesmo IFA, dois fabricantes
- Tudo é fictício: IFA X, fabricantes A e B, a solicitante e todos os números.
- As curvas são esquemáticas e desenhadas a partir de uma ficha do caso: posições e intensidades de picos de DRX, fusão no DSC, degraus na TGA, modos de tamanho na PSD. Não saem dos simuladores dos módulos.
- Armadilha didática: no DRX, B tem picos nas mesmas posições de A e intensidades relativas diferentes, por orientação preferencial das agulhas. 8,4° e 16,9° foram escolhidos como primeira e segunda ordem da mesma família de planos.
- Os percentis da PSD são calculados a partir dos modos da ficha (soma de lognormais em volume).
- Papéis dos ensaios: DRX, DSC, PSD e microscopia discriminam; BET e TGA apoiam (a TGA também descartaria solvato orgânico, que o Karl Fischer não vê, mas o DSC já descarta); a reanálise de teor e impurezas é desnecessária.

## Caso 2: fornecedor novo, dissolução reprovada (v0.3)
- Inspirado em casos publicados de polimorfo menos solúvel entregue por fornecedor (mebendazol, palmitato de cloranfenicol), mas tudo é fictício: IFA Y, fornecedores, o solicitante e todos os números.
- Verdade: o fornecedor novo entrega a forma mais estável e menos solúvel; a especificação do IFA não controla a forma (a identificação é por HPLC, que não distingue polimorfos).
- DRX com padrões em posições diferentes; DSC com fusões em 207 °C (95 J/g) e 218 °C (110 J/g), seguindo a regra de que a forma de maior ponto e maior entalpia de fusão tende a ser a mais estável (monotropia). PSD, BET e TGA dão "iguais" de propósito: descartam as alternativas.
- Papéis: DRX, DSC e PSD discriminam (a PSD, por descartar tamanho como causa); microscopia, BET, TGA e solubilidade apoiam; repetir a dissolução é desnecessário.
- Para a revisão técnica: se a ação correta (não usar o IFA novo até ele entregar a mesma forma e incluir DRX na especificação) é a que o setor daria; se convém mencionar o risco de a forma metaestável do fornecedor atual se converter na estocagem.

## Casos 3, 4 e 5 (v0.4)
Inspirados em casos publicados (ver o catálogo no repositório-fonte); IFAs, pessoas e números são fictícios.

**Caso 3, o micronizado que cresceu.** Base: regiões amorfas geradas na micronização recristalizam e fazem as partículas crescerem (salbutamol, literatura de inalação).
- A retenção seca mantém o amorfo, com exoterma de recristalização no DSC; o estoque úmido já recristalizou e tem aglomerados duros, que resistem ao ultrassom.
- O DRX é tratado como pouco sensível a baixo teor de amorfo.
- A exoterma (12 J/g) foi aumentada para ficar visível no gráfico; num pó com pouco amorfo ela costuma ser menor.

**Caso 4, dissolução caindo e teor perfeito.** Base: desproporcionamento de sais cloridrato de bases fracas com estearato de magnésio e croscarmelose, mediado por umidade (pioglitazona HCl e estudos de excipientes).
- O DRX do comprimido mostra a base livre crescendo. O HPLC não vê nada, porque sal e base viram a mesma molécula em solução.
- O pH da suspensão e o DSC do comprimido moído são indícios.
- A ação correta (trocar excipientes básicos, acidificante, acompanhamento por DRX, barreira à umidade) segue as estratégias publicadas; validar com o setor.

**Caso 5, é só secar?** Base: anidro que vira di-hidrato com a umidade (carbamazepina e outros).
- A TGA mostra um degrau de 9,8%, que corresponde a 2 mol de água para massa molar de 330 g/mol (conta no texto).
- O DRX mostra um padrão novo, e a alíquota seca não volta à forma original.
- O retorno de que secar não resolve é uma generalização que depende do sistema; validar com o setor.

## Retorno e rubrica (v0.5)
- Cada ensaio gera achados neutros. Na conclusão, a pessoa só pode citar os achados do e-mail e dos ensaios que pediu. O site monta o e-mail de retorno com a causa, as evidências citadas e a ação, e o solicitante responde conforme a ação escolhida.
- Pesos (a validar): causa 35, evidências 25, ação 15, sem desnecessários 5, tempo 20.
- Evidências: cada caso tem dois pontos de argumento. Cada ponto coberto vale metade dos 25. Citar achado que não sustenta a causa desconta 5. Com a causa errada, as evidências valem zero.
- Tempo: 20 × (dias mínimos ÷ dias usados). Só conta se pelo menos um ponto do argumento estiver sustentado.
- Na v0.5 saiu o critério "ensaios que discriminam", que repetia o de evidências (só dá para citar achados de ensaios pedidos). Com isso, pedir todos os ensaios e acertar rende de 80 a 84, e o caminho mínimo continua em 100.

## Para a revisão técnica
- Se a orientação preferencial descrita é plausível para agulhas de 20 a 80 µm, e como a moagem leve ou a preparação da amostra mudaria isso.
- Se o retorno considerado correto (especificar PSD e hábito, ou granular) é o que o setor recomendaria.
- Os pesos da rubrica.

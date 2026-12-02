# TGA/DSC 3+: de onde veio cada informação

## Documentos do fabricante e referências
- **Manuais do software STARe (Mettler Toledo):** Routine Editor (Add Dyn, Add Iso, Start/End Temperature, Heating Rate, Segment Gas, Pan, Final Purge Gas), Evaluation Window (Step, onset, pico, seleção de curvas, normalização pela massa), fila de experimentos e terminal SmartSens (Reset, Home, Experiment, System, Signals, One Click, Furnace, PowerSave, Tara).
- **Fotos de divulgação e de unidades em uso:** forma do gabinete, robô de amostras sobre o carrossel e o forno embaixo, janela do forno, carrossel claro com aro cinza e botão central, painel de gases na lateral direita (Reactive, Purge e Protective gas, com saídas OUT), resfriador de água com visor de nível, display e LEDs Heating, Cooling e Pump, terminal (sinais Weight, Heatflow, Ts, Tc, Method gas, Remaining time; botões One Click, Weigh-In, Accept, Signals, System, Tare, Standby, Furnace) e circulador.
- **Oxalato de cálcio mono-hidratado:** perdas estequiométricas de água (12,3%), CO (19,2%) e CO₂ (30,1%), com resíduo de CaO (38,4%).
- **Alumínio:** funde a 660 °C.
- **Tabela de cadinhos do fabricante (folheto de cadinhos Mettler Toledo):** alumínio com temperatura máxima de 640 °C, cadinho padrão para DSC (e TGA), descartável; alumina (Al₂O₃) até 2000 °C, recomendada para TGA e TGA/DSC até 1600 °C e como alternativa para DSC acima de 640 °C, limpa com água régia e mufla a 800 °C.

## Rotina de uso de um laboratório
Informações de uso diário relatadas por quem opera o equipamento, sem identificação: aquecimento de 60 min após ligar; circulador de refrigeração ligado; nitrogênio com pelo menos 99,9% de pureza e ar sintético; cadinho de alumínio com tampa furada prensada junto, como no DSC, e alumina para alta temperatura; pó sem passar da metade do cadinho; método de exemplo de 25 a 350 °C a 5 °C/min com N₂ a 50 mL/min; purga final com N₂; não retirar a bandeja durante as análises; forno que abre correndo para a esquerda, para fora do gabinete; limpeza do forno só quando necessário e da parte externa com álcool 70%; usos: umidade, solventes, decomposição antes do DSC e caracterização.

## Escolhas do simulador (não vêm das fontes)
- Todas as amostras, exceto o oxalato de cálcio, são fictícias. A amostra A imita, sem dados reais, o perfil de um relatório de caracterização (cerca de 1% de umidade, fusão perto de 228 °C e decomposição logo depois).
- Forma sigmoide das etapas, deslocamento com a taxa, atraso térmico pela massa, efeito da tampa, tamanho do empuxo sem branco, ruído, sinal DSC simultâneo e queima do resíduo em ar.
- Etapa "por que o degrau tem forma de S": cinética de primeira ordem (Arrhenius) com energia de ativação e fator pré-exponencial escolhidos para o pico da DTG ficar perto de 112 °C a 10 °C/min; o deslocamento com a taxa segue do modelo, não de dados reais.
- Tolerância de ±0,3% para dizer que uma perda "bate" com um hidrato, na etapa de estequiometria.
- 3D: medidas aproximadas e interior esquemático (haste, escudos, balança); a abertura no carrossel por onde a pinça desce até o sensor é uma interpretação das fotos; massas do visor fictícias.

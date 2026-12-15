![Hospital Bom Samaritano](assets/logo-bom-samaritano.png)

**NIR** Núcleo Interno de Regulação

![](assets/banner-nir.jpg)

# Organizador do Mapa Cirúrgico

Envie o arquivo exportado do MV 2000 e receba o mapa cirúrgico montado, com os blocos HBSM e Blue Tower, pronto para colar no Google Sheets.

**Arraste o arquivo .TXT aqui** ou clique para escolher (FSC01.TXT, FSC02.TXT...)

O arquivo é lido no seu navegador e não é enviado para nenhum servidor.

## Como o sistema exporta (exemplo fictício)

```
Centro Cirúrgico :;5;CENTRO EXEMPLO;Data / Hora;...;Visto;10/12/2026;07:30;100001;PACIENTE UM;...;MATERIAL EXEMPLO;HUMANA SAUDE;HERNIORRAFIA;Observação :;Total...
Centro Cirúrgico :;5;CENTRO EXEMPLO;Data / Hora;...;Visto;HUMANA SAUDE;HERNIORRAFIA;Total...
Centro Cirúrgico :;5;CENTRO EXEMPLO;Data / Hora;...;Visto;10/12/2026;09:00;100002;PACIENTE DOIS;...;;UNIMED...;ARTROSCOPIA;...;Observação :
Centro Cirúrgico :;5;CENTRO EXEMPLO;Data / Hora;...;Visto;UNIMED...;RECONSTRUCAO;Total...
```

## Como fica

| Data | Hora | Paciente | Convênio | Procedimento | Observação |
| --- | --- | --- | --- | --- | --- |
| 10/12/2026 | 07:30 | PACIENTE UM | HUMANA | HERNIORRAFIA | MATERIAL EXEMPLO |
| 10/12/2026 | 09:00 | PACIENTE DOIS | UNIMED | ARTROSCOPIA |  |

**Data nos títulos**

**Opções**

[x] Convênio abreviado (HUMANA, UNIMED, SUS) [x] Linhas do HD em amarelo

**Blue Tower: procedimentos sempre externos**

Uma regra por linha. Todas as palavras da linha precisam aparecer no procedimento (tolera erro de digitação). A linha fica azul e recebe EXTERNO na internação e no plano.

Abra uma planilha em branco, clique na célula A1 e cole (Ctrl+V). Vêm os dois blocos com título, cabeçalho e cores: HBSM e HD primeiro, com a contagem (QTD) seguida, e depois a Blue Tower, com a contagem recomeçando em 1. Horário da internação, plano e leito saem vazios para você preencher.

Pacientes com mais de uma cirurgia

**Centros cirúrgicos**

**Ordem**

**Opções**

[x] Convênio abreviado (HUMANA, UNIMED) [ ] Incluir cabeçalho

Cole na primeira célula da linha vazia da planilha. As colunas Horário da internação, Plano e Leito reservado saem vazias, porque o relatório não traz essas informações. A Observação vem do relatório e entra na última coluna. Para conferir com o relatório impresso, deixe "Mesma ordem do relatório" e use a coluna Nº. Quando um paciente tem várias cirurgias, a primeira da lista vem escolhida; troque na própria linha se preferir outra.

Núcleo Interno de Regulação · Hospital Bom Samaritano · Uso interno. Os arquivos são lidos no próprio navegador.
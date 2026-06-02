# Relatório de Execução — CT-02 Idosos (Sofia Belém)

Ferramenta: Robot Framework + SeleniumLibrary
Navegador: Chrome
URL: http://127.0.0.1:5500/idosos.html
Data: 01/06/2026

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---|---|---|---|
| CT02.1 | Idoso cadastrado com sucesso | Idoso cadastrado com sucesso | Aprovado |
| CT02.2 | O nome do idoso deve conter apenas caracteres alfabéticos. | O nome do idoso deve conter apenas caracteres alfabéticos. | Aprovado |
| CT02.3 | O nome do idoso é obrigatório. | O nome do idoso é obrigatório. | Aprovado |
| CT02.4 | O nome do idoso é obrigatório. | O nome do idoso é obrigatório. | Aprovado |

### Arquivos de Evidência

| Arquivo | Descrição | Link |
|---|---|---|
| log.html | Log detalhado | [log.html](https://github.com/user-attachments/files/28488499/log.html) |
| output.xml | Resultado bruto | [output.xml](https://github.com/user-attachments/files/28488500/output.xml) |
| report.html | Resumo executivo | [report.html](https://github.com/user-attachments/files/28488501/report.html) |

Comando: python -m robot -d tests/results tests/ui/CT-02-Idosos.robot

Total: 4 | Aprovados: 4 | Reprovados: 0
[log.html](https://github.com/user-attachments/files/28488499/log.html)
[output.xml](https://github.com/user-attachments/files/28488500/output.xml)
[report.html](https://github.com/user-attachments/files/28488501/report.html)

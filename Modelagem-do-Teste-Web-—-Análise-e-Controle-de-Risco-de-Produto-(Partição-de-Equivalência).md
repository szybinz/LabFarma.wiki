<html>
<body>
<!--StartFragment--><p data-pm-slice="1 1 []"><strong>Tela:</strong> Cadastro de Medicamentos (Associação)</p><p><strong>URL de Teste:</strong> http://localhost:8080/medicamentos.html</p><p><strong>Referência FMEA / RF:</strong> Requisito R2 (Associação de Medicamento) — Validação do ID do Idoso</p><p><strong>Técnica Utilizada:</strong> Partição de Equivalência</p><p><strong>Tipo de Teste:</strong> Teste de Aceite</p><h3>1. Matriz de condições e cenários (Análise base)</h3>
Condição / Regra | CT-03 | CTF-03
-- | -- | --
ID do Idoso preenchido e válido? | Sim | Não (Vazio)
Demais campos obrigatórios preenchidos? | Sim | Sim
Resultado esperado | Medicamento associado com sucesso | Mensagem de erro

<h4>Comando de execução utilizado</h4><p><code>py -m robot medicamentos.robot</code></p><h4>Resumo</h4><p>Total de testes: 2 | Aprovados: 2 | Reprovados: 0</p><h4>Conclusão</h4><p>Os testes automatizados foram executados com sucesso total. O sistema impediu corretamente o cadastro com campos em branco e permitiu a associação com os dados corretos de acordo com a técnica de partição de equivalência aplicada.</p><!--EndFragment-->
</body>
</html>
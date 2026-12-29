# Quantum Pipeline Simulation Demo

Consumer do validator `quantum-pipeline-simulation-demo` no reusable workflow de `Windows-AGI-Mesh`.

Ele executa `WINDOWS-AI-QUANTUM-AGENT/AZURE/sdk/AzureQuantumSDK.py` no commit `06fa92bcaf3520315917ec71388454bb4793febb`. O arquivo é um runner de demonstração com cálculos e dados sintéticos. Apesar do nome e das mensagens, este check **não** conecta ao Azure Quantum, não submete jobs e não acessa QPU ou hardware. O resultado local observado foi `py_compile` aprovado e o processo terminou com status 0, registrando 9/9 checks embutidos.

O caller fica limitado a `workflow_dispatch` até que o proprietário publique `.github/workflows/quantum-agent-validation-suite.yml`. A referência `@main` é provisória; antes do primeiro dispatch, fixe o SHA imutável do commit que contém o reusable workflow.

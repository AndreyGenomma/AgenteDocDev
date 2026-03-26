# CONTEXTO — Configuração do Projeto para Documentação

## IDENTIFICAÇÃO DO PROJETO

CODIGO_PROJETO: ADM001
NOME_PROJETO: Bloqueio de Item ao Importar EDI
RESPONSAVEL_TECNICO: Andrey Marciel Szabelski
RESPONSAVEL_NEGOCIO: Rachel Gabanini
DATA_REFERENCIA: 2026-01


## CAMINHOS DO PROJETO

# Pasta raiz onde estão os fontes e subpastas do projeto.
# O agente irá mapear tudo dentro desta pasta automaticamente.
PASTA_RAIZ_PROJETO: C:/Users/andrey.szabelski/OneDrive - genommalabinternacional/AgentsClaudeCode/AgenteDocDev/esp_projetos/0_FINALIZADOS/ADM001

# Pasta onde os documentos gerados serão salvos.
PASTA_SAIDA: C:/Users/andrey.szabelski/OneDrive - genommalabinternacional/AgentsClaudeCode/AgenteDocDev/DocFinal/ADM001


## TEMPLATES WORD

# Caminhos dos templates .docx que serão usados como base para cada documento.
# O agente irá preencher cada template conforme a estrutura definida no agente.
TEMPLATE_DOC_TECNICA: C:/Users/andrey.szabelski/.claude/templates/Modelo_Doc_Tecnica.docx
TEMPLATE_ESPEC_FUNCIONAL: C:/Users/andrey.szabelski/.claude/templates/Modelo_Espec_Funcional.docx
TEMPLATE_IT: C:/Users/andrey.szabelski/.claude/templates/Modelo_IT.docx


## COMPORTAMENTO DO AGENTE

# Se true: o agente lista o que encontrou e aguarda confirmação antes de iniciar.
# Se false: o agente inicia automaticamente após mapear os arquivos.
CONFIRMAR_ANTES_DE_INICIAR: false


## ESTRUTURA ESPERADA DA PASTA DO PROJETO
#
# O agente irá procurar automaticamente por:
#   - Arquivos de código-fonte em qualquer subpasta
#   - Pasta de prints de execução (aceita variações de nome):
#       prints/
#       print execucao/
#       prints_execucao/
#       evidencias/
#       capturas/
#
# Exemplo de estrutura típica esperada:
#
#   ADM001/
#   ├── fontes/
#   │   ├── ZAP001.p          <- código-fonte (Progress/ABL)
#   │   ├── ZAP001_lib.i      <- include
#   │   └── ZAP001_relat.p    <- relatório gerado pelo processo
#   ├── prints/
#   │   ├── 01_tela_parametros.png
#   │   ├── 02_processamento.png
#   │   └── 03_resultado.png
#   └── documentacao/         <- pasta de saída (será criada se não existir)


## CONTEXTO DE NEGÓCIO
#
# Descreva aqui, em linguagem simples, o que o projeto faz do ponto de vista do negócio.
# Esta informação será usada pelo agente para enriquecer a especificação funcional
# com termos e contexto corretos da área solicitante.
#
# Preencha com o máximo de detalhes possível. Não é obrigatório, mas melhora muito
# a qualidade da especificação funcional gerada.

DESCRICAO_NEGOCIO: |
#  Exemplo:
#  Este projeto implementa a apuração automática de comissão de vendedores com base
#  nas notas fiscais emitidas no período. O processo deve calcular o percentual de
#  comissão de acordo com a faixa de atingimento de meta de cada vendedor, considerar
#  apenas vendas efetivadas (notas não canceladas), e gerar um relatório consolidado
#  por vendedor para ser enviado ao departamento financeiro para pagamento.

#  Antes deste desenvolvimento, o cálculo era feito manualmente em planilha Excel,
#  o que gerava erros e retrabalho. A nova rotina deve eliminar esse processo manual.


## OBSERVAÇÕES ADICIONAIS
#
# Campo livre para qualquer informação relevante que o agente deva considerar.
# Exemplos: restrições de escopo, integrações conhecidas, versão do sistema, etc.

OBSERVACOES: |
  - Sistema: TOTVS Datasul
  - Módulo principal: Pedido de Venda
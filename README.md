# PPI NOTAS – Gestão Fiscal
Programa para Windows que junta PDFs de notas fiscais, baixa os XML direto da SEFAZ, organiza tudo em um histórico pesquisável e gera relatórios — feito para escritórios de contabilidade, departamentos fiscais, financeiros e empresas que lidam com muitas notas por mês.

Palavras-chave: nota fiscal, NF-e, NFS-e, CT-e, DANFE, XML SEFAZ, download de XML, manifestação, juntar PDF, mesclar PDF, unir notas e boletos, organizar notas fiscais, conferência fiscal, contabilidade, departamento fiscal, relatório de notas, histórico de notas, certificado digital A1, PyQt6, Python, desktop Windows.

O que ele resolve

Quem trabalha com notas fiscais perde horas abrindo PDF por PDF, renomeando arquivos, juntando nota + boleto, caçando XML no portal da SEFAZ e conferindo o que já foi lançado. O PPI NOTAS faz isso em poucos cliques e guarda o que aprendeu, ficando mais rápido a cada uso.

Funcionalidades
📄 Juntar PDFs
Arrasta ou seleciona vários PDFs (notas, boletos, comprovantes) e gera um único PDF na ordem desejada.
Reconhece automaticamente o tipo de documento: DANFE (NF-e), NFS-e, CT-e, fatura, boleto, nota digitalizada.
Lê do próprio PDF: empresa emissora, número da nota, valor, data de emissão, chave de acesso (44 dígitos) e CNPJ.
Monta o nome final padronizado (ex.: DANFE NOME DA EMPRESA - 12345), sem repetir o tipo nem o número, e sem incluir números de notas canceladas.
Marca notas como Canceladas (com justificativa opcional): a nota entra no histórico, mas não aparece no nome final.
Leitura de PDFs com senha e de notas digitalizadas (você digita os dados e o nome sai correto).
Conferência: avisa quando o valor do boleto não bate com o da nota.
Barra de progresso circular e leitura em lote rápida.

⬇️ Download de XML pela SEFAZ
Baixa o XML das NF-e usando o certificado digital A1 (.pfx) da empresa.
Varre uma pasta de certificados, identifica empresa/CNPJ e valida a senha de cada um.
Download em conjunto, com mensagens da SEFAZ unificadas e caixa compacta de falhas (para ver rápido o que não baixou e por quê).
Associa XML ↔ PDF pela chave de acesso.

🗂️ Histórico completo
Toda nota processada fica registrada: tipo, empresa, número, valor, data, chave, situação.
Busca instantânea e ordenação clicando no título de qualquer coluna (data, empresa, valor...).
Seleção múltipla (clique, Ctrl/Shift ou arrastando) para excluir, marcar como cancelada, copiar ou editar.
Edição em lote: troque nome da empresa, tipo ou data de várias notas de uma vez.
Lixeira com restauração: nada se perde sem querer.
Botão Relatório dentro do próprio histórico.

🧠 Aprendizado automático
Aprende o nome correto de cada empresa por CNPJ (e respeita o nome que você escolheu manualmente, que sempre vence).
Reaproveita o padrão de nome final das notas seguintes da mesma empresa.
Cache de leitura: PDF já lido não é lido de novo (reconhece pelo conteúdo, não pelo nome).
Tela "Nomes aprendidos" para revisar/corrigir.

📊 Relatórios
Relatório por período/empresa/tipo a partir do histórico, pronto para conferência e fechamento do mês.

📡 Radar (painel lateral)
Painel que acompanha pendências e o andamento do que falta baixar/conferir.

🔐 Acesso, licença e administração
Login online por e-mail e senha (a senha nunca trafega: só um hash), com limite de tentativas e bloqueio temporário.
Limite de computadores por licença, validade (mensalidade), aviso de versão obrigatória e atualização pelo próprio programa.
Modo convidado: a pessoa informa nome e WhatsApp e já entra para testar, sem esperar liberação (com proteção contra cadastro repetido).
Painel do administrador dentro do programa: cadastrar clientes, bloquear/desbloquear, renovar validade, definir data, liberar computadores, limite de PCs, trocar senha de cliente, gerir convidados e mudar as configurações do sistema — sem abrir planilha.
Administradores nunca são bloqueados; todas as ações ficam registradas em um log de auditoria.
Respostas do servidor assinadas (HMAC-SHA256) para impedir falsificação.
Funciona offline por alguns dias para quem já entrou antes.
Tecnologias

Python 3 · PyQt6 · pdfplumber · pypdf · ReportLab · requests / requests-pkcs12 · Google Apps Script + Google Sheets (backend de licenças) · empacotamento em .exe (PyInstaller).

Para quem é

Escritórios contábeis, departamentos fiscais e financeiros, empresas com alto volume de NF-e/NFS-e/CT-e, e qualquer rotina de conferência, arquivamento e conciliação de notas fiscais e boletos.

Licença

Produto licenciado. Uso mediante contratação.

# Jiu-Jitsu Journey — Almeida JJ

Guia de estudos não oficial do 1º e 2º grau da faixa branca.
PWA estática, sem dependências. Cada aluno informa seu nome, sem login ou e-mail.
Em Meu perfil é possível criar outros alunos e alternar entre perfis no mesmo
navegador. Cada perfil armazena seu próprio checklist, plano de estudo,
anotações e respostas teóricas. O nome pode ser editado.

A chave jj-profiles-v1 guarda os perfis no localStorage. O progresso anterior
(jj-progress) é importado automaticamente para o primeiro perfil, e a chave
antiga é mantida como cópia de segurança da migração. Não há sincronização
entre dispositivos nem autenticação; em um navegador compartilhado qualquer
usuário pode selecionar os perfis. Limpar dados do navegador pode apagar
o progresso.

Identidade visual Almeida JJ, incluindo um recorte do símbolo para os ícones.
A imagem original tem 175 × 53 px; uma versão de alta resolução melhoraria
a nitidez dos ícones.

Para teste local: python -m http.server 8000 dentro da pasta e abra
http://localhost:8000 no navegador. A primeira visita online prepara o cache.
Links externos exigem internet. Referências visuais e vídeos são buscas,
não curadoria verificada. Conteúdo baseado na apostila Almeida JJ,
páginas 2–4 e 22, com explicações complementares.

## Recursos
- Perfil editável: iniciante ou praticante, faixa, grau atual opcional e objetivo.
- Guia teórico em seis módulos, caderno de 28 perguntas e simulado de dez questões.
  As perguntas da apostila são referência complementar, não uma prova oficial
  para todas as faixas. Perguntas sobre dirigentes, equipes e resultados exigem
  consulta atualizada; as regras gerais têm links às fontes oficiais.
- Biblioteca com pesquisa sem distinção de acentos, filtro por grau e favoritos.
- Diário de atividades com data, tipo, duração, anotações e histórico.
- Exportação de backup JSON do perfil ativo e importação como novo perfil,
  preservando os perfis existentes. Os backups contêm dados pessoais locais:
  devem ser guardados de forma privada, e não enviados a terceiros.
- As 33 técnicas detalhadas continuam limitadas aos graus 1 e 2 da faixa branca.

# archiveis-unleashed

Miniapp HTML self-contained para organizar URLs de perfis e repositórios numa fila local.

## Uso

1. Abra `index.html` num navegador moderno.
2. Adicione uma URL de perfil do X/Instagram ou uma URL do GitHub.
3. Copie uma URL disponível. Após a cópia bem-sucedida, ela entra num cooldown local de 30 dias.
4. Quando o prazo terminar, ela volta automaticamente à fila de disponíveis.

## Comportamento

- Sem servidor, frameworks ou dependências externas.
- Estado persistido em `localStorage`.
- X e Instagram: normaliza o nome do perfil para minúsculas.
- GitHub: normaliza owner/repository, preservando a caixa de caminhos mais profundos.
- Remove parâmetros de query, fragmentos e barras finais da identidade local.
- A cópia inicia o cooldown somente depois que a Clipboard API confirma sucesso.
- É possível remover manualmente qualquer registro.

## Limitações

O cooldown é uma conveniência local, não um controle de acesso. Limpar os dados do navegador, usar outro perfil/dispositivo ou alterar o relógio do sistema pode alterar o comportamento. O miniapp não consulta nem submete URLs ao Archive.today.

## Privacidade

As URLs e os timestamps ficam no armazenamento local do navegador. Não há telemetria nem chamadas de rede.

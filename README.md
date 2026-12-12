# archiveis-unleashed

Miniapp HTML para organizar páginas por **plataforma → user → página**, com histórico e cooldown local.

## Uso

1. Abra o app publicado ou sirva os arquivos por HTTP.
2. O app carrega `targets.json` automaticamente.
3. Expanda uma plataforma e depois um username para ver as páginas.
4. Copie uma página disponível. Após a cópia bem-sucedida, ela entra em cooldown local de 30 dias.
5. Adicione URLs manualmente ou importe outro catálogo JSON.

## Estrutura do catálogo

O arquivo `targets.json` mantém a hierarquia explícita:

- `platforms[]`: plataforma (X, Instagram, GitHub ou hostname de qualquer outro site).
- `users[]`: usernames dentro daquela plataforma.
- `pages[]`: URLs pertencentes ao username.
- A URL principal do user é representada por uma página chamada `Perfil principal`.

Exemplo:

```json
{
  "platforms": [
    {
      "name": "GitHub",
      "users": [
        {
          "username": "danimesq",
          "pages": [
            { "name": "Perfil principal", "url": "https://github.com/danimesq" },
            { "name": "archiveis-unleashed", "url": "https://github.com/danimesq/archiveis-unleashed" }
          ]
        }
      ]
    }
  ]
}
```

## Comportamento

- Sem servidor próprio, frameworks ou dependências externas.
- O catálogo remoto é um arquivo estático (`targets.json`) carregado do mesmo diretório do app.
- Também é possível importar um JSON local.
- Histórico/cooldown persistido em `localStorage`, separado do catálogo.
- Atualizar ou importar o catálogo não apaga o histórico local.
- X e Twitter: `x.com` e `twitter.com` são tratados como aliases do mesmo perfil lógico, exibido uma única vez no catálogo. As variantes abrangem os dois domínios e as versões com/sem barra final em uma sequência única (por exemplo, `plastoise` gera 2.048 URLs: 1.024 em cada domínio, contando versões com e sem `/` final). Remoção e exportação também consolidam os aliases.
- Instagram: recebe nome amigável e mantém suas regras específicas de perfil.
- GitHub: recebe nome amigável; username e primeiro segmento de página são normalizados, enquanto caminhos mais profundos preservam a caixa.
- Qualquer outro domínio é aceito automaticamente e usa o hostname como nome da plataforma.
- Em sites genéricos, o primeiro segmento do caminho é tratado como username; os segmentos seguintes são páginas.
- Rotas genéricas `/profile/<identificador>` e `/profiles/<identificador>` usam o identificador como username. Isso permite, por exemplo, catalogar perfis do Bluesky sem cadastrar o domínio ou implementar um adaptador para ele.
- URLs equivalentes são consolidadas para evitar duplicatas locais.

## Limitações e privacidade

O cooldown é uma conveniência local, não um controle de acesso. Limpar os dados do navegador, usar outro perfil/dispositivo ou alterar o relógio do sistema pode alterar o comportamento.

O app não consulta nem submete URLs ao Archive.today. Cada página possui uma visualização local e somente leitura das variantes de capitalização do username. A lista é paginada em blocos de 5 combinações e não realiza requisições externas.

## Desenvolvimento

Edite `targets.json` para adicionar entradas iniciais ao catálogo. A inclusão manual de URLs não exige cadastrar a plataforma: hosts conhecidos recebem aliases amigáveis e qualquer outro hostname é tratado genericamente.


## Variantes de capitalização

Cada página possui uma seção expansível com as combinações de maiúsculas e minúsculas do username presente na URL. No X, `x.com` e `twitter.com` são gerados juntos como aliases de um único perfil, sem duplicar a entrada no catálogo. Cada combinação também existe com e sem `/` ao final da URL, pois são endereços distintos para o Archive.today. A lista mostra **5 variantes por página**. Ao copiar uma variante, ela é registrada no histórico local e ocultada da listagem normal; o controle **Mostrar já copiadas** permite voltar a exibi-las. As variantes copiadas aparecem identificadas e não podem ser copiadas novamente pela mesma visualização. A geração é preguiçosa, sem materializar todas as combinações de uma vez, e não realiza requisições externas.

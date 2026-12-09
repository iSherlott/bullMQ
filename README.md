# bullMQ para Go

Biblioteca Go para publicar e consumir jobs JSON usando Redis. O projeto separa quem enfileira uma tarefa de quem a executa, com exemplos independentes de publisher e consumer. O consumidor registra a conclusão, tenta novamente quando apropriado e encaminha falhas finais para uma fila de dead letter.

Criado no GitHub em **26/02/2026**. Versão de referência: **v0.2.0**, de **27/02/2026**. A biblioteca está na série 0.x: não há compromisso de estabilidade da API, calendário de releases ou compatibilidade com todas as versões do BullMQ.

## Requisitos

- Go 1.23 ou superior, conforme [go.mod](go.mod).
- Uma instância Redis acessível. Para experimentar, use uma instância de desenvolvimento separada.
- Dependências diretas: [go-redis v9](https://github.com/redis/go-redis) para acesso ao Redis e [godotenv](https://github.com/joho/godotenv) para configuração local opcional.

## Instalar em outro módulo Go

Use as instruções abaixo somente após obter a autorização descrita em [Permissão de uso](#permissão-de-uso).

```sh
go get github.com/iSherlott/bullMQ@v0.2.0
```

O caminho do módulo é sensível a maiúsculas e minúsculas: use `github.com/iSherlott/bullMQ` com a capitalização indicada.

## Rodar os exemplos

Na raiz do repositório, crie um arquivo `.env` apontando para o **seu Redis de desenvolvimento**:

```dotenv
REDIS_ADDR=127.0.0.1:6379
REDIS_DB=0
BULLMQ_KEY_PREFIX=demo
BULLMQ_QUEUE_NAME=notification_queue
BULLMQ_RETRY_LIMIT=3
BULLMQ_DEAD_LETTER_QUEUE=notification_queue_dead_letter
```

No primeiro terminal, inicie o [consumidor](examples/only_consumer/README.md):

```sh
go run ./examples/only_consumer
```

Em outro terminal, rode o [publicador](examples/only_publisher/README.md):

```sh
go run ./examples/only_publisher
```

O publicador deve imprimir o ID do job; o consumidor deve registrar a mensagem recebida. Encerre o consumidor com Ctrl+C. Os dois exemplos precisam usar o mesmo banco, prefixo e fila.

## Configuração

| Variável | Uso |
| --- | --- |
| `REDIS_ADDR` | Endereço completo, no formato `host:porta`. Tem precedência sobre `REDIS_HOST` e `REDIS_PORT`. |
| `REDIS_HOST`, `REDIS_PORT` | Alternativa a `REDIS_ADDR`. Sem porta explícita, usa 6379 ou 6380 com TLS. |
| `REDIS_SSL` | Use `1`, `true` ou `yes` para habilitar TLS. |
| `REDIS_PASSWORD` | Senha do Redis, quando necessária. Não coloque valores reais no repositório. |
| `REDIS_DB` | Índice lógico do Redis. O padrão é 0. |
| `BULLMQ_KEY_PREFIX` | Prefixo das chaves. O padrão da biblioteca é `bull`; a demo usa `demo`. |
| `BULLMQ_QUEUE_NAME` | Nome da fila lido pelos exemplos. |
| `BULLMQ_RETRY_LIMIT`, `BULLMQ_DEAD_LETTER_QUEUE` | Opções lidas pelo exemplo de consumidor. Em aplicações próprias, passe `ConsumerOptions`. |

Em produção, forneça a configuração por variáveis de ambiente. No código da branch principal, `LoadConfigFromEnv(".env")` ignora um arquivo ausente, mas retorna erro se o arquivo existir e for inválido.

## API e limites

- `New(config)` cria um publicador e um consumidor.
- `Publisher.Publish(ctx, queueName, jobName, payload)` recebe JSON válido e devolve um ID.
- `Consumer.Consume(ctx, queueName, handler, options)` mantém o processamento até o cancelamento do contexto ou a ocorrência de um erro. O handler retorna `nil` em caso de sucesso.
- `Consumer.ConsumeSandboxed(...)` executa o handler em um processo separado. Veja [sandbox](sandbox/README.md) para o protocolo.

A implementação usa seu próprio fluxo de estados e manipula chaves diretamente no Redis. **Não é um substituto compatível por padrão com os workers oficiais de Bull ou BullMQ.** Não aponte o exemplo para uma fila em uso: algumas operações normalizam os tipos de chaves existentes. Valide interoperabilidade em uma instância isolada antes de compartilhar filas com outras bibliotecas. Não há garantia de entrega exatamente uma vez.

O código público fica no pacote raiz. A camada de Redis está em [redis/](redis/), os estados em [state/](state/) e a execução isolada em [sandbox/](sandbox/).

## Verificações e manutenção

```sh
go test -mod=readonly ./...
go vet -mod=readonly ./...
```

Na revisão de 09/12/2026, os comandos acima passaram com Go 1.24.1. Não havia arquivos de teste automatizado; isso confirma a compilação e a análise estática, não o comportamento contra uma instância Redis real. Para alterações e releases, veja [CHANGELOG.md](CHANGELOG.md) e [RELEASING.md](RELEASING.md).

## Permissão de uso

A publicação deste código não concede uma licença aberta. O uso, a modificação e a redistribuição do código de autoria do mantenedor exigem autorização prévia, expressa e por e-mail de [iSherlott](https://github.com/iSherlott). A autorização vale apenas para a finalidade e nas condições que o mantenedor confirmar por escrito, incluindo eventuais restrições.

Solicite autorização pelo canal de contato indicado pelo mantenedor. Componentes de terceiros continuam sujeitos às respectivas licenças.

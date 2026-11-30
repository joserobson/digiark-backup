# DigiArk Backup CLI

## Escopo
Ubuntu 24.04, PostgreSQL em Docker, Restic local e Google Drive via Rclone obrigatório em produção. Backup de infraestrutura em fase posterior.

## Comandos
- doctor [--json]: somente leitura; SO, arquitetura, Docker, systemd, dependências, disco, permissões, configuração e conectividade quando configurada. OK/WARN/FAIL; exit 1 em bloqueios. Sem segredos.
- discover: candidatos PostgreSQL via sondagem não destrutiva, inclusive imagens customizadas; seleção explícita pelo usuário.
- init: configuração protegida, OAuth interativo, senha Restic e instruções de guarda externa; separar teste e produção.
- test: dump real e validação; teste remoto sintético e restauração isolada mediante autorização.
- install --dry-run: nenhuma alteração; install: idempotente, confirmação, sem alterar containers; timers apenas após backup verificado.
- backup postgres: pg_dump -Fc por banco e pg_dumpall --globals-only; nomes especiais, versões, autenticação, seleção explícita, sem TTY; staging 0700, limpeza segura; lock; nunca publicar snapshot parcial como sucesso. Preservar backup local quando remoto falhar, exit não zero e retry documentado.
- snapshots, verify, status, logs: consultas e integridade sem segredos.
- restore: ambiente isolado por padrão; comparar dados, schemas e papéis; nunca sobrescrever origem automaticamente.
- backup infra/all: fase 2; inventário de mounts, tratamento SQLite e bancos ativos; não copiar dados ativos como backup consistente.

## Operação
Backup PostgreSQL a cada 6h; infra diária 03h após homologação; verificação e retenção semanal. systemd Persistent=true, fuso local. Retenção configurável: 7 diários, 4 semanais, 3 mensais, preservar recentes; grupos por host/tipo. Prune separado após verificação. Limites de disco, timeouts, retries limitados, logs protegidos.

## Segurança
Sem credenciais no Git/logs. Configuração root-only, senha Restic guardada fora da VPS. Repositórios criptografados independentes. Sem shell=True. Documentar riscos Docker socket. Nenhum acesso a produção durante desenvolvimento.

## Aceite
Testes unitários, Docker PostgreSQL 16/17 com múltiplos bancos e papéis, restauração real comparada, falhas de dump/disco/OAuth/upload/concorrência, instalação dupla em Ubuntu systemd, Restic local e Drive de teste autorizado, retenção e recuperação. Ruff/mypy/pytest, cobertura crítica >=90%. CI sem segredos reais; Drive opt-in. Release Linux com checksum e rollback somente após evidências de homologação.

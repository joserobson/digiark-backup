# Development rules

Leia SPEC.md e BACKLOG.md. Use Python 3.12+, Typer, Rich, pytest, Ruff e mypy. Para cada funcionalidade execute RED (teste falhando pelo motivo esperado), GREEN (implementação mínima), REFACTOR (testes novamente). Registre resultados reais. Injete subprocessos, filesystem e relógio; nunca shell=True. Não exponha segredos. Não acesse VPS ou Drive de produção. Use dados sintéticos. Cobertura crítica >=90%. Não declare release homologada sem testes reais de restauração, Drive e systemd. Documente bloqueios. Não execute instalação de produção.

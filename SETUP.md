# Guia de instalação — Painel de desenvolvedor

Sistema que coleta seus dados reais no GitHub todos os dias, gera os gráficos (SVG) e reescreve o `README.md` do seu perfil. Nada é digitado à mão.

## 1. Onde colocar cada arquivo

O README de perfil só aparece em `github.com/Samuelllks` se estiver no repositório **público com o mesmo nome do usuário**: `Samuelllks/Samuelllks`.

```
Samuelllks/Samuelllks            ← repositório especial (público)
├── .github/workflows/update-profile.yml   ← agenda diária + botão manual
├── config.json                            ← suas preferências
├── SETUP.md                               ← este guia
├── README.md                              ← GERADO (não edite; edite o template)
├── templates/
│   ├── README.template.md                 ← layout do README (edite aqui)
│   └── repo-workflows/                    ← modelos para copiar nos OUTROS repositórios
│       ├── codeql.yml
│       ├── eslint-sarif.yml
│       └── sonarcloud.yml
├── scripts/                               ← Python 3.11+, sem dependências externas
│   ├── common.py  fetch_stats.py  fetch_quality.py
│   ├── build_charts.py  render_readme.py  run_all.py
├── data/                                  ← GERADO: stats.json, quality.json, history.json
└── assets/                                ← GERADO: gráficos .svg
```

`data/` e `assets/` são criados na primeira execução; não precisa criá-los.

## 2. Criar o token (GitHub Secret)

O `GITHUB_TOKEN` automático **não** enxerga outros repositórios seus nem repositórios privados. Para o painel completo, crie um token pessoal:

1. GitHub → **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
2. **Resource owner:** `Samuelllks`. **Repository access:** *All repositories*.
3. **Repository permissions** (todas somente leitura): `Metadata`, `Contents`, `Actions`, `Checks`, `Commit statuses`, `Code scanning alerts`, `Dependabot alerts`.
4. **Expiration:** escolha uma data (ex.: 1 ano) e anote para renovar.
5. Copie o token (`github_pat_...`) — ele só aparece uma vez.

Alternativa mais simples: token **classic** com os escopos `repo`, `read:user` e `security_events`.

Guarde como secret no repositório `Samuelllks/Samuelllks`:

**Settings → Secrets and variables → Actions → New repository secret**

| Nome | Obrigatório | Valor |
|---|---|---|
| `PROFILE_TOKEN` | Recomendado | o token acima (habilita privados agregados e alertas de segurança) |
| `SONAR_TOKEN` | Opcional | token do SonarCloud (só para projetos privados no Sonar) |

Nunca coloque tokens em `config.json`, no README ou em commits. Os scripts leem apenas variáveis de ambiente. Sem `PROFILE_TOKEN`, tudo funciona com dados públicos e as métricas que dependem de permissão aparecem como *Indisponível* / *Não analisado*.

## 3. Permissão do workflow

No repositório: **Settings → Actions → General → Workflow permissions → Read and write permissions → Save**. Sem isso o workflow não consegue commitar o README.

## 4. Publicar

```bash
git clone https://github.com/Samuelllks/Samuelllks.git   # se o repositório ainda não existe, crie-o público no GitHub
cd Samuelllks
# copie o conteúdo da pasta profile-dashboard/ para cá
git add .
git commit -m "feat: painel de desenvolvedor automatizado"
git push origin main
```

Depois: aba **Actions → Atualizar painel do perfil → Run workflow**. Em 1–3 minutos o `README.md` é regenerado com seus números reais. Daí em diante roda sozinho todo dia às 03:17 UTC.

Para testar localmente:

```bash
export PROFILE_TOKEN=github_pat_xxx     # só na sua sessão; nunca em arquivo
cd scripts && python run_all.py
```

## 5. Ligar a análise de qualidade (a parte mais importante)

O painel só mostra números de qualidade quando existe uma ferramenta rodando no repositório. Sem ela, aparece **Não analisado** — nunca zero. Para cada repositório que você quer monitorar:

1. **CodeQL** (bugs + vulnerabilidades): copie `templates/repo-workflows/codeql.yml` para `.github/workflows/codeql.yml` do repositório e ajuste `language`. Suporta JavaScript/TypeScript, Python, Java/Kotlin, Go, Ruby, C#, C/C++, Swift. Repositórios públicos têm code scanning grátis.
2. **ESLint** (projetos JS/TS): copie `eslint-sarif.yml`. O resultado entra como alertas de *Lint*. Outras ferramentas que gerem SARIF (Ruff, Semgrep, Checkstyle etc.) funcionam do mesmo jeito e são classificadas automaticamente.
3. **Dependabot**: no repositório, *Settings → Code security → Dependabot alerts* → Enable.
4. **SonarCloud** (opcional): importe o repo em sonarcloud.io, crie o secret `SONAR_TOKEN` nele, copie `sonarcloud.yml` e preencha `quality.sonarcloud_organization` em `config.json`. Se a chave do projeto não for `organização_repositório`, use `sonarcloud_project_overrides`.
5. **CI/testes**: qualquer workflow do Actions (npm test, pytest, mvn test...) já aparece na coluna *CI* e em *Verificações do último commit*.

**Contagem de testes (aprovados/reprovados por caso):** o GitHub não expõe isso nativamente. O painel mostra aprovação das execuções de CI. Para casos individuais, publique um relatório JUnit e adicione um provedor (item 6).

## 6. Adicionar novas ferramentas de análise

Em `scripts/fetch_quality.py`, escreva uma função que receba `(repo, cfg)` e devolva `{"status": "ok", ...}` ou `na("motivo")`, e registre em `PROVIDERS`. Depois mostre o resultado em `render_readme.py` (`quality_table`). Os demais componentes não precisam mudar.

## 7. Limites e confiabilidade

- Chamadas usam paginação e esperam/abortam em limite de taxa (o GraphQL e o REST têm cotas separadas; 1 execução diária fica muito abaixo).
- Commits são únicos por SHA e contados só nos repositórios próprios (sem forks). Se um repositório tiver mais de `max_commit_pages_per_repo × 100` commits, o README avisa que o número é parcial.
- Repositórios **privados** entram só como números agregados; nomes nunca são gravados em `data/` nem no README.
- Se uma etapa falhar, o workflow mantém os dados anteriores e o job fica vermelho para você perceber.

## 8. Personalizar

- Nome, tagline, fuso e meses de histórico: `config.json`.
- Excluir repositórios (inclusive o próprio `Samuelllks`): `exclude_repos`.
- Layout/textos fixos: `templates/README.template.md` (os trechos `{{...}}` são preenchidos pelo script).
- Cores: constantes no topo de `scripts/build_charts.py`.

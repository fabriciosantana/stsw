# I2-10 — Cryptographic Failures

**Aluno:** João Gabriel G. Oliveira
**Disciplina:** Segurança e Teste de Software — IDP · **Prof.:** Fabricio Santana

## OWASP Juice Shop — Cryptographic Issues

| # | Desafio | Status |
|---|---------|:------:|
| A1 | Inform the shop about an algorithm or library it should definitely not use the way it does (Weird Crypto) | ✅ |

### A1 — Weird Crypto
O Juice Shop usa **MD5** para gerar o hash das senhas dos usuários (`lib/insecurity.ts`). MD5 é rápido, não usa salt e está quebrado, então os hashes podem ser revertidos com rainbow tables ou força bruta. Informei a loja pelo formulário de feedback (`/#/contact`).

```
Comentário: A loja usa MD5 sem salt para guardar as senhas dos usuarios. MD5 e quebrado e rapido demais; usem bcrypt ou Argon2.
```
![A1](img/a1.png)

**Correção:** usar um algoritmo próprio para senhas (bcrypt, scrypt ou Argon2), com salt e custo configurável.

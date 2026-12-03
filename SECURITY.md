# Segurança do Roteirizador Sollus

## Escopo atual

O projeto é publicado como site estático no GitHub Pages. O navegador chama serviços públicos de geocodificação e roteamento. Não coloque chaves privadas, tokens da Semove ou senhas em `index.html`, arquivos JavaScript ou commits.

## Medidas no repositório

- Política CSP para restringir scripts, conexões e imagens aos domínios necessários.
- Política de referrer `no-referrer`.
- Verificação automática do histórico Git com Gitleaks antes da publicação.
- Remoção do token legado da sessão do navegador.

## Limitação importante

Essas medidas reduzem riscos, mas não tornam o aplicativo privado nem impedem a cópia do código. Como GitHub Pages é hospedagem estática, todo código enviado ao navegador pode ser inspecionado. CSP não autentica usuários e não protege uma chave que seja incluída no código cliente.

Para usar uma API privada, é necessário um backend autenticado: manter a credencial em variável de ambiente no servidor, exigir sessão/autorização e limitar requisições. O GitHub Pages sozinho não executa esse backend.

## Se uma credencial for exposta

Revogue ou rotacione imediatamente a credencial no provedor. Apagar o valor do arquivo não invalida uma chave que já tenha sido publicada no histórico Git.

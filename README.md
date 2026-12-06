# Tostão

Registo pessoal de despesas e poupança, baseado no Excel "Track expenses and incomings".
Cada pessoa usa no seu telemóvel e **os dados ficam só nesse telemóvel**: nada é enviado para servidores.

- **iPhone ou Android, pelo link:** abra https://ruirodrigues1993.github.io/tostao/ e adicione ao ecrã principal.
- **Android, ficheiro APK:** [descarregar Tostao.apk](https://github.com/ruirodrigues1993/tostao/releases/latest/download/Tostao.apk) e abrir no telemóvel (autorizar "instalar apps desconhecidas").

Faça cópias de segurança regularmente em **Mais → Cópia de segurança**.

## Como funciona
- `web/` — a app (HTML, sem dependências externas). Publicada no GitHub Pages.
- `.github/workflows/publicar.yml` — a cada alteração no ramo `main`, publica o site e gera o APK (Capacitor) numa Release.
- O APK é assinado com a chave guardada nos segredos `TOSTAO_KEYSTORE_B64` e `TOSTAO_KEYSTORE_PASSWORD`.
  Guarde uma cópia dessa chave fora do GitHub: sem ela não é possível publicar atualizações que se instalem por cima.

Inclui ExcelJS 4.4.0 (MIT) e o tipo de letra Schibsted Grotesk (SIL OFL).
O salário líquido é uma estimativa com as tabelas de retenção de IRS de 2026.

Feito com a ajuda do Claude (IA).

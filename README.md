# GUID ↔ ImmutableId

[**Abrir o conversor**](https://versones.github.io/conversor-guid/) · [Victor na Nuvem](https://victornanuvem.blogspot.com/)

Cole o GUID do Active Directory ou o ImmutableId do Microsoft Entra ID. A ferramenta detecta o formato, converte e gera o comando equivalente em PowerShell. Use o botão de setas para inverter o sentido.

| GUID do AD | ImmutableId em Base64 |
| --- | --- |
| `e2490025-cc2c-4880-bc6e-d38d8cea880c` | `JQBJ4izMgEi8btONjOqIDA==` |

Confira qual atributo o ambiente usa como [sourceAnchor](https://learn.microsoft.com/pt-br/entra/identity/hybrid/connect/plan-connect-design-concepts). O conversor é para identificadores que representam GUIDs de 16 bytes. Ele segue a ordem de bytes do método [Guid.ToByteArray()](https://learn.microsoft.com/pt-br/dotnet/api/system.guid.tobytearray).

Aceita GUIDs com ou sem hífens, chaves ou parênteses e Base64 padrão com ou sem o preenchimento final `==`. A conversão é local, sem chamadas ao Graph, envio dos identificadores ou histórico no site.

## Uso offline

Salve [index.html](https://github.com/versones/conversor-guid/blob/main/index.html) e abra o arquivo no navegador. Não há dependências externas.

## Publicação

O GitHub Pages publica a raiz da branch `main`. Para atualizar o site, edite `index.html`, faça o commit na `main` e acompanhe a implantação na aba Actions.

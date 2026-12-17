# GUID ↔ ImmutableId Converter

[Open the converter](https://versones.github.io/conversor-guid/) · [Abrir em português](https://versones.github.io/conversor-guid/?lang=pt-BR) · [Victor na Nuvem](https://www.victornanuvem.com.br/)

Convert a GUID from Active Directory to a Microsoft Entra ID ImmutableId (Base64) or back. Paste either value to see the result and the equivalent PowerShell command. Select **mS-DS-ConsistencyGuid** for a read-only `Get-ADUser` example.

| Active Directory GUID | Entra ID ImmutableId |
| --- | --- |
| `e2490025-cc2c-4880-bc6e-d38d8cea880c` | `JQBJ4izMgEi8btONjOqIDA==` |

Check which attribute your environment uses as the [sourceAnchor](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/plan-connect-design-concepts). The converter supports 16-byte GUIDs and follows the byte order of [Guid.ToByteArray()](https://learn.microsoft.com/en-us/dotnet/api/system.guid.tobytearray).

It accepts GUIDs with or without hyphens, braces or parentheses, and standard Base64 with or without trailing `==`. Conversion runs locally in the browser. The tool does not send or save your identifiers and has no external dependencies.

## Offline use

Save [index.html](https://github.com/versones/conversor-guid/blob/main/index.html) and open it in your browser. Use **EN** or **PT** to switch languages.

## Em português

Cole um GUID ou um ImmutableId para converter. Clique em **mS-DS-ConsistencyGuid** para consultar o exemplo de PowerShell. Se o campo estiver vazio, confira a configuração do sourceAnchor antes de usar o objectGUID. Para usar offline, salve o arquivo `index.html` e abra no navegador.

## Deployment

GitHub Pages publishes the root of the `main` branch. Commit changes to `index.html` and check the deployment in Actions.

# Passo a passo: confirmar as pendências no `nvlddmkm.sys` 621.47

Objetivo: resolver as pendências marcadas com ⚠️ em `analysis/closed-driver-621/` lendo **só fatos**
(endereços, offsets e tamanhos de acesso) do binário oficial da NVIDIA, no seu próprio computador.

## Regras (as mesmas do projeto original)

- Use o driver que **você instalou** ou extraiu do instalador oficial. Não baixe de fontes duvidosas.
- **Não carregue nem execute nada**: análise estática apenas.
- **Não copie** o binário, a disassembly nem o pseudocódigo descompilado para repositório ou issue.
  Registre apenas: endereço, offset, tamanho do acesso e a conclusão.
- Trabalhe numa **cópia** do arquivo. Se usar um projeto Ghidra compartilhado, mantenha-o somente leitura.

## 0. Preparar (5 min)

1. Localize o driver instalado (versão 621.47):
   `C:\Windows\System32\DriverStore\FileRepository\nv_dispi.inf_amd64_*\nvlddmkm.sys`
   Alternativa: abra o instalador oficial `621.47-desktop-...exe` com 7-Zip e pegue
   `Display.Driver\nvlddmkm.sys`.
2. Copie para uma pasta de trabalho, por exemplo `C:\rea\621.47\nvlddmkm.sys`.
3. Confirme que é o mesmo build das notas (PowerShell):

   ```powershell
   Get-FileHash C:\rea\621.47\nvlddmkm.sys -Algorithm SHA256
   ```

   Deve dar `65d6a3f5d8af3955a3e7026fe650343c9c3101b94c14224164a9d27af6e03774`
   (tamanho 102.285.544 bytes). **Se não bater, pare**: os endereços das notas não valem para esse arquivo.
4. Instale o LLVM (traz `llvm-objdump`) e, opcionalmente, o Ghidra 11+ (precisa de JDK 21).

Endereços abaixo são VAs com ImageBase `0x140000000`, como nas notas.

## 1. Tabela de callbacks: confirmar `+0x120`, `+0x130` e `+0x480`

A tabela `DRIVER_INITIALIZATION_DATA` é preenchida pela função em `0x1461f2e10` (ponteiros para as
trampolins) e `0x1461f3f70`, com tabela de apoio em `0x1413e11c8`.

```powershell
llvm-objdump -d -M intel --no-show-raw-insn `
  --start-address=0x1461f2e10 --stop-address=0x1461f4000 `
  C:\rea\621.47\nvlddmkm.sys > C:\rea\init_fill.txt

Select-String -Path C:\rea\init_fill.txt -Pattern '\+ 0x120\]|\+ 0x130\]|\+ 0x480\]|\+ 0x430\]|\+ 0x390\]'
```

Procure instruções do tipo `mov qword ptr [reg + 0x480], <endereço>`. Para cada offset, anote o
endereço que é gravado e compare:

| Slot | Offset | Esperado (função) | Endereço gravado | Bate com a nota? |
|---|---|---|---|---|
| 36 | `+0x120` | trampolim `0x141998f40` / backing `0x141891550` | ? | ? |
| 38 | `+0x130` | trampolim `0x141998f80` / backing `0x141892090` | ? | ? |
| 144 | `+0x480` | trampolim `0x140e75d80` / backing `0x140e09430` | ? | ? |
| 134 | `+0x430` | (a nota antiga dizia SignalMonitoredFence) | ? | ? |
| 114 | `+0x390` | trampolim `0x140e75da0` / backing `0x140e09d00` | ? | ? |

Se `+0x480` receber `0x140e75d80`, a correção feita nas notas está confirmada.
Se for `+0x430` que recebe esse endereço, o `dxgk.rs` e a ordem do WDK é que estão errados para esse binário, e isso muda a conclusão.

## 2. `SubmitCommandToHwQueue` (a pendência mais importante)

A função de apoio fica em `0x140e09d00`. Em `DxgkDdiSubmitCommandToHwQueue(hAdapter, pArgs)` o segundo
argumento (`rdx` no x64) aponta para `DXGKARG_SUBMITCOMMANDTOHWQUEUE`.

```powershell
llvm-objdump -d -M intel --no-show-raw-insn `
  --start-address=0x140e09d00 --stop-address=0x140e09f00 `
  C:\rea\621.47\nvlddmkm.sys > C:\rea\submit_hwq.txt
```

1. Veja se `rdx` é copiado logo no início (por exemplo `mov rsi, rdx`). Se for, siga o **novo** registrador.
2. Liste todos os acessos `[reg + 0xNN]` ao ponteiro de argumentos e o **tamanho** de cada um:
   `rax/qword ptr` = 8 bytes, `eax/dword ptr` = 4 bytes.
3. Preencha:

| Offset | Tamanho do acesso | Uso aparente |
|---|---|---|
| `+0x08` | ? | ? |
| `+0x10` | ? | ? |
| `+0x18` | ? | ? |
| `+0x1c` | ? | ? |
| `+0x20` | ? | ? |
| `+0x28` | ? | ? |

Leitura dos resultados:
- Se `+0x08` e `+0x10` forem lidos como 8 bytes cada, `+0x18` e `+0x1c` como 4 bytes e `+0x20` como ponteiro,
  a ordem da documentação da Microsoft está certa (fence id `+0x08`, VA `+0x10`, tamanho `+0x18`,
  tamanho dos dados privados `+0x1c`, dados privados `+0x20`) e o `dxgk.rs` precisa ser corrigido.
- Se `+0x10` for lido como 4 bytes e `+0x28` como 8 bytes, o layout do `dxgk.rs` está certo.

## 3. `MapCpuHostAperture` e `UnmapCpuHostAperture`

Funções de apoio: `0x14188f320` (`+0x2e8`) e `0x141899260` (`+0x2f0`). Procedimento igual ao do item 2.

Perguntas a responder para `MapCpuHostAperture`:
- O ponteiro em `+0x10` ou o em `+0x18` é percorrido como lista de índices de página da abertura
  (aquele que o código lê como `pCpuHostAperturePages`)?
- `+0x08` e `+0x0a` são lidos como 2 bytes (SegmentId, PhysicalAdapterIndex)?
- `+0x0c` é lido como 4 bytes (NumberOfPages)?

Para `UnmapCpuHostAperture`: confirme se existe leitura de 2 bytes após o ponteiro (`+0x10`, `+0x12`).

## 4. Ghidra (opcional, para conferir o que o `llvm-objdump` mostrou)

1. File → New Project → Non-Shared. Importe `nvlddmkm.sys` (formato PE, x86:LE:64).
2. Em Import, confirme **Image Base = 0x140000000**. Analise com as opções padrão
   (o arquivo é grande; pode levar vários minutos).
3. Vá a cada endereço com `G`. Use a janela de **Listing** (disassembly) para ler os acessos.
   Use o Decompiler só para se orientar; não copie o texto dele.
4. Não renomeie nem salve alterações em projeto compartilhado.

## 5. O que me trazer de volta

Cole aqui, **sem** a disassembly completa, apenas as tabelas preenchidas dos itens 1 a 3 mais, para
cada função, as 3 a 6 linhas de instrução que mostram os acessos aos offsets (para eu conferir
o tamanho do acesso). Com isso eu:

1. atualizo `wddm-vidmm-vidsch.md` e `wddm-vidpn-display.md` com `[A]` de verdade nas linhas ⚠️;
2. indico exatamente o que corrigir em `dxgk.rs`, se for o caso;
3. atualizo o issue com os fatos confirmados.

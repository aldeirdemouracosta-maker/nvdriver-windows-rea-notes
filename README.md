# nvdriver-windows — notas de REA com offsets WDDM corrigidos

Correções nas notas de engenharia reversa (`analysis/`) do projeto
[`nvdriver/nvdriver-windows`](https://github.com/nvdriver/nvdriver-windows), um driver WDDM 3.3
em Rust (`#![no_std]`) para GPUs NVIDIA, em estágio alpha. Este repositório **não é um fork**:
contém só as notas e os patches. O código do driver fica no projeto original.

Base: commit `bbf9af1` do projeto original. Licença MIT do projeto original mantida (`LICENSE`).
Nenhum binário, firmware ou código descompilado da NVIDIA está incluído.

Issue aberto no projeto original: [nvdriver/nvdriver-windows#51](https://github.com/nvdriver/nvdriver-windows/issues/51)

## O que foi corrigido

Conferência cruzada entre as notas, o código Rust (`kernel-wddm/src/dxgk.rs`) e a ordem dos campos de
`DRIVER_INITIALIZATION_DATA` na documentação da Microsoft (193 campos, 0x608 bytes):

| Nota | Antes | Depois |
|---|---|---|
| `wddm-vidpn-display.md`, `+0x120` (slot 36) | `RecommendFunctionalVidPn` | `QueryCurrentFence` |
| `wddm-vidpn-display.md`, `+0x130` (slot 38) | `RecommendMonitorModes` | `RecommendFunctionalVidPn` |
| `wddm-vidmm-vidsch.md`, `SignalMonitoredFence` | `+0x430` (slot 134) | `+0x480` (slot 144) |
| `wddm-vidmm-vidsch.md`, `DxgkCbNotifyInterrupt` / `NotifyDpc` | `+0x60` / `+0x68` | `+0x80` / `+0x88` |

Os 54 tamanhos de escapes comparados e os 97 slots nomeados do código Rust conferem com as notas e o WDK.

## Pendências (precisam do binário oficial `nvlddmkm.sys`)

Marcadas com ⚠️ nas notas; **não** foram verificadas na disassembly:

- `DXGKARG_SUBMITCOMMANDTOHWQUEUE`: a ordem dos campos na documentação da Microsoft contradiz o layout
  da nota e do Rust (só `pDmaBufferPrivateData` em `+0x20` coincide).
- `DXGKARG_MAPCPUHOSTAPERTURE`: os dois campos de ponteiro parecem ter os nomes trocados no Rust.
- `DXGKARG_UNMAPCPUHOSTAPERTURE`: falta `SegmentId` e `PhysicalAdapterIndex` está fora de posição.
- `DXGKARG_SETROOTPAGETABLE`: `Address` pode ser uma struct aninhada.
- Os pares endereço→nome (VA) das linhas corrigidas continuam sem reverificação.

## Como aplicar os patches no projeto original

A partir do commit `bbf9af1` de `nvdriver/nvdriver-windows`:

```bash
git am patches/all-commits.mbox.patch
```

## Limites

A verificação usou a documentação da Microsoft (que dá a ordem dos campos, sem os tipos, e lista
campos de `union` em sequência) e um cabeçalho antigo do WDK (cópia do ReactOS). Ela confirma a
posição dos slots e dos campos, mas não o comportamento do driver oficial.

# Ctrl Vice — Vice City is ours

Controle o celular do seu personagem no **GTA 6** (Xbox e PS5) diretamente pelo seu celular Android de verdade, conectado ao seu PC pela mesma rede Wi-Fi[span_8](start_span)[span_8](end_span)[span_9](start_span)[span_9](end_span)[span_10](start_span)[span_10](end_span).

> **Aviso legal:** Projeto feito por fãs. Não possui afiliação, patrocínio ou vínculo oficial com a Rockstar Games, Take-Two Interactive, Microsoft ou Sony[span_11](start_span)[span_11](end_span).

---

## Funcionalidades

- **Conexão via Wi-Fi com PIN:** descubra o PC automaticamente na rede local ou conecte-se informando o IP do PC e o PIN exibido na janela do **Ctrl Vice**[span_12](start_span)[span_12](end_span).
- **Controles e sincronização de estado:** deslize para mover, toque para escolher, segure para voltar, deslize para cima para sacar o celular e sincronize quando o celular estiver guardado no jogo[span_13](start_span)[span_13](end_span).
- **Calibração do celular do jogo:** configure a quantidade de apps, apps por linha e a posição do app de Câmera para acompanhar o layout do jogo[span_14](start_span)[span_14](end_span).
- **Giroscópio ou toque:** use o giroscópio do aparelho (quando disponível) ou arraste na tela para olhar ao redor[span_15](start_span)[span_15](end_span).
- **Personalização:** defina seu nome, avatar (foto, desenho ou figurinha 3D) e papel de parede[span_16](start_span)[span_16](end_span).
- **Relatório de falhas:** compartilhe logs facilmente ao abrir uma *issue* caso o app feche inesperadamente[span_17](start_span)[span_17](end_span).

---

## Estrutura do Repositório

- `pc/` — Aplicação desktop em Python (`ctrlvice.py`), dependências (`requirements.txt`), ícone, fundo e script `build_exe.bat`[span_18](start_span)[span_18](end_span).
- `android/` — Projeto Android em Kotlin (`MainActivity.kt`, `PhoneActivity.kt`, `AvatarActivity.kt`, `LensClient.kt`, `MirrorView.kt`, `StandbyView.kt`, `LensView.kt`, etc.) e recursos visuais/traduções[span_19](start_span)[span_19](end_span).
- `assets/` — Ícone, logo, banner e artes do projeto[span_20](start_span)[span_20](end_span).
- `.github/` — *Templates* de *issues* (`bug_report.md` e `feature_request.md`) e *workflow* de build em `.github/workflows/build.yml`[span_21](start_span)[span_21](end_span).

---

## Como Usar

1. **No PC:** abra o `CtrlVice.exe` (ou execute `pc/ctrlvice.py`) na mesma rede Wi-Fi do celular e permita o acesso no Firewall do Windows, se solicitado[span_22](start_span)[span_22](end_span)[span_23](start_span)[span_23](end_span).
2. **No Android:** abra o **Ctrl Vice**, aguarde a busca automática pelo PC ou digite o IP manualmente e insira o **PIN de 4 dígitos** mostrado na tela do PC[span_24](start_span)[span_24](end_span).
3. **Configure e jogue:** ajuste os parâmetros do celular do jogo e comece a controlar pelo Android[span_25](start_span)[span_25](end_span).

---

## Compilando a partir do código-fonte

### PC (Python)
```bash
cd pc
pip install -r requirements.txt
python ctrlvice.py
# Ou gere o executável via build_exe.bat

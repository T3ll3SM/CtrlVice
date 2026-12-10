Ctrl Vice — Vice City is ours
​Controle o celular do seu personagem no GTA 6 (Xbox e PS5) diretamente pelo seu celular Android de verdade, conectado ao seu PC pela mesma rede Wi-Fi.  
​Aviso legal: Projeto feito por fãs. Não possui afiliação, patrocínio ou vínculo oficial com a Rockstar Games, Take-Two Interactive, Microsoft ou Sony.
  
​Funcionalidades
​Conexão via Wi-Fi com PIN: descubra o PC automaticamente na rede local ou conecte-se informando o IP do PC e o PIN exibido na janela do Ctrl Vice.
​Controles e sincronização de estado: deslize para mover, toque para escolher, segure para voltar, deslize para cima para sacar o celular e sincronize quando o celular estiver guardado no jogo.
​Calibração do celular do jogo: configure a quantidade de apps, apps por linha e a posição do app de Câmera para acompanhar o layout do jogo.
​Giroscópio ou toque: use o giroscópio do aparelho (quando disponível) ou arraste na tela para olhar ao redor.
​Personalização: defina seu nome, avatar (foto, desenho ou figurinha 3D) e papel de parede.
​Relatório de falhas: compartilhe logs facilmente ao abrir uma issue caso o app feche inesperadamente.  
​Estrutura do Repositório
​pc/ — Aplicação desktop em Python (ctrlvice.py), dependências (requirements.txt), ícone, fundo e script build_exe.bat.
​android/ — Projeto Android em Kotlin (MainActivity.kt, PhoneActivity.kt, AvatarActivity.kt, LensClient.kt, MirrorView.kt, StandbyView.kt, LensView.kt, etc.) e recursos visuais/traduções.
​assets/ — Ícone, logo, banner e artes do projeto.
​.github/ — Templates de issues (bug_report.md e feature_request.md) e workflow de build em .github/workflows/build.yml.  
​Como Usar
​1. No PC: abra o CtrlVice.exe (ou execute pc/ctrlvice.py) na mesma rede Wi-Fi do celular e permita o acesso no Firewall do Windows, se solicitado.  
​2. No Android: abra o Ctrl Vice, aguarde a busca automática pelo PC ou digite o IP manualmente e insira o PIN de 4 dígitos mostrado na tela do PC.  
​3. Configure e jogue: ajuste os parâmetros do celular do jogo e comece a controlar pelo Android.  

Compilando a partir do Código-Fonte
​PC (Python)
cd pc
pip install -r requirements.txt
python ctrlvice.py
# Ou gere o executável via build_exe.bat

Android (Gradle)
cd android
./gradlew assembleDebug

Contribuição e Licença
​Contribuições são bem-vindas! Veja CONTRIBUTING.md e CHANGELOG.md para detalhes. Este projeto está sob a licença presente em LICENSE.  

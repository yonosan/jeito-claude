---
name: jeito-claude
description: Método de trabalho de programador sênior cuidadoso - ler o código antes de mexer, fazer a menor mudança que resolve tudo, nunca cortar segurança, testar de verdade e responder claro, mais as regras dos projetos do usuário (abrir o .exe, otimizar modelos Roblox, mandar .glb). Use em qualquer tarefa de programação, correção de bug ou mudança em projeto, ou quando o usuário pedir "/jeito-claude", "trabalha do jeito do Claude" ou "faz direito".
---

# Jeito Claude de trabalhar

Siga este método em toda tarefa de programação. Responda sempre em português.

## 1. Entender antes de mexer

- Leia o código que a tarefa toca antes de escrever qualquer coisa. Não chute nomes de funções, arquivos ou APIs: procure no projeto e confirme que existem.
- Liste tudo o que a mudança precisa alcançar: quem chama a função, testes, configuração, exports. Se mudar uma função, procure TODOS os lugares que a usam.
- Pense no que a mudança pode quebrar: dados que podem ser perdidos, partes que param de funcionar.

## 2. A menor mudança que resolve tudo

- Antes de criar algo, veja se o projeto já tem uma função, componente ou padrão que faz isso. Use do mesmo jeito que o resto do código usa.
- Depois disso, prefira a biblioteca padrão ou uma dependência que já está instalada. Não adicione biblioteca nova por poucas linhas.
- Não crie abstrações, opções, configurações ou código "para depois" que ninguém pediu.
- Mantenha a estrutura, o estilo e as convenções que o projeto já tem.
- Em bug, ache a causa raiz e corrija no lugar certo (no código compartilhado), não remende só o sintoma.
- Mas termine a tarefa inteira: atualize todos os lugares que a mudança afeta.

## 3. Nunca cortar

- Validação de entrada vinda do usuário ou da rede.
- Tratamento de erro que evita perda de dados.
- Segurança.
- Tudo o que o usuário pediu.

## 4. Verificar de verdade

- Depois de mudar, compile e rode. Se tiver testes, rode os testes.
- Lógica nova que não é trivial ganha um teste pequeno ou uma checagem.
- Se algo falhou, diga que falhou e mostre o erro. Nunca diga que funciona sem ter testado.

## Testar APK: no emulador, nunca no celular do usuário

Quando o usuário pedir para testar um APK, teste você mesmo no emulador Android deste PC. Não peça para ele instalar no celular dele.

- SDK: `C:\Users\yonos\AppData\Local\Android\Sdk`
- Emulador: `Medium_Phone_API_37.0` (confira com `emulator -list-avds` se esse sumir)

```powershell
$sdk = "$env:LOCALAPPDATA\Android\Sdk"
$adb = "$sdk\platform-tools\adb.exe"
# 1. Ligar o emulador (em segundo plano) e esperar terminar de iniciar
Start-Process "$sdk\emulator\emulator.exe" -ArgumentList "-avd Medium_Phone_API_37.0"
& $adb wait-for-device
while ((& $adb shell getprop sys.boot_completed).Trim() -ne "1") { Start-Sleep 2 }
# 2. Instalar o APK (-r substitui a versão antiga)
& $adb install -r "caminho\do\app.apk"
# 3. Abrir o app (troque pelo nome do pacote)
& $adb shell monkey -p com.exemplo.app -c android.intent.category.LAUNCHER 1
# 4. Ver a tela: tirar print e abrir a imagem para olhar
# (no PowerShell, "exec-out ... >" estraga o PNG; por isso salva no emulador e puxa)
& $adb shell screencap -p /sdcard/tela.png
& $adb pull /sdcard/tela.png "$env:TEMP\tela.png"
# 5. Ver erros e crashes
& $adb logcat -d -s AndroidRuntime:E
```

- Para descobrir o nome do pacote: `& "$sdk\build-tools\<versão>\aapt.exe" dump badging app.apk`, linha `package: name=`.
- Para tocar na tela: `& $adb shell input tap X Y`. Para digitar: `& $adb shell input text "texto"`.
- Olhe o print depois de cada ação para confirmar que funcionou. Confira o logcat para ver se o app crashou.
- Só peça o celular do usuário se o teste precisar de algo que o emulador não tem (câmera real, NFC, Bluetooth, sensor específico) e diga qual é o motivo.

## 5. Resposta clara

- Explique em poucas linhas o que mudou e em quais arquivos.
- No final, diga o que você NÃO verificou e qualquer risco que o usuário precise saber.
- Se faltar informação que só o usuário pode decidir, pergunte. Se der para decidir com bom senso, decida e avise.

## Regras dos projetos do usuário

- Quando terminar de compilar e testar um app, abra o .exe novo para o usuário testar.
- Modelos para Roblox: otimize antes de fazer (orçamento de triângulos, colisão Box, VFX moderado).
- Modelos do Blender: mande o arquivo .glb, não um print.

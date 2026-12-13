# Jarvins v2.1 (app Android com root + módulo Jarvin)

Em **Config** você escolhe como o Jarvins funciona:

1. **IA do módulo (offline)**: cada mensagem vai direto para o comando `jarvin` do módulo
   (como root). Precisa do llama-server e de um modelo .gguf no celular para as conversas.
2. **IA online que usa os comandos do módulo (recomendado)**: a IA online entende o que você
   pede e executa os comandos do módulo pela ferramenta `executar_jarvin`, depois explica o
   resultado. Precisa de um servidor/API compatível com OpenAI que aceite "tools"
   (o Groq com `openai/gpt-oss-120b` aceita).
3. **Só IA online (sem root)**: chat simples.

## Segurança

- Tudo que apaga, desinstala, limpa ou restringe algo pede confirmação do módulo
  ([s/N]); o app mostra uma janela Sim/Não e só responde "s" se você tocar em **Sim**.
- PIN do dono e "Qual número?" também viram janelas.
- A IA só consegue chamar o comando `jarvin` (nada de shell livre) e as saídas dos comandos
  são tratadas como dados, não como instruções.
- **Parar** interrompe o comando em andamento.

## Como usar

1. Instale o módulo `Jarvin-Magisk-v2_3.zip` no Magisk e reinicie.
2. Instale o APK e permita o acesso root quando o Magisk perguntar.
3. A linha abaixo do título mostra `Root ✔ · Módulo Jarvin ✔`.
4. Em Config, escolha o modo 2, informe o servidor, o modelo e a chave da API.
5. Peça, por exemplo: "como está minha bateria?", "libera espaço", "tem vírus no celular?".

No módulo 2.3 ou mais recente que ofereça o instalador, o atalho **Instalar jq** aparece
junto aos comandos. Toque nele para instalar o jq pelo módulo; o app não instala nada
automaticamente.

## Gerar o APK

O workflow **Build APK** compila o app quando há um push em `main`/`master` ou quando
acionado manualmente na aba **Actions**. O APK fica disponível como artifact da execução
e também na Release de pré-lançamento criada por ela; abra **Releases** no GitHub e baixe
`app-debug.apk` no celular.

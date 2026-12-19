# ANDROID X CLOUD

Painel web experimental para acessar um Android remoto pelo navegador do iPhone.

## Estado atual

- [x] Interface web responsiva inicial
- [x] Painel de estado do dispositivo
- [x] Ações de demonstração e tela cheia
- [ ] Backend de sessões
- [ ] Host Linux compatível com Android virtualizado
- [ ] Streaming remoto de tela e canal de entrada
- [ ] Autenticação e isolamento por usuário
- [ ] Testes de compatibilidade de aplicativos

## Executar localmente

Abra `index.html` em um navegador ou publique o repositório como um **Static Site**. Não é necessário build command; o diretório de publicação é a raiz do repositório.

## Arquitetura planejada

1. **Frontend:** HTML, CSS e JavaScript.
2. **Control plane:** API para autenticação, criação e encerramento de sessões.
3. **Android host:** máquina Linux com suporte de kernel e recursos necessários para executar uma solução Android-in-cloud, por exemplo redroid.
4. **Remote display/input:** serviço de streaming interativo (por exemplo, WebRTC) com encaminhamento seguro de toque, teclado e gestos.

## Limitações importantes

A versão atual é somente o painel web. Ela **não executa Android**, não contém Play Store e não transmite uma tela Android real.

Hospedagem estática gratuita pode publicar a interface, mas não fornece por si só um host Linux privilegiado, módulos de kernel, GPU, armazenamento persistente ou recursos suficientes para executar Android virtualizado. Os serviços web gratuitos do Render também têm limites e podem suspender após inatividade. Portanto, não prometemos Android persistente ou jogos em hospedagem gratuita.

A solução Android-in-cloud redroid requer um host Linux com recursos de kernel específicos (como binderfs e outros recursos documentados pelo projeto). O streaming remoto e o suporte a serviços Google precisam ser configurados separadamente. A disponibilidade da Play Store, certificação Google e compatibilidade de cada jogo não são garantidas.

## Segurança

- Nunca exponha ADB diretamente à internet pública.
- Não coloque senhas, tokens ou chaves privadas no frontend ou neste repositório.
- O acesso remoto deverá usar autenticação, TLS e isolamento entre sessões.

## Links técnicos

- [redroid](https://github.com/remote-android/redroid)
- [Requisitos de implantação do redroid](https://github.com/remote-android/redroid-doc/tree/master/deploy)
- [Limitações dos serviços gratuitos do Render](https://render.com/docs/free)

## Aviso

ANDROID X CLOUD é um projeto independente e não é afiliado ao Google, Android ou Render.

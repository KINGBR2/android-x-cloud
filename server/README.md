# ANDROID X CLOUD — plano do servidor

## Estado

O painel web está hospedado no Render. Esta pasta documenta a próxima parte: um servidor Android remoto. **Nenhum Android está iniciado ainda.**

## Arquitetura pretendida

1. **Frontend:** site estático no Render.
2. **Host Android:** máquina Linux ARM64 ou x86_64 com recursos suficientes e suporte do kernel.
3. **Android em container:** redroid, somente depois de validar os recursos do kernel.
4. **Transmissão:** serviço de vídeo/controle compatível com navegador, preferencialmente WebRTC.
5. **Acesso:** autenticação antes de qualquer sessão remota; HTTPS/WSS; sem expor ADB à internet.

## Requisitos que precisam ser verificados no host

- Linux com Docker ou Podman.
- Recursos de kernel exigidos pelo redroid: binderfs, ashmem/memfd, IPv6 e ION/DMA-BUF (conforme a versão/plataforma).
- Memória, CPU e armazenamento suficientes para Android.
- Rede e portas compatíveis com o serviço de streaming.
- Persistência dos dados do Android.

O redroid declara suporte a ARM64 e AMD64, mas exige recursos específicos do kernel. Ter uma VM gratuita não significa que ela seja compatível.

## Restrições do modo gratuito

- O Render continua hospedando apenas o frontend.
- Serviços web gratuitos do Render podem dormir após 15 minutos sem tráfego e não oferecem disco persistente.
- Portanto, o Render Free não será usado como host do Android.
- Um host gratuito alternativo só será aceito depois de testar os requisitos acima. Não presumir desempenho de jogos, GPU ou compatibilidade com Google Play.

## Segurança obrigatória

- Nunca publicar a porta ADB (normalmente 5555) na internet.
- Não colocar senhas, tokens ou chaves no frontend ou neste repositório.
- Não permitir sessões anônimas.
- Usar HTTPS/WSS e autenticação no gateway de streaming.

## Próxima etapa técnica

Selecionar um host gratuito compatível e executar uma verificação de kernel/arquitetura antes de instalar o Android. Se o host não passar, parar nessa etapa em vez de publicar um serviço inseguro ou fingir que o dispositivo está conectado.

## Referências

- redroid: https://github.com/remote-android/redroid-doc
- Requisitos de implantação: https://github.com/remote-android/redroid-doc/blob/master/deploy/README.md
- Limites do Render Free: https://render.com/docs/free

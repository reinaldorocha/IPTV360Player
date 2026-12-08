[English](README.en.md)

# IPTV360Player

**O IPTV360Player é um aplicativo de IPTV desenvolvido para Xbox 360.** Ele permite conectar uma conta Xtream Codes ou uma lista M3U do próprio usuário para navegar e reproduzir TV ao vivo, filmes e séries. O aplicativo não fornece canais nem mídia.

O repositório público distribui atualmente os binários do aplicativo. O código-fonte está planejado para uma publicação futura.

## Capturas de tela

As imagens abaixo mostram telas do IPTV360Player na versão atual, todas com o tema escuro. O catálogo e os textos de conteúdo são fictícios e foram carregados por um servidor local de demonstração; nenhuma conta ou credencial de provedor aparece nas capturas.

| Início | Configurações | Conta IPTV |
| --- | --- | --- |
| ![Tela inicial](screenshots/xbox360/home.png) | ![Configurações](screenshots/xbox360/settings.png) | ![Cadastro de uma conta IPTV](screenshots/xbox360/account-setup.png) |

| TV: categorias | TV: canais e guia | Busca |
| --- | --- | --- |
| ![Categorias de TV](screenshots/xbox360/tv-categories.png) | ![Lista de canais e guia de programação](screenshots/xbox360/tv-guide.png) | ![Busca](screenshots/xbox360/search.png) |

| Filmes: categorias | Filmes: catálogo | Detalhes do filme |
| --- | --- | --- |
| ![Categorias de filmes](screenshots/xbox360/movie-categories.png) | ![Catálogo de filmes](screenshots/xbox360/movie-list.png) | ![Detalhes do filme](screenshots/xbox360/movie-details.png) |

| Séries: categorias | Detalhes da série, temporadas e episódios | Favoritos |
| --- | --- | --- |
| ![Categorias de séries](screenshots/xbox360/series-categories.png) | ![Detalhes da série com temporadas e episódios](screenshots/xbox360/series-details.png) | ![Tela de favoritos](screenshots/xbox360/favorites.png) |


## Recursos

- Conexão com uma conta Xtream Codes ou lista M3U fornecida pelo usuário.
- Vários perfis locais, com opção de escolher qual conta usar.
- Navegação por categorias de TV ao vivo, filmes e séries.
- Capas e metadados disponíveis do provedor, incluindo backdrop, sinopse, elenco, temporadas e episódios.
- Guia de programação ao vivo quando o provedor oferece dados EPG compatíveis.
- Favoritos e busca dentro da categoria selecionada.
- Controle parental, tema claro ou escuro, cor de destaque e preferências de layout.
- Reprodução de streams compatíveis pelo FFmpeg. A compatibilidade depende do provedor, da rede, do formato de mídia e do hardware do Xbox 360.
- Verificação de atualizações assinadas antes da instalação.

Os metadados variam entre provedores. Se não houver capa, descrição, elenco, dados de episódios ou EPG, o aplicativo não inventa essas informações. Listas M3U geralmente oferecem metadados menos estruturados que Xtream.

## Idiomas

A interface está disponível em inglês, português do Brasil e espanhol. O árabe tem tradução parcial; textos sem tradução para árabe usam inglês.

## Download e instalação

1. Acesse [Releases](https://github.com/reinaldorocha/IPTV360Player/releases) e baixe o pacote para Xbox 360.
2. Extraia o pacote em um armazenamento gravável do Xbox.
3. No Aurora, execute `default.xex` e mantenha juntos o launcher, o XEX principal e os arquivos do pacote.
4. Em **Configurações → Conta**, adicione uma conta Xtream ou uma lista M3U e selecione-a para conectar.
5. Consulte as instruções da release para os detalhes de instalação do pacote.

Os arquivos da release podem incluir o XEX do aplicativo, o launcher, a capa do Aurora e hashes SHA-256.

## Como funciona

1. A tela de conta salva localmente o tipo de lista e os dados de conexão.
2. O modo Xtream autentica na API do provedor e carrega os catálogos de TV ao vivo, filmes e séries conforme a navegação. O modo M3U interpreta a lista e suas entradas.
3. Capas, metadados e programação são obtidos do provedor quando os endpoints correspondentes estão disponíveis.
4. Ao iniciar a reprodução, o aplicativo monta a URL do stream selecionado e usa o FFmpeg para demultiplexar e decodificar formatos compatíveis. Os caminhos de vídeo e áudio do Xbox apresentam o resultado.
5. O launcher do Xbox consulta metadados de atualização assinados. O aplicativo valida a assinatura e o hash do pacote antes de aceitar uma atualização.

**Armazenamento de credenciais:** no Xbox 360, os dados salvos do provedor ficam localmente sem criptografia. Um provedor que usa HTTP simples não criptografa credenciais nem o tráfego de mídia. Use apenas endereços e redes em que confia. O IPTV360Player não intermedeia nem fornece serviço IPTV.

## Base de desenvolvimento

O projeto foi adaptado do [Tube360](https://github.com/revive360/tube360), um projeto independente de reprodução de mídia para Xbox 360. O IPTV360Player substitui a navegação e o catálogo originais por recursos para contas, listas e provedores IPTV.

O código de desenvolvimento usa C++20 e CMake. A compilação para Xbox 360 utiliza componentes comunitários:

- [XSDK](https://github.com/xenosworks/xsdk) — SDK homebrew e toolchain PowerPC para Xbox 360.
- [vulkan4xenon](https://github.com/xenosworks/vulkan4xenon) — implementação Vulkan para Xenon.
- [SDL-xenon](https://github.com/xenosworks/SDL-xenon) — versão do SDL para Xbox 360.
- [FFmpeg](https://ffmpeg.org/) — demultiplexação e decodificação de mídia.
- [Mbed TLS](https://github.com/Mbed-TLS/mbedtls) e [curl](https://curl.se/) — componentes de transporte HTTP/TLS.

O projeto também usa bibliotecas, fontes e ícones de terceiros. As licenças e os avisos correspondentes devem acompanhar cada distribuição. O repositório público ainda não contém o código-fonte do aplicativo.

## Limitações

- Os provedores têm comportamentos diferentes; podem rejeitar ou limitar solicitações e omitir metadados.
- EPG e capas dependem dos dados do provedor e do acesso à rede.
- Listas M3U podem não conter metadados estruturados de categorias, temporadas ou episódios.
- A reprodução depende da compatibilidade do stream e dos limites do hardware do Xbox 360.
- O código-fonte do aplicativo ainda não está neste repositório.

## Links

- [Releases e downloads](https://github.com/reinaldorocha/IPTV360Player/releases)
- [Problemas e sugestões](https://github.com/reinaldorocha/IPTV360Player/issues)
- [Descrição do projeto](https://github.com/reinaldorocha/IPTV360Player)

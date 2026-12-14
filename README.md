# The Godfather — recompilação para Windows

Projeto experimental para a edição **The Godfather: The Game (USA) (Limited Edition), PS2, SLUS-21406**. A recompilação usa a própria ISO do jogador. O runtime vem de [ps2-native-recomp](https://github.com/exoteric33/ps2-native-recomp), que mantém sua licença MIT na subpasta.

## Compilar e jogar no Windows 11

1. Extraia esta pasta em um caminho curto, como `C:\RecompGodfather`.
2. Abra `ps2-native-recomp\Start.cmd`, escolha **Add a game** e selecione a ISO da edição indicada acima.
3. Clique em **Build**. O programa instala as ferramentas de compilação na própria pasta. Depois use **Play**.
4. Para testar o mapa de teclado e o F10, com o jogo fechado, copie `perfil\keys.ini` e `perfil\switches.txt` para a pasta do jogo em `ps2-native-recomp\games\<nome>`. Se esses arquivos já existirem, guarde uma cópia antes de substituir.

O [guia de teste](TESTE.md) descreve as verificações da alpha.

## Conteúdo

- `ps2-native-recomp/` contém o runtime, o recompilador e a ferramenta de build.
- `perfil/` contém o mapa de controles, a configuração experimental e o patch opcional de 60 FPS.

Este pacote contém código-fonte. O executável do jogo é gerado durante a compilação na máquina do jogador.

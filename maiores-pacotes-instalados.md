## 1 - Usando o comando dpigs (Recomendado)
A maneira mais direta e legível é através do utilitário dpigs, que faz parte do pacote debian-goodies. Ele exibe os pacotes que ocupam mais espaço no disco por padrão. 

Instalação:<br>
```bash
sudo apt install debian-goodies
```

Comando para listar os 10 maiores (em formato legível):<br>
```bash
dpigs -H
```

Para listar uma quantidade específica (ex: os 20 maiores):<br>
```bash
dpigs -n 20 -H 
```
## 2. Usando dpkg-query (Sem instalar pacotes extras)
Se você não quiser instalar nada novo, pode usar uma combinação de comandos nativos do sistema para formatar a saída do dpkg e ordená-la:

```bash
dpkg-query --show --showformat='${Installed-Size}\t${Package}\n' | sort -rn | head -n 20
```
## 3. Usando o aptitude (Interface TUI)
Se você prefere uma interface visual no terminal, o aptitude permite ordenar pacotes por tamanho de instalação: 

* Abra o programa: sudo aptitude
* Pressione S (S maiúsculo) para abrir o diálogo de ordenação.
* Digite installsize e dê Enter.
* Navegue pelas categorias para ver os pacotes ordenados pelo tamanho que ocupam no sistema.

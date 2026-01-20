# Remover versões de kernel mais antigas

No Debian 13 (Trixie), o gerenciador de pacotes apt já vem configurado por padrão para proteger as duas versões mais recentes do kernel (o atual e o anterior imediato). 
Para remover automaticamente todos os kernels antigos e manter apenas os dois últimos, utilize o comando: 

```bash
sudo apt --purge autoremove
```

Explicação do Comando:
* autoremove: Identifica e remove pacotes que foram instalados como dependências, mas que não são mais necessários (incluindo kernels antigos que não estão marcados para proteção).
* --purge: Além de remover os arquivos do kernel, ele apaga os arquivos de configuração residuais associados. 

Observações Importantes:

1. Proteção Nativa: Desde a versão 2.4.5 do `apt` , o sistema é programado para proteger dois kernels (o que está em execução e o último instalado anteriormente).
2. Verificação: Antes de rodar o comando, você pode verificar qual kernel está em uso com `uname -r` e listar todos os instalados com `dpkg --list | grep linux-image`.
3. Kernels Manuais: Se você instalou algum kernel manualmente (compilado por você ou via pacote .deb externo), o `autoremove` pode não detectá-lo. Nesses casos, a remoção deve ser feita manualmente via `sudo apt purge [nome-do-pacote].
4. Atualização do GRUB: O comando `autoremove` geralmente dispara a atualização do menu de inicialização automaticamente, mas você pode garantir que o menu esteja limpo rodando `sudo update-grub` em seguida.

# linux-script-apache

Script simples para instalar Apache e publicar um site de exemplo automaticamente.

## O que faz
- Atualiza o sistema
- Instala Apache, wget e unzip
- Baixa um repositório de exemplo e copia os arquivos para /var/www/html

## Requisitos
- Debian/Ubuntu (ou derivados)
- Conexão com a internet
- Permissões de root (sudo)

## Uso
```bash
chmod +x instalar_site.sh
sudo ./instalar_site.sh
```

## Observações
- O script sobrescreve o conteúdo de /var/www/html.
- Para usar outro site, edite a URL no comando `wget` dentro do script.

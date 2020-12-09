# Problema com invalid hostname.

Para hostnames que possuem "_" na compoisção do nome, o Scrapy apresenta erro de invalid hostname.

Verifique se o pacote idna foi instalado junto com o Twister, caso tenha basta remove-lo.

`pip uninstall idna`


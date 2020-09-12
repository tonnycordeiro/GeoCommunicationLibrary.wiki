<p>M&uacute;ltiplos sensores est&atilde;o dispon&iacute;veis em dispositivos m&oacute;veis com o SO Android e s&atilde;o integrados &agrave; API deste. Os principais sensores baseados em sistemas de coordenadas, descritos na tabela ao lado, s&atilde;o fundamentais &agrave; biblioteca.
</p>
<p>
As solu&ccedil;&otilde;es mais apropriadas para determina&ccedil;&atilde;o da orienta&ccedil;&atilde;o de dispositivos envolvem a fus&atilde;o desses sensores, de forma que uns possam compensar os erros dos outros. Entre as diversas t&eacute;cnicas para interpreta&ccedil;&atilde;o das informa&ccedil;&otilde;es dos 3 sensores, optou-se por implementar na biblioteca o filtro DNRF (Drift &amp; Noise Removal Filter), que reduz erros causados pela integra&ccedil;&atilde;o do sinal do girosc&oacute;pio.</p>




[[https://github.com/tonnycordeiro/TCC_Library/blob/master/documentation/OrientacaoDaBussola.png|alt=OrientacaoDaBussola]]

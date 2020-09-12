<p>M&uacute;ltiplos sensores est&atilde;o dispon&iacute;veis em dispositivos m&oacute;veis com o SO Android e s&atilde;o integrados &agrave; API deste. Os principais sensores baseados em sistemas de coordenadas, descritos na tabela ao lado, s&atilde;o fundamentais &agrave; biblioteca.
</p>
<p>
As solu&ccedil;&otilde;es mais apropriadas para determina&ccedil;&atilde;o da orienta&ccedil;&atilde;o de dispositivos envolvem a fus&atilde;o desses sensores, de forma que uns possam compensar os erros dos outros. Entre as diversas t&eacute;cnicas para interpreta&ccedil;&atilde;o das informa&ccedil;&otilde;es dos 3 sensores, optou-se por implementar na biblioteca o filtro DNRF (Drift &amp; Noise Removal Filter), que reduz erros causados pela integra&ccedil;&atilde;o do sinal do girosc&oacute;pio.</p>

<table>
<tbody>
<tr>
<td style="width: 0px; text-align: center;"><strong>Sensor </strong></td>
<td style="width: 0px; text-align: center;"><strong>&nbsp;O que mede?</strong></td>
<td style="width: 0px; text-align: center;"><strong>Problemas comuns</strong></td>
</tr>
<tr>
<td style="width: 0px;">&nbsp;Aceler&ocirc;metro&nbsp;</td>
<td style="width: 0px;">Acelera&ccedil;&atilde;o linear (m/s&sup2;)<br />&nbsp;</td>
<td style="width: 0px;">&nbsp;A for&ccedil;a da gravidade deve ser desassociada da acelera&ccedil;&atilde;o; dist&uacute;rbios em movimentos de inclina&ccedil;&atilde;o.</td>
</tr>
<tr>
<td style="width: 0px;">&nbsp;B&uacute;ssola digital</td>
<td style="width: 0px;">&nbsp;Campo magn&eacute;tico (&micro;T)</td>
<td style="width: 0px;">&nbsp;Interfer&ecirc;ncias magn&eacute;ticas, que s&atilde;o comuns a diversos ambientes (ex: Figura 1)</td>
</tr>
<tr>
<td style="width: 0px;">&nbsp;Girosc&oacute;pio</td>
<td style="width: 0px;">&nbsp;Velocidade rotacional (rad/s)</td>
<td style="width: 0px;">Apresentam erros de polariza&ccedil;&atilde;o (bias) e deriva t&eacute;rmica (drift).</td>
</tr>
</tbody>
</table>

[[https://github.com/tonnycordeiro/TCC_Library/blob/master/documentation/OrientacaoDaBussola.png|alt=OrientacaoDaBussola]]

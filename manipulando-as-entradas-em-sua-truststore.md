1. Verifique na _Ferramenta de Gerenciamento de Chave e Certificado **(keytool)**_ instalada em sua máquina, a existência das entradas do(s) certificados necessários ao envio de sua requisição.

    `C:\> keytool -list -keystore "C:\caminho_para_minha_trustStore\cacerts"`

[![Verificar Certificados](https://github.com/imap-nti/siam/blob/master/images/verificar%20certificados.png)](https://github.com/imap-nti/siam/blob/master/images/verificar%20certificados.png)


2. Caso não tenha as devidas entradas em sua truststore, [baixe o certificado atual](https://github.com/imap-nti/siam/wiki/baixando-o-certificado) e [instale](https://github.com/imap-nti/siam/tree/master/truststore#keytool) como no seguinte exemplo:

    `C:\> keytool -import -noprompt -trustcacerts -file "C:\homologacao.imap.org.br.cer" -keystore "C:\caminho_para_minha_trustStore\cacerts" -storepass changeit -alias homologacao.imap.org.br`

[![Importar certificado](https://github.com/imap-nti/siam/blob/master/images/importar%20certificado.png)](https://github.com/imap-nti/siam/blob/master/images/importar%20certificado.png)
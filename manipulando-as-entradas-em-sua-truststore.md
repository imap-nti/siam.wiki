1. Verifique na ferramenta de gerenciamento de chave e certificado instalada em sua máquina **(keytool)**, a existência das entradas do(s) certificados necessários ao envio de sua requisição.

    `C:\> keytool -list -keystore "C:\caminho_para_minha_trustStore\cacerts"`

2. Caso não tenha as devidas entradas em sua truststore, instale-as como no seguinte exemplo:

    `C:\> keytool -import -noprompt -trustcacerts -file "C:\homologacao.imap.org.br.cer" -keystore "C:\caminho_para_minha_trustStore\cacerts" -storepass changeit -alias homologacao.imap.org.br`
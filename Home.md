## Bem vindo ao SIAM nfse-ws wiki!

Neste portal, você irá obter as informações necessárias para realizar a manipulação de notas fiscais eletrônicas através do [_web service_](https://www.google.com.br/search?q=webservice) provido pelo [SIAM](https://siam.org.br).

As operações disponibilizadas são as [seguintes](https://github.com/imap-nti/siam/blob/master/xml/wsdl.xml#L72-L93):

* [Validação](https://github.com/imap-nti/siam/blob/master/java/siam_client/src/siam_client/Siam_client.java#L42) dos xmls.
* [Envio](https://github.com/imap-nti/siam/blob/master/java/siam_client/src/siam_client/Siam_client.java#L44) do RPS.
* [Consulta](https://github.com/imap-nti/siam/blob/master/java/siam_client/src/siam_client/Siam_client.java#L45) das notas existentes.
* [Cancelamento](https://github.com/imap-nti/siam/blob/master/java/siam_client/src/siam_client/Siam_client.java#L46) de notas fiscais.
    * Verificar [lista de motivos](https://siam.org.br/siaWebServiceNfse.cfm) para o cancelamento das notas.

Para a **homologação** de seu cliente, você poderá utilizar o seguinte ambiente: [https://homologacao.imap.org.br/siam/nfse.svc](https://homologacao.imap.org.br/siam/Nfse.svc?wsdl)

Para o envio em **produção**, você poderá utilizar o seguinte ambiente: [https://ws.imap.org.br/siam/nfse.svc](https://ws.imap.org.br/siam/nfse.svc?wsdl)

Será necessária também, a ativação do seu prestador e utilização de certificado digital [ICP-Brasil](http://www.iti.gov.br/icp-brasil) correspondente, para comunicação com os ambientes de homologação e produção.

Até!
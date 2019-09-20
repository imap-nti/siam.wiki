1. **"Prestador não foi encontrado!"**

    1. O **CPF** ou **CNPJ** do prestador informado, não foi encontrado na base do _SIAM_.
        1. Verificar os itens: [#1](https://github.com/imap-nti/siam/blob/master/xml/EnviarLoteRpsSincronoEnvio.xml#L6) e [#2](https://github.com/imap-nti/siam/blob/master/xml/EnviarLoteRpsSincronoEnvio.xml#L49)

    2. O Prestador não está habilitado no _SIAM_ para o **envio de notas fiscais eletrônicas**.

2. **"Não foi possível realizar a inclusão do Lote por conta da existência de um lote com mesmo número!"**

    1. No lote de _RPS_ enviado, o elemento **NumeroLote** consta na base do _SIAM_ como sendo de um envio anterior.
        1. Verificar o item: [#3](https://github.com/imap-nti/siam/blob/master/xml/EnviarLoteRpsSincronoEnvio.xml#L4)

3. **"Não foi possível realizar a inclusão do RPS por conta da existência de um RPS com mesmo numero/serie para este prestador."**

    1. No lote de _RPS_ enviado, os elementos **Numero**/**Serie** constam na base do _SIAM_ como sendo de um envio anterior.
        1. Verificar os itens: [#4](https://github.com/imap-nti/siam/blob/master/xml/EnviarLoteRpsSincronoEnvio.xml#L15,L16)

4. **"Item de servico inválido!"**

    1. No _RPS_ enviado, o elemento **ItemListaServico** está formatado incorretamente e/ou conta com um valor inválido.
        1. Verificar o item: [#5](https://github.com/imap-nti/siam/blob/master/xml/EnviarLoteRpsSincronoEnvio.xml#L39)

5. **"Não foi possível realizar a inclusão da NFSE por conta da inexistência do município de prestação."**

    1. No _RPS_ enviado, o elemento **CodigoMunicipio** conta com um valor inválido para o número do município.
        1. Verificar o item: [#6](https://github.com/imap-nti/siam/blob/master/xml/EnviarLoteRpsSincronoEnvio.xml#L42)

6. **"Não foi possível realizar a inclusão da NFSE por conta da inexistência do CNAE informado!"**

    1. No _RPS_ enviado, o elemento **CodigoCnae** conta com um valor inválido para o número do **CNAE**.
        1. Verificar o item: [#7](https://github.com/imap-nti/siam/blob/master/xml/EnviarLoteRpsSincronoEnvio.xml#L40)

7. **"Formato da competência inválido!"**

    1. No _RPS_ enviado, o elemento **Competencia** conta com um valor inválido.
        1. Verificar o item: [#8](https://github.com/imap-nti/siam/blob/master/xml/EnviarLoteRpsSincronoEnvio.xml#L22)

8. **"Não foi possível realizar a inclusão da NFSE por conta da existência de múltiplos prestadores no lote enviado!"**

    1. No _RPS_ ou lote enviado, o elemento **Prestador** deverá ser preenchido com o mesmo CPF ou CNPJ definido no elemento **LoteRps**.
        1. Verificar o item **LoteRps** em: [#9](https://github.com/imap-nti/siam/blob/master/xml/EnviarLoteRpsSincronoEnvio.xml#L3-L7)
        2. Verificar o item **Prestador** em: [#10](https://github.com/imap-nti/siam/blob/master/xml/EnviarLoteRpsSincronoEnvio.xml#L47-L52)

9. **"Informe o CpfCnpj ou DocumentoEstrangeiro do Tomador!"**

    1. No _RPS_ enviado, o elemento **CpfCnpj** ou **DocumentoEstrangeiro** deverá constar aninhado ao elemento **IdentificacaoTomador**.
        1. Verificar o item: [#11](https://github.com/imap-nti/siam/blob/master/xml/EnviarLoteRpsSincronoEnvio.xml#L54-L58)

10. **"Informe o CodigoPais do tomador!"**

    1. Para o caso do tomador possuir um **DocumentoEstrangeiro**, o elemento **CodigoPais** deverá constar obrigatóriamente no elemento **Endereço** do **Tomador**.
        1. Verificar o item: [#12](https://github.com/imap-nti/siam/blob/master/xml/EnviarLoteRpsSincronoEnvio.xml#L67)
        2. Verificar a sessão: [#13](https://github.com/imap-nti/siam/wiki/tomador-estrangeiro)

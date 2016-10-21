### Configuração:

Altere o arquivo de configuração para funcionar de acordo com o esperado:
Ele fica localizado em: `com/liferay/gs/testFramework/configuration.properties`

environment=`URL da pagina inicial`
> Exemplo: http://www.google.com.br

linkToLogOut=`URL de logout`
> Exemplo: :8080/c/portal/logout

SeleniumGridMachine=`URL de acesso ao Selenium Grid`
> Exemplo: http://cloud-10-0-40-32:5555/wd/hub

browser=`browser padrão`
> Exemplo: firefox, chrome, ie, phantomjs ou default(para ambiente localhost)

time-out=`time out padrão`
> Exemplo: 30 (tempo definido em segundos)

PhantomJS_Path=`Caminho até o executável do PhantomJS`
> Exemplo: /executables/phantomjs-2.1.1-macosx/bin/phantomjs

GeckoDriver_Path=`Caminho até o executável do GeckoDriver`
> Exemplo: /executables/geckodriver

PathWithAttachFiles=`Caminho onde ficam localizadas as imagens nos browsers remotos.`
> Exemplo: C:\\\\screenshots\\

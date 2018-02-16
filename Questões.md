
**1. O que é On-Demand Resources?** 
On-Demand Resources é uma API criada para obtenção e gerenciamento de recursos para as aplicações na medida em que estes forem necessários, permitindo assim a construção de aplicações menores e a realização de downloads mais otimizados por parte do usuário. Outro fator importante é que o bom uso do ODR permite as aplicações serem lançadas de forma mais rápida.
  
**2. Quando o On-Demand Resources foi criado?**
Junto com o iOS 9 em 2015.
  
**3. Para que o On-Demand Resources foi criado?** 
  Para reduzir o tamanho inicial dos aplicativos, fazendo com que o conteúdo fique hospedado de forma separada do bundle principal, o que torna o download desses dados mais eficaz e o conteúdo do aplicativo mai rico.
  
**4. Quais os benefícios de utilizar On-Demand Resources?** 
  - Tamanho do app (base) menor; 
  - Carregamento "lento" de recursos do aplicativo (Recursos são requisitados quando o é mais provável de serem usados), isso evita uso de desnecessário de espaço de armazenamento;
  - Armazenamento remoto para recursos raramente utilizados;
  - Armazenamento remoto para recursos in-app purchase;
    https://developer.apple.com/library/content/documentation/FileManagement/Conceptual/On_Demand_Resources_Guide/
    
**5. Quais os malefícios de utilização do On-Demand Resources?**
  Não há uma definição clara dos malefícios, no entanto, caso o usuário de uma aplicação precise usar um recurso que depende de um resources a ser ainda baixado e ele não tiver acesso a internet no momento, pode ser impedido de usar esse recurso.
  
**6. Em quais casos não é eficiente utilizar On-Demand Resources?**
  Em recursos e arquivos que fazem parte do uso essencial da aplicação. Exemplos: em um jogo, os arquivos que compõem o menu são essenciais para a utilização da aplicação, então torna-se ineficiente ter de baixá-los fora do aplicativo principal.
    
**7. Que tipos de arquivos podem ser transmitidos via On-Demand Resources?**
    Os arquivos transmitidos podem ser de qualquer tipo suportado pelo bundle:

| Tipo                    | Catalogo de assets | Arquivo |
| ----------------------- | ------------------ | ------- |
| Data file               | ✓                  | ✓       |
| Image                   | ✓                  | ✓       |
| OpenGL shader           | –                  | ✓       |
| SpriteKit particle      | –                  | ✓       |
| SpriteKit scene         | –                  | ✓       |
| SpriteKit texture atlas | ✓                  | ✓       |
| Apple TV Image Stack    | ✓                  | ✓       |

Exceto por código executável(Swift, Obj-C, C e C++), arquivos gerados por linguagens de script podem ser tratados como on-Demand Resources, bem como todos arquivos suportados pelos bundles na tabela anterior.

**8. Quais são os tipos de conteúdo mais disponibilizadas via On-Demand Resources?**
  Não há nenhum dado do tipo disponível, mas todas as referências citam imagens, sons e outros recursos específicos de uma funcionalidade de um app ou parte do jogo em que o usuário pode precisar apenas em momentos específicos.
  
**9. Quais plataformas da Apple tem o On-Demand Resources e a partir de que versão? É possível alguma integração entre o On-Demand Resources de cada uma?** 
  O ODR contempla até o momento apenas para iOS 9+ e o tvOS, os limites de armazenamento são basicamente os mesmos para cada plataforma. Considerando que o limite de tamanho para o app bundle na tvOS é de 4GB, o ODR torna-se uma ferramenta importantíssima para ser aplicada aos apps da Apple TV que requerem grande espaço de armazenamento.
  https://developer.apple.com/library/content/documentation/General/Conceptual/AppleTV_PG/OnDemandResources.html
  https://code.tutsplus.com/tutorials/an-introduction-to-on-demand-resources-on-ios-and-tvos--cms-24929 
  
**10. Existe diferenças de funcionamento da framework em cada OS da Apple? Estas diferenças poderiam prejudicar apps multi-plataforma?**
  O funcionamento do ODR tanto no iOS como no tvOS é basicamente o mesmo, assim como praticamente todo código Swift é semelhante nas duas plataformas. Portanto, isso não se torna uma dificuldade para apps multi-plataforma.
  
**11. Há alguma burocracia para utilizar On-Demand Resources em um aplicativo?**
  Na verdade a utilização do ODR é bastante simplificada em termos técnicos, já que o seu uso em código foi facilitado ao máximo possível. Contudo, existe o fato de que caso escolha usar seu próprio web server - permitido apenas em período de desenvolvimento, exceto para corporações -  este servidor precisa estar em conformidade com os **Server Security Requirements** da Apple, que inclui, por exemplo, uma conexão SSL. 
  https://developer.apple.com/library/content/documentation/FileManagement/Conceptual/On_Demand_Resources_Guide/IntrotoHostingODR.html#//apple_ref/doc/uid/TP40015083-CH17-SW1
  
**12. Como funciona o Ciclo de Vida do On-Demand Resources?**
  Quando o aplicativo é baixado, vem somente com os pré-requisitos de ODR, conforme o usuário interage com a aplicação, esta solicita tags que representam o conjunto de recursos e usa esses recursos associados a elas, após, informa o sistema que concluiu as tarefas usando essas tags. Um tempo após essas operação o sistema remove uma ou mais dessas tags.
  
**13. Como fazer o debug do On-Demand Resources?**   
ODR oferece recursos para depurar problemas com transferência de arquivos, espaço de armazenamento e estado inesperado.   
**Problemas com transferência de arquivos** são dividido em 3 segmentos:      
**Problemas de rede:** onde na documentação é disponibilizado o exemplo de código [Reachability](https://developer.apple.com/library/content/samplecode/Reachability/Introduction/Intro.html), que verifica o tipo de conexão e pode especificar se determinado nó de rede está acessível e outros problemas comuns de rede.
**Tamanho do pacote de assets:** Quando um pacote de assets é grande e pode levar muito tempo para baixar. Para essas situação é recomendado fazer testes de downloads em diferentes situações.    
**Recursos inexistentes:** este erro ocorre quando tags são inválidas e pode ser tratado pelos métodos [beginAccessingResourcesWithCompletionHandler:](https://developer.apple.com/documentation/foundation/nsbundleresourcerequest/1614840-beginaccessingresourceswithcompl) que define o código de error para **NSBundleOnDemandResourceInvalidTagError** e [conditionallyBeginAccessingResourcesWithCompletionHandler:](https://developer.apple.com/documentation/foundation/nsbundleresourcerequest/1614834-conditionallybeginaccessingresou?language=objc) onde o mais comum é errar a digitação na lista tags, para essa situação se deve comparar as tags do objeto com as tags do projeto usando [NSBundleResourceRequest](https://developer.apple.com/documentation/foundation/nsbundleresourcerequest).     
**Problemas com espaço de armazenamento** podem ocorrer por exceder o espaço máximo de 2GB de armazenamento em uso ou por exceder o armazenamento do sistema. O primeiro caso pode ocorrer com a chamadas dos métodos [ beginAccessingResourcesWithCompletionHandler:](https://developer.apple.com/documentation/foundation/nsbundleresourcerequest/1614840-beginaccessingresourceswithcompl) ou [conditionallyBeginAccessingResourcesWithCompletionHandler:](https://developer.apple.com/documentation/foundation/nsbundleresourcerequest/1614834-conditionallybeginaccessingresou?language=objc) que retorna o erro **NSBundleOnDemandResourceExceededMaximumSizeError** no completion, nesse caso, é possível liberar espaço enviando [endAccessingResources](https://developer.apple.com/documentation/foundation/nsbundleresourcerequest/1614843-endaccessingresources) de uma tag para [NSBundleResourceRequest](https://developer.apple.com/documentation/foundation/nsbundleresourcerequest). Também é possível desalocar recursos de uma tag.Para o segundo caso que é exceder a memória do sistema, ele pode ocorrer por solicitar um recurso que exige mais memória do que a que está disponível, [beginAccessingResourcesWithCompletionHandler:](https://developer.apple.com/documentation/foundation/nsbundleresourcerequest/1614840-beginaccessingresourceswithcompl) retorna o código desse erro para **NSBundleOnDemandResourceOutOfSpaceError**. Esse tipo de erro também pode ocorrer quando não há espaço na memória cache e é preciso liberar espaço, este caso também pode ocorrer com a aplicação em segundo plano.  
**Estado inesperado:** Para este caso é recomendado abrir o medidor de depuração de disco durante a execução da aplicação que indica o seu estado atual, onde é mostrado o status de cada tag e o tamanho dela.
 
Mais detalhes em: https://developer.apple.com/library/content/documentation/FileManagement/Conceptual/On_Demand_Resources_Guide/DebugTips.html
  
14. O que fazer quando ocorre um erro na transmissão do Resources via On-Demand?
  Não há nada em específico de como tratar o erro, porém o arquivo é inacessível até o download ser completado, assim, provavelmente é preciso reiniciar o download do resource.
  Existe uma forma de saber os estados de um determinado resource, para isso é preciso abrir a aba Disk Gauge no modo debug do Xcode e verificar se o resource em questão está em "Partially Downloaded", ou seja, houve um erro durante o download do resource.
  
15. Como garantir a segurança da operação usando o On-Demand Resources?
  No caso de os resources serem armazenados nos servidores da Apple, esta já lida com a segurança. Porém, caso seja armazenado em um servidor próprio, a Apple tem os seguintes requisitos de acordo com a documentação:
  
  Hospedar On-Demand Resources requer um servidor que atende com os requisitos de transporte de segurança de app da Apple. Isso inclui ter uma conexão SSL com o certificado válido assinado por uma autoridade apropriada. Um app pode ser configurado para reduzir os requisitos de segurança.
  
  Servidores hospedando On-Demand Resources precisam usar um certificado assinado por uma autoridade confiável. Certificados auto-assinados não são suportados.
  
16. Há algo no Human Interface Guidelines tratando de On-Demand Resources?
  Não há uma sessão específica no HIG [3] tratando de On-Demand Resources, porém tem uma sessão sobre Loading, que pode ser aplicado caso o resource a ser baixado impeça o usuário de continuar a navegação no app até a finalização do download.
  
17. O On-Demand Resources possui seu próprio conjunto de guidelines?
  Sim, a Apple tem um guia [1] sobre práticas para ser aplicadas quando for utilizar o On-Demand Resources, como formas de testar, princípios de design para On-Demand Resources para uma melhor experiência do usuário.
  
18. Outras plataformas não-Apple utilizam alguma forma de On-Demand Resources? Se sim, como?
  Sim, plataformas como Android, jogos feitos em Unity e outros. No Android, uma possibilidade é através de um cache para armazenar os arquivos que serão baixados. No Unity, há tanto o uso do próprio On-Demand Resources da Apple como outros, a exemplo do cenas que podem ser requisitadas pelo UnityWebRequest.
  Há também o On-Demand Computing, onde os resources são computacionais, como espaço de armazenamento, velocidade computacional e softwares disponíveis apenas nos momentos necessários.
  
  Fontes: https://developer.android.com/training/efficient-downloads/redundant_redundant.html
  https://docs.unity3d.com/ScriptReference/BuildOptions.BuildAdditionalStreamedScenes.html
  https://blogs.unity3d.com/pt/2015/11/26/mastering-on-demand-resources-for-apple-platforms/
  https://www.techopedia.com/definition/1308/on-demand-computing-odc
  
19. O On-Demand Resources necessariamente exclui os arquivos após o uso? Há como alterar isso?
  Não, é possível manter o arquivo por um tempo maior, e apenas quando seu uso não for mais necessário, liberar ele para o sistema operacional elimina-lo. Há também como configurar uma prioridade de preservação, indicando ao sistema se um arquivo tem importância em ser mantido ou em ser eliminado pelo SO.
  
20. Apenas os servidores da Apple podem hospedar On-Demand Resources? 
  De acordo com a documentação, se o aplicativo é distribuído na AppStore só é possível usar os servidores da Apple durante a distribuição, entretanto, durante o processo de desenvolvimento e o de teste é possível usar outros servidores. Já apps corporativos de distribuição interna podem ter seu próprio servidor tanto durante o desenvolvimento como na distribuição.
  
21. Quais são os passos para hospedar On-Demand Resources em qualquer servidor web?
  Pode-se hospedar recursos para serem usados On-Demand em qualquer servidor seguindo os seguintes passos:
  - Configurar a segurança do servidor
  - Escolher uma URL para hosting dos pacotes de assets
  - Gerar o pacote de assets
  - Adicionar o pacote de assets ao servidor
  - Habilitar o app a usar o pacote de dados hospedados
  
22. Existe algum requisito de segurança do servidor para armazenar os recursos transportados? Sim, para se hospedar os recursos On-Demand no servidor, é necessário que este cumpra os requisitos dos apps da Apple em relação ao transporte de segurança, o que inclui ter uma conexão SSL com um certificado valido assinado por uma autoridade apropriada.
  
23. Como configurar um servidor para ele ser um provedor de On-Demand Resources? Esse servidor deve estar em conformidade com o Apple App Transport Security Requirements.
  
24. Como utilizar On-Demand Resources em modo de desenvolvimento? 
  Você pode hospedar em um Xcode server, em algum servidor local/remoto de sua preferência que esteja em conformidade com o Apple App Transport Security Requirements ou utilizar o TestFlight (App Store)
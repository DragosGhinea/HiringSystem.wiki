# Demo
Pentru demo folosim inregistrarea prezentarii: [Prezentare MDS](https://www.youtube.com/watch?v=y6ecpX878c8)

# In cadrul proiectului, am indeplinit urmatoarele cerinte:

- Crearea de [user stories](https://github.com/DragosGhinea/HiringSystem/wiki/User-stories) + [backlog](https://github.com/users/DragosGhinea/projects/1)
- **Diagrame** UML pentru:
  + [Entitatile prezente in aplicatie](https://github.com/DragosGhinea/HiringSystem/blob/main/docs/UMLEntities.drawio.svg)
  + [Modul in care utilizatorii navigheaza in aplicatie](https://github.com/DragosGhinea/HiringSystem/blob/main/docs/UMLUserFlow.drawio.svg)
- In procesul de dezvoltare, am folosit sistemul de control al versiunilor **Git**, oferit de platforma **GitHub**.\
  Istoricul **pull-request-urilor** aferente fiecarui **branch** (asociat unui epic), poate fi consultat [aici](https://github.com/DragosGhinea/HiringSystem/pulls).
- Testare automata: JUnit si Mockito
- **Refactorizare**: in cadrul [acestui commit](https://github.com/DragosGhinea/HiringSystem/pull/1/commits/a5332335d0d5759caae10670aca7c36900422669), am introdus utilizarea tipurilor generice in implementarea serviciilor, pentru a evita duplicarea metodelor comune tuturor entitatilor. In ceea ce priveste standardele de scriere a codului, am urmat cele expuse in [acest ghid specific Java](https://www.baeldung.com/java-clean-code).
- **Comentarii in cod**: Am documentat metodele esentiale pentru logica de business a aplicatiei, si pe cele care asigura securitatea, in [acest commit](https://github.com/DragosGhinea/HiringSystem/pull/27/commits/d8e48652d1ea708d44224b25f411327fb1e65492).
- **Design patters**: 
  + **Chain of Responsability**: Spring Security administreaza HttpRequest-urile prin acest pattern, injectand autentificarea si filtrand useri pe parcursul lanțului.
  + **Object Pool**: HikariCP foloseste acest design pentru a face un Database Connections Pool
  + **Singleton**: Spring Boot se asigura prin Dependency Injection si Spring Beans ca o singura instanta a unui component este creata si folosita in interiorul sau.
  + **Observer**: Interview Conference Room foloseste peer to peer connection, cu server-ul ca mediator. Prin socketuri si backend points, fiecare client este observer la server pentru update-uri, si server-ul la randul lui, e observer pentru fiecare client.
  + **Decorator**: jwtInterceptor (din frontend) este un decorator peste axios, deoarece are aceleasi functionalitati la care isi adauga propriul scop, acela de a injecta header-ul de Authentication in request.
  + **Bridge Pattern**: Hibernate generalizeaza query-urile la baza de date, permitand compatibilitate cu acelasi cod pe tipuri de baze de date diferite.
- **Folosirea unui tool de AI**:\
  Am folosit **ChatGPT** pentru generarea de:
  + entitati, cu ajutorul seederelor
  + comentarii (care au fost, ulterior, ajustate manual)
  + texte place-holder, utile pentru a evalua design-ul creat
  + template-uri html pentru email-uri
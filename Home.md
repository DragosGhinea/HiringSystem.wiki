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
  + chain of responsability: spring security
  + object pool: hikaricp
  + singleton: dependency injection/spring beans
  + observer: interview conference sockets
  + decorator: jwtInterceptor
  + bridge pattern: hibernate
- **Folosirea unui tool de AI**:\
  Am folosit **ChatGPT** pentru generarea de:
  + entitati, cu ajutorul seederelor
  + comentarii (care au fost, ulterior, ajustate manual)
  + texte place-holder, utile pentru a evalua design-ul creat
  + template-uri html pentru email-uri
Cómo usté sabe VotaInteligente corre dos tipos de procesos:
----------------

Estas configuraciones son sólo iniales!!!! Hay que seguir configurando!!!


1) Instancia Web (servir la web)
Para esto existe una imagen de Amazon que levanta apache con votainteligente (out_of_the box). La imagen de esto debe ser VotaInteligenteWeb_ddmmyyyy.

2) Instancia Worker/Beat (ejecutar tareas asíncronas, mandar mails periódicos y cosas que se demoran mucho). La imagen de esto debe llamarse VotaInteligenteWorker_ddmmyyy.

La idea es que al terminar esta guía, se consiga una infraestructura como la que le sigue:

![infraestructura](https://raw.githubusercontent.com/ciudadanointeligente/votainteligente-portal-electoral/master/Infraestructura%20de%20VotaInteligente%20en%20Amazon%20AWS.svg)

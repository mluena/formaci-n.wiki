# Observer Pattern

Patrón compuesto por un objeto conocido sujeto (_subject_) y uno o varios observadores (_observers_). El sujeto se encarga de notificar automáticamente al observador de cualquier cambio de estado, normalmente llamando a alguno de sus métodos.

# Publisher-Subscriber Pattern

Está compuesto por _publishers_ y _subscribers_ los cuáles no conocen de la identidad del otro. Los _publishers_ envían sus mensajes a una especie de servidor, no a receptores específicos como era el caso en el _observer pattern_. Los mensajes publicados se caracterizan por clases. Los _subscribers_ expresan interés en una o más clases, y solo reciben mensajes de ese interés, sin tener constancia de qué publicadores hay. Reciben la notificación cuando suceda algún evento.

En este patrón hay un elemento intermedio que se conoce como _Broker, Message Broker o Event bus_ que es conocido por ambos (_publisher_ y _subscriber_) y se encarga del filtrado y la distribución de mensajes. Estos mensajes se pueden filtar en base a su tópico o a su contenido.
Este patrón yace en la capacidad de los subscriptores en conocer el estado del sujeto registrándose para ello  a un publicador para recibir notificaciones cuando algún evento en este último suceda. Un objeto llame a los métodos de otro objeto directamente, ellos se subscriben a un evento en particular de ese otro objeto, recibiendo los mensajes de notificación cuando dicho evento ocurra.

Las principales **diferencias** entre ambos son: 

En el primero de los patrones los observadores conocen la identidad del sujeto y este mantiene un registro de los observadores. El patrón observador se implementa de forma síncrona mientras que el patrón pub-sub se implementa de forma asíncrona.
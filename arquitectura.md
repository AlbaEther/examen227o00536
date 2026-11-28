\###Traspasar el portal a un cluster

Primero un punto de control el cual mantendrá a dos nodos de trabajo que es el backend y el portal, el portal contara con 3 replicas, ya que la mayor carga la tendrá el portal el cual tendrá que mostrar siempre en pantalla, de ahí un servicio que es autobalancer, el cual distribuirá el tráfico a las replicas que tiene el portal.


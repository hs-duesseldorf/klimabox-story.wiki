# Article Component

Der Artikel ist eine wiederkehrende Komponente, die sich durch alle Kapitel zieht. Die jeweils dargestellten Artikel erklären dem User worum es in dem Kapitel geht. 

### Model

Um den einheitlichen Aufbau der Artikel zu gewährleisten, wurde das zugrundeliegende Datenmodell in einem Interface festgehalten. Das Schema befindet sich in dem Ordner "models".

Eine Artikel-Komponente besteht aus den folgenden Eigenschaften:
* `id` - jedem darzustellendem Artikel wird eine ID vergeben.
* `topic` - das Thema des Artikels. Dieses ist insbesondere für die Darstellung des richtigen Artikels wichtig. Das jeweilige Thema wird in der URL abgebildet und wird zur Identifikation des Inhalts verwendet. 
* `category` - diese Eigenschaft kann später dazu genutzt werden, um zwischen dem langen Kapiteltext und dem kürzeren Kapiteltext zu unterscheiden.  
* `headline` - die Überschrift des Artikels.
* `content` - Inhalt des Artikels. 


### Service

Aktuell werden die einzelnen Artikel in einem Mock-Service festgehalten. Dieser Service beinhaltet zum einen die darzustellenden Daten und zum anderen die Methoden, um die gewünschten Artikel zu filtern. Der Service ist dafür verantwortlich, die von der View angeforderten Daten an die Komponente weiterzuleiten, damit diese schlußendlich in der View dargestellt werden können. 

Der Service ist ebenfalls in einem Interface festgehalten. Klassen, die dieses Interface implementieren, müssen derzeit die beiden Methoden `getArticles()` sowie `getArticle(requestedTopic)` umsetzen.  
  
## Verwendung


## Hinweise

### Responsiveness (CSS)

Die Artikel-Komponente ist grundsätzlich responsive und passt sich der jeweiligen Bildschirmgröße an. Da aktuell kein spezielles Design für mobile Endgeräte vorliegt, konnte der "Mobile First Approach" nicht umgesetzt werden. Da Mobile First jedoch einen besonders großen Einfluss auf SEO (Search Engine Optimization) und Ranking hat, empfiehlt es sich dies bei der Weiterentwicklung zu berücksichtigen. 
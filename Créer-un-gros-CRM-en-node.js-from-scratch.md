Non, il ne serait pas sage de créer un gros CRM en Node.js sans ces éléments. Voici pourquoi :

1. Complexité et temps de développement :
Développer un CRM robuste sans ces composants essentiels nécessiterait beaucoup plus de temps et d'efforts. Vous passeriez une grande partie de votre temps à réinventer des solutions pour des problèmes déjà résolus.

2. Sécurité :
Les frameworks et bibliothèques établis ont généralement fait l'objet d'audits de sécurité et de corrections de bugs. Créer vos propres solutions pour l'authentification, la validation des données, etc., pourrait introduire des vulnérabilités non intentionnelles.

3. Maintenabilité :
Sans structure cohérente ni composants standardisés, le code devient rapidement difficile à maintenir, surtout lorsque l'application grandit ou que d'autres développeurs rejoignent le projet.

4. Évolutivité :
Les CRM ont tendance à croître en termes de fonctionnalités et de base d'utilisateurs. Sans une architecture solide dès le départ, l'évolutivité peut devenir un défi majeur.

5. Performances :
Les composants mentionnés (ORM, système de cache, etc.) sont optimisés pour les performances. Les implémenter vous-même de manière efficace serait un défi considérable.

6. Fiabilité :
Les frameworks et bibliothèques populaires sont testés dans de nombreux scénarios et environnements différents, ce qui les rend plus fiables.

7. Fonctionnalités attendues :
Les utilisateurs de CRM s'attendent à certaines fonctionnalités standard (comme la gestion des utilisateurs, les rapports, etc.) qui sont plus faciles à implémenter avec des outils existants.

8. Intégrations :
Les CRM nécessitent souvent des intégrations avec d'autres services. Les frameworks populaires ont généralement un écosystème riche de plugins et d'intégrations.

9. Support et documentation :
En utilisant des outils établis, vous bénéficiez d'une vaste documentation et du support de la communauté, ce qui est crucial pour résoudre rapidement les problèmes.

10. Coût à long terme :
Bien que le développement from scratch puisse sembler moins coûteux initialement, le coût total de possession (maintenance, mises à jour, correction de bugs) sera probablement beaucoup plus élevé sur le long terme.

Au lieu de cela, je recommanderais d'utiliser un framework Node.js établi comme Express.js ou Nest.js, combiné avec des bibliothèques robustes pour chaque fonctionnalité nécessaire.
Cela vous permettrait de :
- Vous concentrer sur la logique métier spécifique à votre CRM
- Bénéficier de la stabilité et de la sécurité des solutions éprouvées
- Accélérer le développement
- Faciliter la maintenance et l'évolution future du projet

Si vous avez des besoins très spécifiques qui ne sont pas couverts par les solutions existantes, vous pouvez toujours personnaliser ou étendre ces frameworks et bibliothèques plutôt que de tout construire à partir de zéro.
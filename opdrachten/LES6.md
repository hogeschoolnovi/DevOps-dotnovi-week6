# Les 6: Kubernetes – Declaratieve containerorkestratie

Kubernetes is optioneel voor de eindopdracht. In deze les leer je workloads declaratief te beheren in een bestaand Kubernetes-cluster. Je hoeft geen lokaal cluster of cloudinfrastructuur in te richten.

## Praktijk A – Deploy your application (50 minuten)

In deze opdracht deploy je zelfstandig een applicatie met Kubernetes-manifests. Je onderzoekt hoe Kubernetes de applicatie beheert en bereikbaar maakt.

### Voorbereiding

Open de [Killercoda Kubernetes Playground](https://killercoda.com/playgrounds/scenario/kubernetes) en start een nieuwe sessie. Je beschikt over een werkend cluster waarin `kubectl` al is geconfigureerd. Je hoeft niets te installeren.

> **Let op:** een gratis sessie duurt maximaal 60 minuten. Bewaar je YAML-bestanden tussentijds buiten Killercoda, bijvoorbeeld in een lokale teksteditor of je eigen GitHub-repository. Gebruik geen vertrouwelijke gegevens of echte secrets in de playground.

### Challenge 1 – Explore the cluster

Onderzoek met behulp van `kubectl` de huidige toestand van het Kubernetes-cluster.

Beantwoord de volgende vragen:

- Uit hoeveel nodes bestaat het cluster?
- Welke rollen hebben deze nodes en zijn ze beschikbaar (Ready)?
- Welke Pods draaien er al voordat je zelf een applicatie hebt gedeployed?
- Op welke nodes draaien deze Pods?

Gebruik waar nodig de commando's uit de docentdemonstratie en de hints onderaan deze opdracht.

### Challenge 2 – Deploy your application

Je gaat een kleine webapplicatie deployen die informatie retourneert over de instantie waarop deze draait. Gebruik het publieke image [traefik/whoami](https://github.com/traefik/whoami). Je hoeft zelf geen applicatie of Dockerfile te maken.

Maak zelfstandig een bestand `deployment.yaml` aan. Je Deployment moet voldoen aan de volgende eisen:

- Naam: `whoami`.
- Container-image: `traefik/whoami:v1.11`.
- Twee replicas.
- Containerpoort: `80`.
- Consistente labels en selectors.

Pas het manifest toe op het cluster en controleer of Kubernetes de gewenste toestand heeft gerealiseerd. Werk in de standaardnamespace (`default`) voor deze opdracht.

**Controlepunten:**

- [ ] Er bestaat een Deployment met twee beschikbare replicas.
- [ ] Er is een bijbehorende ReplicaSet aangemaakt.
- [ ] Beide applicatie-Pods draaien en zijn Ready.
- [ ] Je kunt uitleggen hoe de drie resourcetypen met elkaar samenhangen.

**Documentatie:** [Kubernetes Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)

### Challenge 3 – Expose your application

Je applicatie draait inmiddels, maar andere applicaties moeten deze ook kunnen bereiken zonder afhankelijk te zijn van individuele Pod-IP-adressen.

Maak zelfstandig een bestand `service.yaml` aan. Je Service moet voldoen aan de volgende eisen:

- Naam: `whoami`.
- Type: `ClusterIP`.
- Servicepoort: `8080`.
- Targetpoort: `80`.
- De Service selecteert de Pods van jouw Deployment.

Pas het manifest toe en onderzoek of de Service correct aan de Pods is gekoppeld.

**Controlepunten:**

- [ ] De Service heeft een ClusterIP-adres.
- [ ] De Service heeft twee beschikbare applicatie-Pods als endpoints.
- [ ] Je kunt het verschil tussen `port` en `targetPort` uitleggen.

**Documentatie:** [Kubernetes Services](https://kubernetes.io/docs/concepts/services-networking/service/)

### Challenge 4 – Verify your deployment

Controleer of je applicatie daadwerkelijk bereikbaar is via de Service. De verwachte architectuur ziet er als volgt uit:

![Verwachte architectuur: een tijdelijke client-Pod benadert via de ClusterIP-Service op poort 8080 twee whoami-Pods op poort 80.](images/les6-praktijk-a.svg)

Start een tijdelijke client-Pod in dezelfde namespace:

```bash
kubectl run test-client --image=busybox:1.36 \
  --restart=Never --rm -it -- sh
```

Voer vanuit deze Pod een HTTP-verzoek uit:

```bash
wget -qO- http://whoami:8080
```

Herhaal het verzoek meerdere keren en onderzoek de ontvangen responses.

Beantwoord de volgende vragen:

- Welke applicatie-instantie heeft je verzoek afgehandeld?
- Krijg je bij ieder verzoek dezelfde hostname terug? Waarom is afwisselen niet gegarandeerd bij een klein aantal verzoeken?
- Waarom hoef je het IP-adres van de applicatie-Pods niet te weten?
- Wat verwacht je dat er met de bereikbaarheid gebeurt wanneer een van deze Pods wordt vervangen?

Verlaat de tijdelijke client-Pod met `exit`.

**Controlepunt:**

- [ ] De applicatie retourneert een HTTP-response via de Service op poort 8080.

### Afronding

Bewaar `deployment.yaml` en `service.yaml` buiten Killercoda. Je hebt deze bestanden nodig tijdens Praktijk B, waarin je met een nieuw cluster gaat experimenteren met wijzigingen, uitval en configuratiefouten.

### Command hints

Gebruik deze commando's als naslagwerk, niet als verplichte uitvoeringsvolgorde. Vervang placeholders zoals `<name>` door de daadwerkelijke naam van een resource.

| Commando | Functie |
|---|---|
| `kubectl get nodes` | Bekijk de nodes. |
| `kubectl get deployments` | Bekijk de Deployments. |
| `kubectl get replicasets` | Bekijk de ReplicaSets. |
| `kubectl get pods` | Bekijk de Pods en hun status. |
| `kubectl apply -f <file>` | Pas een declaratief manifest toe. |
| `kubectl delete pod <name>` | Verwijder een specifieke Pod. |
| `kubectl describe pod <name>` | Bekijk configuratie, status en events. |
| `kubectl logs <name>` | Bekijk de containerlogs van een Pod. |
| `kubectl get services` | Bekijk de Services. |
| `kubectl get pods --show-labels` | Bekijk Pods inclusief labels. |
| `kubectl describe service <name>` | Onderzoek de Service-configuratie. |
| `kubectl get endpointslices` | Bekijk de achterliggende netwerkendpoints. |
| `kubectl explain deployment.spec` | Raadpleeg de beschikbare manifestvelden. |

| Parameter | Functie |
|---|---|
| `-f` | Specificeer een manifestbestand. |
| `-A` | Toon resources uit alle namespaces (bij ondersteunde resources). |
| `-w` | Volg wijzigingen live (watch). |
| `-o wide` | Toon aanvullende informatie. |

Meer hulp: [kubectl Quick Reference](https://kubernetes.io/docs/reference/kubectl/quick-reference/) en [Kubernetes-documentatie](https://kubernetes.io/docs/).

## Praktijk B – Reliability & troubleshooting

De vernieuwde opdracht voor dit onderdeel volgt afzonderlijk.

## Vrijwillige verdieping

Wil je Kubernetes gebruiken voor je eindopdracht in Azure? Bekijk de officiële [AKS Quickstart via Azure CLI](https://learn.microsoft.com/en-us/azure/aks/learn/quick-kubernetes-deploy-cli). Houd rekening met cloudkosten en verwijder ongebruikte resources. Kubernetes is niet verplicht voor de eindopdracht.

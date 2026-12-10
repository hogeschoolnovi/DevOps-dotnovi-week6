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

## Praktijk B – Reliability & troubleshooting (50 minuten)

In Praktijk A heb je een applicatie declaratief gedeployed en bereikbaar gemaakt binnen een Kubernetes-cluster. In deze opdracht onderzoek je hoe Kubernetes reageert op wijzigingen, uitval en configuratiefouten. Voorspel bij ieder experiment eerst het gedrag, observeer vervolgens de werkelijke toestand en verklaar het resultaat.

### Challenge 5 – Recreate your environment (5 minuten)

Start na de pauze een nieuwe sessie in de [Killercoda Kubernetes Playground](https://killercoda.com/playgrounds/scenario/kubernetes). Gebruik de bestanden `deployment.yaml` en `service.yaml` uit Praktijk A om je applicatie opnieuw te deployen in de standaardnamespace (`default`).

**Controlepunten:**

- [ ] De Deployment heeft twee beschikbare replicas.
- [ ] Beide applicatie-Pods zijn Ready.
- [ ] De applicatie is bereikbaar via de Service (gebruik de tijdelijke client-Pod uit Praktijk A).

**Reflectievraag:** Welk voordeel biedt declaratieve configuratie wanneer je een applicatie opnieuw moet deployen in een andere omgeving?

### Challenge 6 – Scale your application (5 minuten)

Je applicatie wordt steeds populairder. Om meer verkeer te kunnen verwerken, wil je het aantal applicatie-instanties verhogen.

Pas je Deployment-manifest aan zodat er vier replicas draaien. Voorspel vooraf welke resources zullen veranderen en pas vervolgens het manifest opnieuw toe.

**Controlepunten:**

- [ ] Er draaien vier applicatie-Pods.
- [ ] De Deployment heeft vier beschikbare replicas.
- [ ] De applicatie blijft bereikbaar via dezelfde Service.

**Onderzoek:**

- Zijn de oorspronkelijke Pods vervangen?
- Is er een nieuwe ReplicaSet aangemaakt?
- Moet je het Service-manifest aanpassen?
- Hoe zijn de Pods verdeeld over de beschikbare nodes?

### Challenge 7 – Break your application (5 minuten)

In een productieomgeving kunnen applicatie-instanties onverwacht uitvallen. Simuleer dit door een applicatie-Pod te verwijderen.

Noteer vooraf de namen en IP-adressen van de bestaande Pods en voorspel wat er zal gebeuren. Verwijder vervolgens één applicatie-Pod en observeer hoe Kubernetes reageert.

**Controlepunten:**

- [ ] Je hebt een applicatie-Pod verwijderd.
- [ ] Kubernetes heeft een vervangende Pod aangemaakt.
- [ ] Het gewenste aantal replicas is opnieuw bereikt.

**Onderzoek:**

- Heeft de vervangende Pod dezelfde naam en hetzelfde IP-adres?
- Waarom maakt Kubernetes automatisch een nieuwe Pod aan?
- Waarom hoef je het Service-manifest niet aan te passen?

### Challenge 8 – Running is not Ready (15 minuten)

Een draaiende container betekent niet automatisch dat een applicatie gezond is of verkeer kan verwerken. De whoami-applicatie beschikt over een `/health`-endpoint waarvan je de HTTP-statuscode kunt aanpassen.

#### 8.1 Readiness probe

Breid je Deployment-manifest uit met een HTTP-readinessprobe die iedere vijf seconden het `/health`-endpoint op poort 80 controleert. Gebruik de officiële documentatie om de benodigde velden te vinden.

Pas het manifest toe en wacht tot de rollout voltooid is en alle vier Pods Ready zijn. Onderzoek vervolgens de actuele Pod-IP-adressen met `kubectl get pods -o wide`.

Kies één applicatie-Pod en simuleer een tijdelijk gezondheidsprobleem door vanuit de Killercoda-terminal het volgende verzoek uit te voeren:

```bash
curl -X POST -d '503' http://<pod-ip>/health
```

Vervang `<pod-ip>` door het daadwerkelijke IP-adres van de gekozen Pod. Gebruik het Pod-IP en niet de Service, zodat je steeds dezelfde instantie aanspreekt.

Observeer de status van de Pods en onderzoek de readinessstatus van de endpoints van de Service. Geef Kubernetes voldoende tijd voor meerdere mislukte probes.

**Onderzoek:**

- Draait de betreffende container nog?
- Is de Pod nog Ready?
- Is het aantal containerherstarts veranderd?
- Ontvangt deze Pod nog regulier verkeer via de Service?

Herstel de gezondheid van dezelfde applicatie-instantie:

```bash
curl -X POST -d '200' http://<pod-ip>/health
```

Controleer of de Pod opnieuw Ready wordt.

> **Tip:** Als je de Pod-IP-adressen niet rechtstreeks vanuit de Killercoda-terminal kunt bereiken, gebruik dan een tijdelijke client-Pod zoals in Praktijk A. Vanuit BusyBox kun je een POST-verzoek versturen met `wget -O- --post-data='503' http://<pod-ip>/health` (en met `200` voor herstel). Een HTTP-foutresponse kan onderdeel zijn van het experiment.

#### 8.2 Liveness probe

Voeg nu ook een HTTP-livenessprobe toe aan je Deployment-manifest. Gebruik voor dit experiment hetzelfde health endpoint, dezelfde poort en een controle-interval van vijf seconden. Laat de readinessprobe staan.

Pas het manifest opnieuw toe en wacht tot de rollout voltooid is en de nieuwe Pods Ready zijn. Noteer de namen en restart counts.

Simuleer opnieuw een gezondheidsprobleem bij één Pod door het health endpoint HTTP 503 te laten retourneren. Gebruik hiervoor het actuele Pod-IP-adres.

Observeer wat er gebeurt nadat de probe meerdere keren is mislukt (met de standaard failureThreshold van drie duurt dit enige tijd). Controleer ook de events van de betreffende Pod.

**Onderzoek:**

- Wordt de container opnieuw gestart?
- Verandert het aantal containerherstarts?
- Wordt er een nieuwe Pod aangemaakt?
- Wat is het verschil met het experiment met alleen de readinessprobe?

**Reflectievraag:** Waarom zou je in een productieapplicatie afzonderlijke health endpoints willen gebruiken voor liveness en readiness? Denk hierbij aan de endpoints `/health/live` en `/health/ready` van dotNOVI.

**Documentatie:** [Configure Liveness, Readiness and Startup Probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/) en [whoami v1.11.0](https://github.com/traefik/whoami/tree/v1.11.0).

### Challenge 9 – Find and fix the bug (15 minuten)

Werk samen met een medestudent. Maak eerst een kopie van je werkende manifests en controleer of alle Pods weer Ready zijn.

Introduceer één van de onderstaande configuratiefouten in een kopie van een manifest en geef dit bestand aan je medestudent. Gebruik daarbij diens werkende manifest als uitgangspunt, zodat namen en labels overeenkomen. Vertel niet welke fout je hebt geïntroduceerd.

Mogelijke fouten:

- Een ongeldige container-imageverwijzing.
- Een Service-selector die niet overeenkomt met de labels van de Pods.
- Een onjuiste targetpoort in de Service.
- Een onjuist pad voor de readinessprobe (kies een pad dat daadwerkelijk een foutstatus retourneert; whoami kan onbekende paden met HTTP 200 beantwoorden).

Je medestudent past het gewijzigde manifest toe en onderzoekt zelfstandig waarom de applicatie of deployment niet meer correct functioneert. Bij een mislukte rolling update kunnen oude Pods nog steeds verkeer afhandelen; controleer daarom ook de rolloutstatus en de gewenste versus beschikbare replicas.

Gebruik statusinformatie, events, logs en configuratiedetails. Werk uitsluitend in je eigen playground.

**Controlepunten:**

- [ ] Je hebt het probleem waargenomen.
- [ ] Je hebt met behulp van `kubectl` de oorzaak vastgesteld.
- [ ] Je kunt verklaren waarom de configuratiefout tot het waargenomen gedrag leidt.
- [ ] Je hebt de configuratie hersteld.
- [ ] De applicatie functioneert opnieuw en de rollout is voltooid.

### Bonus challenge – Rolling update

Heb je tijd over? Onderzoek hoe je met Kubernetes een nieuwe applicatieversie kunt uitrollen.

Zoek een andere beschikbare versietag van `traefik/whoami` die de gebruikte endpoints ondersteunt en wijzig de imageverwijzing in je Deployment-manifest. Pas het manifest toe en onderzoek de voortgang van de rollout.

- Wat gebeurt er met de bestaande ReplicaSet?
- Wordt er een nieuwe ReplicaSet aangemaakt?
- Hoe worden de bestaande Pods vervangen?
- Blijft de applicatie bereikbaar tijdens de update? Test dit met de client-Pod uit Praktijk A.

**Documentatie:** [Kubernetes Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)

### Afronding (5 minuten)

Bewaar je definitieve manifests buiten Killercoda en zorg dat je de waargenomen resultaten kunt toelichten tijdens de gezamenlijke bespreking. Rond eerst de verplichte challenges af; de bonusopdracht is optioneel.

### Aanvullende command hints

Gebruik naast de command hints uit Praktijk A de volgende commando's als naslagwerk.

| Commando | Functie |
|---|---|
| `kubectl get pods -w` | Volg Pod-wijzigingen live (stop met Ctrl+C). |
| `kubectl get pods -o wide` | Bekijk onder andere Pod-IP-adressen en nodes. |
| `kubectl get endpointslices -l kubernetes.io/service-name=whoami -o yaml` | Inspecteer de endpoints van de Service en hun readinessstatus. |
| `kubectl logs <name> --previous` | Bekijk logs van de vorige containerinstantie, indien aanwezig. |
| `kubectl rollout status deployment/<name> --timeout=60s` | Volg een rollout met een begrensde wachttijd. |
| `kubectl rollout history deployment/<name>` | Bekijk de deploymenthistorie. |
| `kubectl explain deployment.spec.template.spec.containers.readinessProbe` | Raadpleeg de beschikbare readinessprobevelden. |
| `kubectl explain deployment.spec.template.spec.containers.livenessProbe` | Raadpleeg de beschikbare livenessprobevelden. |

## Vrijwillige verdieping

Wil je Kubernetes gebruiken voor je eindopdracht in Azure? Bekijk de officiële [AKS Quickstart via Azure CLI](https://learn.microsoft.com/en-us/azure/aks/learn/quick-kubernetes-deploy-cli). Houd rekening met cloudkosten en verwijder ongebruikte resources. Kubernetes is niet verplicht voor de eindopdracht.

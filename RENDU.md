# Rendu — Atelier Kubernetes

**Nom / Prénom :** EL MOUKADIM Elyas
**Groupe :** EFREI I3 APP RS1 2026

---

## Exercice 1 — Cluster

1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?
   > 3 nœuds : `k3d-lab-server-0` (rôle `control-plane,master` : API Server, scheduler, base de données du cluster) et `k3d-lab-agent-0` / `k3d-lab-agent-1` (workers : ils exécutent les pods).
   ```
NAME               STATUS   ROLES           AGE   VERSION        INTERNAL-IP   EXTERNAL-IP   OS-IMAGE           KERNEL-VERSION     CONTAINER-RUNTIME
k3d-lab-agent-0    Ready    <none>          35s   v1.35.5+k3s1   172.18.0.4    <none>        K3s v1.35.5+k3s1   6.8.0-1070-azure   containerd://2.2.3-k3s1
k3d-lab-agent-1    Ready    <none>          34s   v1.35.5+k3s1   172.18.0.3    <none>        K3s v1.35.5+k3s1   6.8.0-1070-azure   containerd://2.2.3-k3s1
k3d-lab-server-0   Ready    control-plane   39s   v1.35.5+k3s1   172.18.0.2    <none>        K3s v1.35.5+k3s1   6.8.0-1070-azure   containerd://2.2.3-k3s1
   ```
2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   > `docker ps` montre un conteneur par nœud (image `rancher/k3s`) plus le load balancer `k3d-lab-serverlb`. Dans k3d, un nœud est donc simplement un **conteneur Docker** qui fait tourner k3s.
   ```
NAMES              IMAGE                            STATUS
k3d-lab-serverlb   ghcr.io/k3d-io/k3d-proxy:5.9.0   Up 34 seconds
k3d-lab-agent-1    rancher/k3s:v1.35.5-k3s1         Up 39 seconds
k3d-lab-agent-0    rancher/k3s:v1.35.5-k3s1         Up 39 seconds
k3d-lab-server-0   rancher/k3s:v1.35.5-k3s1         Up 45 seconds
   ```
   > Sur un cluster « vide », des pods tournent déjà dans le namespace `kube-system` (coredns, traefik, metrics-server, local-path-provisioner, svclb...).

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ? (indice : `kubectl get all`)
   > Un **Deployment** `web`, qui crée un **ReplicaSet** `web-xxxx`, qui crée le **Pod** `web-xxxx-yyyy`. (Le **Service** `web` vient de `kubectl expose`.)
   ```
NAME                       READY   STATUS    RESTARTS   AGE
pod/web-68d995574f-ljp87   1/1     Running   0          11s

NAME                 TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)   AGE
service/kubernetes   ClusterIP   10.43.0.1      <none>        443/TCP   52s
service/web          ClusterIP   10.43.82.199   <none>        80/TCP    11s

NAME                  READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/web   1/1     1            1           11s

NAME                             DESIRED   CURRENT   READY   AGE
replicaset.apps/web-68d995574f   1         1         1       11s
   ```
4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
   > Un nouveau pod a été recréé immédiatement, avec un **nom différent** (`pod/web-68d995574f-ljp87 -> pod/web-68d995574f-4n275`). Le ReplicaSet maintient l'état désiré (1 réplica) : c'est la boucle de réconciliation, il recrée tout pod manquant.

## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
   > Non. Après la suppression, la page est revenue à `<h1>Welcome to nginx!</h1>`. Le système de fichiers d'un conteneur est **éphémère** : le nouveau pod repart de l'image `nginx` d'origine.
6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   > Un `port-forward` vers un Service s'attache en réalité à **un seul pod**. Quand ce pod est supprimé, le tunnel n'a plus de cible et se coupe (`lost connection to pod` dans le log).

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   > `create` est **impératif** : il crée un objet et échoue s'il existe déjà. `apply` est **déclaratif** : il compare le fichier YAML à l'état du cluster et crée ou met à jour ce qu'il faut ; on peut le relancer autant de fois que l'on veut (idempotent), et les fichiers sont versionnés dans Git.
8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   > Il désigne, par leurs **labels**, les pods qui reçoivent le trafic du Service. S'il ne correspond à aucun pod, le Service n'a **aucun endpoint** (`kubectl get endpoints` vide) : les requêtes n'aboutissent pas.

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.
   ```
NAME                   READY   STATUS    RESTARTS   AGE   IP          NODE               NOMINATED NODE   READINESS GATES
site-75775484b-47tmf   1/1     Running   0          10s   10.42.2.7   k3d-lab-agent-0    <none>           <none>
site-75775484b-4mgsm   1/1     Running   0          22s   10.42.0.6   k3d-lab-agent-1    <none>           <none>
site-75775484b-wvnk7   1/1     Running   0          10s   10.42.1.6   k3d-lab-server-0   <none>           <none>
   ```
10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    > Statut `ErrImagePull` puis `ImagePullBackOff` : l'image `nginx:9.99` n'existe pas. La cause exacte est donnée par `kubectl describe pod -l app=site` (section Events).
    ```
NAME                    READY   STATUS         RESTARTS   AGE
site-5cc664db9c-8s5sp   1/1     Running        0          70s
site-5cc664db9c-8stss   1/1     Running        0          61s
site-5cc664db9c-srhjk   1/1     Running        0          54s
site-fc576997-4x6nx     0/1     ErrImagePull   0          40s
      Reason:       ErrImagePull
    ```
11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    > Oui. Le rolling update ne supprime les anciens pods que lorsque les nouveaux sont prêts : le nouveau pod ne démarrant jamais, les anciens pods `nginx:1.28` sont restés en service et le Service continuait à leur envoyer le trafic. Après `kubectl rollout undo`, `kubectl diff -f k8s/site/` ne montre plus d'écart.

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    > https://cuddly-space-adventure-9rp74wgp9wrcx6p4-8585.app.github.dev/
13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    > Oui : `kubectl get deploy mario` le retrouve, c'est un Deployment standard comme les autres. Portainer et `kubectl` parlent tous les deux à l'**API Server** (kube-apiserver) du control plane ; Portainer n'est qu'un autre client de cette API (via son ServiceAccount).

## Bonus (facultatif)

14. Bonus réalisés et remarques :
    > **A — Ingress** : `k8s/bonus/ingress.yaml` pointe vers le Service `site` port 80 ; `curl localhost:8081` renvoie `<h1>Bienvenue sur mon site</h1>`. Contrairement au port-forward, l'Ingress passe par le Service et survit à la suppression des pods.
    > **B — Probes et ressources** : `readinessProbe` HTTP sur `/` port 80 et `requests` 50m/32Mi, `limits` 100m/64Mi. Avec une probe sur `/nope`, les pods restent `0/1` (jamais Ready) et ne reçoivent pas de trafic.
    > **C — Drain** : après `kubectl drain k3d-lab-agent-0`, les pods sont replanifiés sur les autres nœuds. Après `uncordon`, ils ne reviennent **pas** tout seuls : le scheduler ne déplace pas des pods qui tournent déjà, seuls les nouveaux pods iront sur agent-0.
    ```
NAME                     READY   STATUS    RESTARTS   AGE     IP          NODE               NOMINATED NODE   READINESS GATES
mario-5cfb955858-4m5lv   1/1     Running   0          3m25s   10.42.0.8   k3d-lab-agent-1    <none>           <none>
site-7b7586ddb4-7bpjr    1/1     Running   0          16s     10.42.1.8   k3d-lab-server-0   <none>           <none>
site-7b7586ddb4-fr6dd    1/1     Running   0          12s     10.42.1.9   k3d-lab-server-0   <none>           <none>
site-7b7586ddb4-ss96d    1/1     Running   0          15s     10.42.0.9   k3d-lab-agent-1    <none>           <none>
web-68d995574f-kzhbv     1/1     Running   0          5m12s   10.42.1.5   k3d-lab-server-0   <none>           <none>
    ```

---

**Score obtenu avec `./scripts/check.sh` :** 18 / 18

```

Exercice 1 — Cluster
  ✔ Le cluster k3d 'lab' existe
  ✔ 3 nœuds sont Ready (1 server + 2 agents)
  ✔ Le port 8081 est relié au load balancer

Exercice 2 — Premier déploiement
  ✔ Le Deployment 'web' est disponible
  ✔ Le Service 'web' existe

Exercice 4 — Déclaratif
  ✔ Les TODO des manifestes k8s/site/ sont complétés
  ✔ Le Deployment 'site' est disponible
  ✔ 'site' utilise la ConfigMap 'site-html'
  ✔ Le Service 'site' a des endpoints

Exercice 5 — Scaling & mises à jour
  ✔ 'site' a au moins 3 réplicas prêts
  ✔ Les pods 'site' sont répartis sur ≥ 2 nœuds
  ✔ L'image de 'site' est versionnée (nginx:x.y)
  ✔ Au moins une mise à jour a été déployée

Exercice 6 — Portainer & Mario
  ✔ Portainer est disponible
  ✔ Le Deployment 'mario' est disponible

Bonus
  ✔ A — L'Ingress 'site' répond sur le port 8081
  ✔ B — 'site' a une readinessProbe
  ✔ B — 'site' a des limites de ressources

Score : 18 / 18  (l'exercice 3 n'est pas vérifiable automatiquement)
```

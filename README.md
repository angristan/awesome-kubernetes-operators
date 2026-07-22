# Awesome Kubernetes Operators

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of funny, unusual, and gloriously over-engineered Kubernetes operators.

Most operator lists answer _“How do I run a database?”_ This one asks _“Can `kubectl apply` order pizza, play Wordle, or launch Windows 95?”_

## Contents

- [Food, Cats, and the Outside World](#food-cats-and-the-outside-world)
- [Games and Virtual Worlds](#games-and-virtual-worlds)
- [Peak Overengineering](#peak-overengineering)
- [Chaos, but Make It Fun](#chaos-but-make-it-fun)
- [Related Lists](#related-lists)
- [Contributing](#contributing)

## Food, Cats, and the Outside World

- [Cat Facts Operator](https://github.com/RyanMillerC/cat-facts-operator) — Fetches cat facts into custom resources and ships an OpenShift console plugin for browsing them.
- [cruster-api](https://github.com/rudoi/cruster-api) — Orders real Domino's pizza, then exposes preparation, bake, quality-check, and delivery timestamps through `kubectl get`.
- [Kubernetes Operator for Drones](https://github.com/danacr/Kubernetes-The-Fun-Way/tree/master/02-kubernetes-operator-for-drones) — Launches and lands Tello drones carrying K3s worker nodes, because horizontal scaling should have propellers.
- [Light Operator](https://github.com/luryus/light-operator) — Reconciles SmartThings bulbs after humans introduce configuration drift with physical light switches.
- [pizza-controller](https://github.com/cirocosta/pizza-controller) — Finds a store, calculates a price, and can place a real pizza order when `yeahSurePlaceThisOrder` is enabled.
- [pizza-operator](https://github.com/giantswarm/pizza-operator) — An April Fools' operator “written using nocode,” allegedly compatible with pizza, sushi, and Chinese takeout providers.
- [Weather Operator](https://github.com/aalsup/weather-operator) — Turns latitude and longitude into a custom resource whose status contains current OpenWeather data.

## Games and Virtual Worlds

- [Aquarium Operator](https://github.com/tydanny/aquarium-operator) — Reconciles a terminal aquarium using the `funbox` image.
- [Factorio Operator](https://github.com/nibalizer/factorio-operator) — Uses an automation platform to manage servers for a game about building increasingly elaborate automation.
- [Game Server Operator](https://github.com/MartinHeinz/game-server-operator) — Chooses between CS:GO, Rust, Minecraft, and Factorio servers from one custom resource.
- [K8s Mediaserver Operator](https://github.com/kubealex/k8s-mediaserver-operator) — Reconciles Plex or Jellyfin together with the surrounding Sonarr, Radarr, and download-client entertainment empire.
- [Kube-kic-tac-toe](https://github.com/earayu/kube-kic-tac-toe) — Models both the board and every move as Kubernetes custom resources.
- [Satisfactory Operator](https://github.com/oliverziegert/satisfactory-operator) — Reconciles servers for a game about reconciling factories until the factory is satisfactory.
- [Shulker](https://github.com/jeremylvln/Shulker) — Manages dynamic Minecraft server fleets and proxies: “the modern way of putting Minecraft in boxes.”
- [Spotify Provider](https://github.com/crossplane-contrib/provider-spotify) — Brings GitOps and declarative desired state to Spotify playlists.
- [Wordle Operator](https://github.com/lucasmelin/wordle-operator) — Accepts guesses with `kubectl apply` and returns colored results through ConfigMaps.

## Peak Overengineering

- [Chuck Norris Joke Controller](https://github.com/prit342/chucknorrisjoke-controller) — Reconciles categorized Chuck Norris jokes into custom-resource status, complete with conditions.
- [Filch](https://github.com/mostafahussein/filch) — Reimagines the Hogwarts caretaker and his cat as a CronJob-like controller for recurring cluster chores.
- [Fizz Buzz Operator](https://github.com/hegerdes/fizz-buzz-operator) — Solves the classic beginner interview exercise by creating a distributed sequence of appropriately named Pods.
- [Joke Operator](https://github.com/quarkiverse/quarkus-operator-sdk/tree/main/samples/joke) — Fulfils a joke request by creating another custom resource populated from JokeAPI.
- [KINKy](https://github.com/guilhem/kinky) — Kubernetes IN Kubernetes; creates Kubernetes API servers inside Kubernetes and declares that “security is not an option.”
- [MagicHappens](https://github.com/empath-nirvana/magic-happens) — Sends prose to an LLM, applies the generated manifests, and explicitly warns that it should never run on a real cluster.
- [Resume Operator](https://github.com/JefeDavis/Resume-Operator) — Builds and hosts a résumé whose operator experience is demonstrated by requiring an operator to read it.
- [Useless Machine Operator](https://github.com/tilt-dev/uselessoperator) — Reconciles machines whose purpose is to delete themselves or repeatedly move toward their own off switch.
- [Windows 95 Operator](https://github.com/tdraebing/windows95-operator) — Provisions browser-accessible Windows 95 instances with VNC and Ingress; the mouse barely working completes the experience.

## Chaos, but Make It Fun

These projects are Kubernetes-aware games rather than strict operators, but they embody the same questionable desire to encode human operational knowledge into software.

- [Chaos Snake](https://github.com/deggja/chaossnake) — Deletes Kubernetes resources whenever the snake eats food.
- [KubeChaosCraft](https://github.com/gashirar/KubeChaosCraftMod) — Connects Minecraft combat to chaos engineering so killing mobs can delete Pods.
- [KubeDoom](https://github.com/storax/kubedoom) — Renders Pods or entire namespaces as DOOM monsters and deletes them when shot.
- [KubeInvaders](https://github.com/lucky-sideburn/kubeinvaders) — Turns Pods and nodes into Space Invaders targets for gamified chaos engineering.
- [PodSweeper](https://github.com/zwindler/PodSweeper) — Builds a Minesweeper board from live Pods; deleting one reveals a hint or detonates the board.

---

## Related Lists

- [Awesome Operators](https://github.com/operator-framework/awesome-operators) — Broad list of Kubernetes operators and related resources.
- [OperatorHub.io](https://operatorhub.io/) — Catalog of practical Kubernetes operators.
- [stupid-kube-operators](https://github.com/null-channel/stupid-kube-operators) — Collection of intentionally inadvisable operators involving games, email, GitHub Actions, labels, and two-faced Pods.

## Contributing

Delightful discoveries are welcome. Please read the [contribution guidelines](CONTRIBUTING.md) before submitting an addition.

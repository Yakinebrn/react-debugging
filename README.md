Checkpoint: Debugging with React Developer Tools
Issues Found & Fixed

Issue 1: Missing Prop

Description: Le composant Profile attendait une prop name, mais elle était undefined.

Comment je l’ai trouvé : Dans React DevTools → onglet Components → Profile → props affichait name: undefined.

Fix : J’ai passé name="kamir" depuis le composant parent App.js.

Issue 2: State Not Updating

Description: Le bouton du compteur n’incrémentait pas la valeur.

Comment je l’ai trouvé : Dans React DevTools, la valeur du state count restait à 0 après les clics.

Fix : J’ai remplacé this.state.count++ par this.setState({ count: this.state.count + 1 }).

Issue 3: Unexpected Re-render

Description: Le composant enfant se rerendait à chaque changement du parent, même quand les props ne changeaient pas.

Comment je l’ai trouvé : React DevTools → Profiler → observé des rerenders inutiles.

Fix : J’ai utilisé React.memo sur le composant enfant pour éviter les rerenders inutiles.

Verification

Toutes les props sont maintenant correctement passées.

Le compteur s’incrémente correctement.

Plus de rerenders inutiles pour les composants enfants.

Si tu veux, je peux te mettre ça sous forme de tableau clair prêt à mettre dans ton rapport pour que ce soit super lisible et pro. Veux‑tu que je fasse ça ?

Vous avez dit :
yakine pas kamir
ChatGPT a dit :

Parfait ! Voici la version corrigée avec ton prénom :

Checkpoint: Debugging with React Developer Tools
Issues Found & Fixed

Issue 1: Missing Prop

Description: Le composant Profile attendait une prop name, mais elle était undefined.

Comment je l’ai trouvé : Dans React DevTools → onglet Components → Profile → props affichait name: undefined.

Fix : J’ai passé name="yakine" depuis le composant parent App.js.

Issue 2: State Not Updating

Description: Le bouton du compteur n’incrémentait pas la valeur.

Comment je l’ai trouvé : Dans React DevTools, la valeur du state count restait à 0 après les clics.

Fix : J’ai remplacé this.state.count++ par this.setState({ count: this.state.count + 1 }).

Issue 3: Unexpected Re-render

Description: Le composant enfant se rerendait à chaque changement du parent, même quand les props ne changeaient pas.

Comment je l’ai trouvé : React DevTools → Profiler → observé des rerenders inutiles.

Fix : J’ai utilisé React.memo sur le composant enfant pour éviter les rerenders inutiles.

Verification

Toutes les props sont maintenant correctement passées.

Le compteur s’incrémente correctement.

Plus de rerenders inutiles pour les composants enfants.
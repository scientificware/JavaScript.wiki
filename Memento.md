# Mémento JavaScript (ES6+ / Node.js)

## • Premiers pas avec JavaScript

### Types de base et littéraux

| Type | Syntaxe / Exemples | Notes |
| :--- | :--- | :--- |
| Nombres (`number`) | `783`, `0`, `-192`, `9.23`, `0b010` (binaire), `0o642` (octal), `0xF3` (hexa), `-1.7e-6` | Entiers et flottants réunis, immutable |
| Grands entiers (`bigint`) | `9007199254740991n` | Entiers de précision arbitraire, immutable |
| Booléens (`boolean`) | `true`, `false` | Immutable |
| Chaînes (`string`) | `"Un\nDeux"`, `'L\'âme'`, `""` (vide), `` `X\tY\t${z}` `` | `\n` saut de ligne, `\t` tabulation, interpolation avec backticks, immutable |
| Octets (`Uint8Array` / `Buffer`) | `new Uint8Array([72, 9, 64])`, `Buffer.from("toto")` | Séquence d'octets (`Buffer` sous Node.js) |
| Valeurs nulles / indéfinies | `x = null`, `y = undefined` | `null` (absence intentionnelle), `undefined` (non initialisé) |

### Identificateurs, variables et affectations
```javascript
// Identificateurs valides : a, toto, x7, y_max, BigOne, $el (interdits : 8y, let, for)
let x = 1.2 + 8 + Math.sin(y);   // Variable modifiable (portée bloc)
const PI = 3.14;                 // Constante (réaffectation interdite)
let a = 0, b = 0, c = 0;         // Déclarations multiples
let [y, z, r] = [9.2, -7.6, 0];  // Affectations par déstructuration
[a, b] = [b, a];                 // Échange de valeurs
let [premier, ...reste] = seq;   // Déstructuration : premier élément, le reste en tableau
x += 3;                          // Incrémentation (x = x + 3)
x -= 2;                          // Décrémentation (x = x - 2)
delete obj.prop;                 // Suppression d'une propriété d'objet
```

### Conversions

| Action | Syntaxe | Résultat |
| :--- | :--- | :--- |
| Vérifier le type | `typeof expression` | Chaîne du type (`"number"`, `"string"`, `"object"`, etc.) |
| Chaîne → Entier (base 10 ou 16) | `parseInt("15", 10)` / `parseInt("3f", 16)` | `15` / `63` |
| Flottant → Entier (troncature) | `Math.trunc(15.56)` | `15` |
| Chaîne → Flottant | `parseFloat("-11.24e8")` ou `Number("-11.24e8")` | `-1124000000` |
| Arrondi à *b* décimales | `Number((15.56).toFixed(1))` / `Math.round(3.57)` | `15.6` / `4` |
| Conversion en booléen | `Boolean(x)` ou `!!x` | `false` si `0`, `""`, `null`, `undefined`, `NaN`, `false` ; sinon `true` |
| Représentation chaîne / JSON | `String(x)` / `JSON.stringify(x)` | `"…"` |
| Code ASCII/Unicode ↔ Caractère | `String.fromCharCode(64)` / `'@'.charCodeAt(0)` | `'@'` / `64` |
| Tableau d'octets → `Uint8Array` | `new Uint8Array([72, 9, 64])` | `Uint8Array(3) [72, 9, 64]` |
| Chaîne → Tableau de caractères | `Array.from("abc")` ou `[..."abc"]` | `['a', 'b', 'c']` |
| Tableau de couples → Objet / Map | `Object.fromEntries([[3, "trois"], [1, "un"]])` | `{ '1': 'un', '3': 'trois' }` |
| Tableau → Ensemble | `new Set(["un", "deux"])` | `Set(2) { 'un', 'deux' }` |
| Transformation de tableau (`map`) | `['1', '29', '-3'].map(x => Number(x))` | `[1, 29, -3]` |

### Opérateurs arithmétiques et fonctions mathématiques

| Opération | Syntaxe | Exemple / Résultat |
| :--- | :--- | :--- |
| Addition / Soustraction | `a + b` / `a - b` | `(1 + 5.3) * 2` → `12.6` |
| Multiplication / Division exacte | `a * b` / `a / b` | `a * b` / `a / b` |
| Division entière / Modulo | `Math.trunc(a / b)` / `a % b` | Quotient entier / Reste de division |
| Puissance (*aᵇ*) | `a ** b` ou `Math.pow(4, 3)` | `64` |
| Produit matriciel | *Non disponible nativement en JavaScript* | Nécessite une bibliothèque externe (ex: `mathjs`) |
| Valeur absolue | `Math.abs(-3.2)` | `3.2` |
| Objet `Math` (angles en radians) | `Math.sin`, `Math.PI`, `Math.cos`, `Math.sqrt`, `Math.log`, `Math.ceil`, `Math.floor`, `Math.E` | `Math.sin(Math.PI/4)` → `0.707…`, `Math.sqrt(81)` → `9`, `Math.log(Math.E**2)` → `2`, `Math.ceil(12.5)` → `13`, `Math.floor(12.5)` → `12` |

### Opérateurs de comparaison et logique

| Comparateur | Syntaxe | Logique | Syntaxe |
| :--- | :--- | :--- | :--- |
| `a` égal à `b` (valeur et type / valeur) | `a === b` / `a == b` | Et logique (les deux en même temps) | `a && b` |
| `a` différent de `b` (valeur et type / valeur) | `a !== b` / `a != b` | Ou logique (l'un, l'autre ou les deux) | `a || b` |
| `a` supérieur [ou égal] à `b` | `a > b` / `a >= b` | Non logique | `!a` |
| `a` inférieur [ou égal] à `b` | `a < b` / `a <= b` | Test vrai / faux implicite | `if (x)` / `if (!x)` |
| `a` [pas] dans `b` (tableau / clé objet) | `b.includes(a)` / `'cle' in obj` | Constantes | `true`, `false` |

---

## • Affichage, saisie et formatage

### Affichage et saisie
```javascript
console.log("v=", 3, "cm :", x, ",", y + 4);    // Affichage dans la console (navigateur ou Node.js)
let s = prompt("Directives:");                   // Navigateur uniquement (retourne string ou null)

// Saisie en console sous Node.js (module readline)
import * as readline from 'node:readline/promises';
const rl = readline.createInterface({ input: process.stdin, output: process.stdout });
const rep = await rl.question("Directives: ");
rl.close();
```

### Formatage de chaînes (Template literals)
```javascript
`modele${x} ${y} ${r}`                           // Insertion par interpolation (backticks ` `)
(45.72793).toFixed(3)                            // Résultat : '45.728' (précision décimale)
"toto".padStart(10, " ")                         // Résultat : '      toto' (aligné à droite sur 10)
JSON.stringify("L'ame")                          // Résultat : '"L'ame"' (représentation littérale)
```

---

## • Le flux d'instruction

### Les conditions
```javascript
if (age <= 18) {
    etat = "Enfant";
} else if (age > 65) {
    etat = "Retraité";
} else {
    etat = "Actif";
}
```

### La boucle « Tant que » (`while`)
```javascript
// Exemple 1 : Compteur simple
let compteur = 1;
while (compteur <= 10) {
    console.log(compteur);
    compteur = compteur + 1;
}

// Exemple 2 : Somme des carrés de 1 à 100
let s = 0;
let i = 1;
while (i <= 100) {
    s = s + i**2;
    i = i + 1;
}
console.log("somme:", s);
```

### La boucle « Pour » (`for`) et contrôle de boucle
```javascript
// Boucle classique avec compteur : for (initialisation; condition; incrément)
for (let i = 0; i < 5; i++) { ... }             // 0 1 2 3 4
for (let i = 2; i < 12; i += 3) { ... }         // 2 5 8 11
for (let i = 20; i > 5; i -= 5) { ... }         // 20 15 10

// Parcours des valeurs d'une chaîne (comptage des 'e')
let s = "Du texte";
let cpt = 0;
for (const c of s) {
    if (c === "e") {
        cpt = cpt + 1;
    }
}
console.log("trouvé", cpt, "'e'");

// Parcours par index (bornage des valeurs > 15)
let lst = [11, 18, 9, 12, 23, 4, 17];
let perdu = [];
for (let idx = 0; idx < lst.length; idx++) {
    let val = lst[idx];
    if (val > 15) {
        perdu.push(val);
        lst[idx] = 15;
    }
}
console.log("modif:", lst, "-modif:", perdu);

// Parcours simultané index et valeur
for (const [indice, element] of liste.entries()) {
    console.log(indice, element);
}

// Parcours simultané de deux tableaux (pas de fonction zip native)
for (let i = 0; i < Math.min(liste1.length, liste2.length); i++) {
    console.log(liste1[i], liste2[i]);
}
```
*(Contrôle de boucle : `break` pour sortir immédiatement, `continue` pour passer à l'itération suivante. Le bloc `else` sur une boucle n'est pas disponible sur JavaScript.)*

---

## • Factoriser le code

### Créer et appeler une fonction
```javascript
function addition(a, b) {
    return (a + b);
}

/** documentation JSDoc */
function fct(x, y, z) {
    // bloc instructions, calcul de res
    return res;
}

let r = fct(3, i + 2, 2 * i);

// Fonction fléchée (Arrow function)
const carre = (x) => x * x;

// Syntaxe avancée (paramètres par défaut, paramètres du reste)
function fctAvancee(x, y, z, a = 3, b = 5, ...args) {
    // args est un tableau contenant les arguments supplémentaires
}
```

### Importer un module
```javascript
import fs from 'node:fs';                        // Import par défaut (ES Modules)
import { randint } from './monmod.js';           // Import nommé
import * as jsonUtils from './jsonUtils.js';     // Import complet sous un espace de noms
import { nom1, nom2 as fct } from './monmod.js'; // Import direct et renommage
```

### Gestion des erreurs et exceptions
```javascript
throw new Error("Message d'erreur");             // Signalisation manuelle

try {
    // bloc traitement normal
} catch (e) {
    // bloc traitement erreur (e.message, e.name)
} finally {
    // traitements finaux dans tous les cas
}
// Note : Le bloc "else" sur un try/catch n'est pas disponible sur JavaScript.
```

---

## • Les séquences et conteneurs

### Indexation et tranches (Slicing)
Exemple sur `lst = [10, 20, 30, 40, 50]` (`lst.length` → `5`) :

| Expression | Résultat | Explication |
| :--- | :--- | :--- |
| `lst[0]` / `lst.at(-1)` | `10` / `50` | Premier / Dernier élément (`lst[-1]` retourne `undefined`) |
| `lst[1]` / `lst.at(-2)` | `20` / `40` | Deuxième / Avant-dernier élément |
| `lst.slice(1, 3)` | `[20, 30]` | De l'index 1 inclus à 3 exclu |
| `lst.slice(0, 3)` / `lst.slice(3)` | `[10, 20, 30]` / `[40, 50]` | Du début à 3 exclu / De 3 inclus à la fin |
| `lst.slice(1, -1)` / `lst.slice(0, -1)` | `[20, 30, 40]` / `[10, 20, 30, 40]` | Avec indexation négative |
| `lst.slice(-3, -1)` | `[30, 40]` | Tranche négative |
| `lst.filter((_, i) => i % 2 === 0)` | `[10, 30, 50]` | Pas de 2 (pas de syntaxe de pas natif dans `slice`) |
| `[...lst].reverse()` | `[50, 40, 30, 20, 10]` | Inversion sans modifier l'original |
| `lst.slice()` ou `[...lst]` | `[10, 20, 30, 40, 50]` | Copie superficielle du tableau |

### Opérations génériques sur conteneurs
`c.length`, `Math.min(...c)`, `Math.max(...c)`, `c.reduce((a, b) => a + b, 0)` (somme), `[...c].sort()`, `[...c].reverse()`, `c.every(fn)` (`all`), `c.some(fn)` (`any`), `c.length = 0` (vider), `c.concat(c2)` (concaténation), `c.indexOf(val)`, `c.filter(x => x === val).length` (compter).
* **Copies :** `[...c]` ou `{...obj}` (superficielle), `structuredClone(c)` (en profondeur).

### Opérations sur les tableaux (`Array`) et tuples
```javascript
// Tuples : Non disponible nativement sur JavaScript (on utilise des tableaux figés)
const t1 = Object.freeze([1, 5, 9]);             // Tableau rendu immutable

// Tableaux (Array - modifiables)
let lst = [10, 20, 30, 40, 50];
lst[4] = 25;                                     // Modification d'un élément
lst.splice(1, 3, 15, 25);                        // Remplace 3 éléments dès l'index 1 par 15, 25
lst.splice(3, 1);                                // Suppression par index (1 élément à l'index 3)
lst.splice(3, 2);                                // Suppression par tranche (2 éléments dès l'index 3)
lst.push(val);                                   // Ajout à la fin
lst.push(...seq);                                // Ajout d'une séquence à la fin
lst.splice(idx, 0, val);                         // Insertion à l'index idx
lst.splice(lst.indexOf(val), 1);                 // Suppression première occurrence de val
lst.pop();                                       // Supprime et retourne le dernier élément (shift() pour le 1er)
lst.sort((a, b) => a - b);                       // Tri numérique sur place (alphabétique par défaut)
lst.reverse();                                   // Inversion sur place
```

### Opérations sur les chaînes de caractères (`String`)

| Fonction / Méthode | Syntaxe / Exemple | Résultat |
| :--- | :--- | :--- |
| Casse (`s = "LoReM iPsUm"`) | `s.toLowerCase()` / `s.toUpperCase()` | `"lorem ipsum"` / `"LOREM IPSUM"` (pas de `title`/`capitalize` natif) |
| Éclater sur les blancs | `"des mots espacés".trim().split(/\s+/)` | `['des', 'mots', 'espacés']` |
| Éclater sur séparateur | `"1,4,8,2".split(",")` | `['1', '4', '8', '2']` |
| Joindre une séquence | `['toto', '12', 'pswd'].join(':')` | `'toto:12:pswd'` |
| Tests et recherches | `s.startsWith(prefix)`, `s.endsWith(suffix)`, `s.indexOf(sub)`, `s.includes(sub)` | Booléen ou position (`-1` si absent) |
| Nettoyage / Alignement | `s.trim()`, `s.padStart(larg, '0')`, `s.padEnd(larg)`, `new TextEncoder().encode(s)` | Chaîne transformée ou `Uint8Array` |

### Les objets (`Object`), dictionnaires (`Map`) et ensembles (`Set`)
```javascript
// Objets littéraux (équivalent courant des dictionnaires clé/valeur)
let d = { 1: "un", 3: "trois", 2: "deux", "pi": 3.14 };
let dVide = {};
d["clé"] = "valeur";                             // Ajout / Modification
let val = d["clé"];                              // Lecture
delete d["clé"];                                 // Suppression
Object.assign(d, d2);                            // Fusion / Mise à jour
Object.keys(d) / Object.values(d) / Object.entries(d); // Tableaux de clés / valeurs / couples
let v = d["clé"] ?? "défaut";                    // Lecture sécurisée avec valeur par défaut
let copieD = { ...d };

for (const [cle, valeur] of Object.entries(d)) {
    console.log(cle, valeur);
}

// Map (dictionnaire acceptant tout type de clé)
let m = new Map([[1, "un"], [true, "vrai"]]);
m.set("clé", "valeur"); m.get("clé"); m.has("clé"); m.delete("clé");

// Ensembles (Set - éléments uniques, conserve l'ordre d'insertion)
let s = new Set([1, 9, 3, 0]);
let sVide = new Set();
// Opérateurs ensemblistes (ES2025+) : s1.union(s2), s1.intersection(s2), s1.difference(s2), s1.symmetricDifference(s2)
// Méthodes : s.add(x), s.delete(x), s.has(x), s.clear(), new Set(s) (copie)
```

---

## • Manipuler les fichiers

*(Note : La manipulation directe du système de fichiers est réservée à **Node.js** via le module `node:fs`. Non disponible dans un navigateur web standard pour des raisons de sécurité).*

### Modes de flux fichier (Drapeaux Node.js `fs`)

| Drapeau | Action |
| :--- | :--- |
| `'r'` | Ouvrir en lecture seule (défaut). |
| `'w'` | Ouvrir en écriture. Écrase l'existant. |
| `'wx'` | Ouvrir en écriture si inexistant (échoue sinon). |
| `'a'` | Ouvrir en écriture. Ajoute à l'existant. |
| `'r+'` / `'w+'` | Lecture et écriture combinées. |

### Lire et écrire un fichier texte (Node.js)
```javascript
import fs from 'node:fs';

// Écriture synchrone simple
fs.writeFileSync("fic.txt", "coucou", { encoding: "utf8" });

// Ajout à la fin d'un fichier
fs.appendFileSync("fic.txt", "\nnouvelle ligne", "utf8");

// Lecture complète et parcours ligne par ligne
const contenu = fs.readFileSync("texte.txt", "utf8");
for (const ligne of contenu.split(/\r?\n/)) {
    console.log(ligne);
}
```

### Lire et écrire un fichier CSV ou JSON
```javascript
import fs from 'node:fs';

// CSV : Non disponible nativement sur JavaScript (traitement manuel ou module externe csv-parse)
const lignesCSV = fs.readFileSync("fichier.csv", "utf8").split("\n").map(l => l.split(";"));

// JSON : Lecture et Écriture (Natif en JS)
const texteJson = fs.readFileSync("fichier.json", "utf8");
const objet = JSON.parse(texteJson);

fs.writeFileSync("fichier.json", JSON.stringify(objet, null, 2), "utf8");
```

### Navigation, chemins et opérations système (`node:fs`, `node:path`, `node:process`)
```javascript
import fs from 'node:fs';
import path from 'node:path';
import process from 'node:process';

// Navigation dans l'arborescence
console.log(process.cwd());                      // Ex: /home/antoine
process.chdir('essais');                         // Ex: /home/antoine/essais
fs.mkdirSync('test', { recursive: true });

// Chemins et tests (node:path et node:fs)
const chemin = "/tmp/dir/dir2/fichier.txt";
path.basename(chemin);                           // 'fichier.txt'
path.dirname(chemin);                            // '/tmp/dir/dir2'
fs.existsSync(chemin);                           // Si le chemin existe (true/false)
fs.statSync(chemin).isFile();                    // Si c'est un fichier
fs.statSync(chemin).isDirectory();               // Si c'est un dossier
fs.readdirSync("/tmp/dir");                      // Lister le contenu d'un répertoire

// Copier, déplacer, supprimer
fs.cpSync("dossier1", "dossier2", { recursive: true });
fs.copyFileSync("fichier1", "fichier2");
fs.renameSync("dossier1", "dossier2");
fs.unlinkSync("fichier");                        // Supprimer un fichier
fs.rmSync("dossier", { recursive: true, force: true }); // Supprimer un dossier

// Sérialisation binaire de variables (équivalent pickle)
// Non disponible sur JavaScript (on utilise JSON.stringify / JSON.parse ou v8.serialize sous Node.js)
```

### Exécuter des commandes système (`node:child_process`)
```javascript
import { execSync } from 'node:child_process';

// Méthode synchrone avec récupération de sortie et gestion d'erreurs (Node.js uniquement)
try {
    const stdout = execSync("ls -l", { encoding: "utf8" });
    console.log(stdout);                         // Sortie standard de la commande
} catch (e) {
    console.error("Erreur :", e.stderr);         // Message d'erreur et code (e.status)
}
```

---

## • Interagir avec les bases de données

### SQLite (`node:sqlite`) et MariaDB (`mysql2`)
```javascript
// SQLite natif (Node.js 22.5+)
import { DatabaseSync } from 'node:sqlite';
const base = new DatabaseSync('fichier.db');

// Exécuter une requête (INSERT, UPDATE, DELETE)
const insert = base.prepare('INSERT INTO table (col) VALUES (?)');
insert.run(valeur);

// Récupérer des données (SELECT)
const query = base.prepare('SELECT * FROM table WHERE id = ?');
for (const ligne of query.all(id)) {
    console.log(ligne);
}
base.close();

// Connexion MariaDB / MySQL : Non disponible nativement sur JavaScript
// Nécessite l'installation d'un pilote externe (ex: npm install mysql2)
```

---

## • Modélisation UML et Programmation orientée objet

### Modélisation UML
* **Attributs et méthodes :** `+attributPublic`, `-attributPrive` (`#` en JS), `+methodePublique(argument): valeurRetour`, `-methodePrivee(): valeurRetour`.
* **Relations :** Héritage (`▷`), Association (`—`), Agrégation (`◇`), Composition (`◆`).

### Implémentation d'une classe
```javascript
class Classe extends ClasseHeritee {
    #attributPrive = null;                       // Déclaration d'un champ privé (#)

    constructor(argument) {
        super();                                 // Appel obligatoire au constructeur parent
        this.attributPublic = argument;
        this.#attributPrive = null;
        let variableLocale = 0;
    }

    #methodePrivee(argument) {
        // Méthode privée
    }

    methodePublique() {
        // Méthode publique
    }
}

const instanceClasse = new Classe(argument);
instanceClasse.methodePublique();
```

### Méthodes spéciales et comparaison riche

| Méthode | Action | Méthode / Opérateur | Comparateur |
| :--- | :--- | :--- | :--- |
| `toString()` | Si l'objet est converti en texte | *Non disponible sur JavaScript* | Surcharge de `==` / `!=` impossible |
| `valueOf()` | Si l'objet est converti en primitif (nombre) | *Non disponible sur JavaScript* | Surcharge de `>` / `>=` impossible |
| `[Symbol.toPrimitive](hint)` | Conversion personnalisée (`'number'`, `'string'`) | *Non disponible sur JavaScript* | Surcharge de `<` / `<=` impossible |

---

## • La programmation réseau, Web et Multithread

### Créer un serveur et un client Socket
```javascript
// Serveur TCP Socket (Node.js uniquement - module node:net)
import net from 'node:net';
const serveur = net.createServer((client) => {
    client.on('data', (data) => {
        const requete = data.toString('utf8');
        client.write(reponse);
        client.end();
    });
});
serveur.listen(50000);

// Client TCP Socket (Node.js)
import net from 'node:net';
const client = net.createConnection({ host: '127.0.0.1', port: 50000 }, () => {
    client.write(requete);
});
client.on('data', (data) => {
    const reponse = data.toString('utf8');
    client.end();
});
```

### Serveur Web HTTP, Services Web et Multithread
```javascript
// Créer un serveur Web HTTP (Node.js - module node:http)
import http from 'node:http';
const httpd = http.createServer((req, res) => {
    res.writeHead(200, { 'Content-Type': 'text/plain; charset=utf-8' });
    res.end('Réponse du serveur');
});
httpd.listen(80);
// Note : Le support natif des scripts CGI n'est pas disponible sur JavaScript.

// Utiliser des services Web (API - Natif Navigateur et Node.js 18+)
const reponse = await fetch(urlApi);
const donnees = await reponse.json();            // Ou await reponse.text()

// Le multithread (Web Workers dans le navigateur / worker_threads dans Node.js)
import { Worker } from 'node:worker_threads';
const worker = new Worker('./script_worker.js', { workerData: arguments });
```
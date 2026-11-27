# speedwagon-hub
# Joint France — Prototype de commande (Test uniquement)

> **Avertissement :** Ceci est un prototype fictif réalisé à des fins de test uniquement. Aucune vente réelle n'est effectuée et aucun paiement n'est traité.

## Aperçu du code (HTML / CSS / JS de test)

Copiez le code ci-dessous dans un fichier nommé `test-commande.html` et ouvrez-le dans votre navigateur pour tester le formulaire de commande fictif :

```html
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Joint France — Commande Test</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f4f6f8;
      margin: 0;
      padding: 24px;
      color: #222;
    }
    .container {
      max-width: 520px;
      margin: 0 auto;
      background: #fff;
      padding: 24px;
      border-radius: 10px;
      box-shadow: 0 4px 14px rgba(0, 0, 0, 0.08);
    }
    .badge {
      display: inline-block;
      background: #fff3cd;
      color: #856404;
      padding: 4px 10px;
      border-radius: 6px;
      font-size: 12px;
      font-weight: bold;
      margin-bottom: 12px;
    }
    h1 {
      margin-top: 0;
      font-size: 22px;
    }
    label {
      display: block;
      margin-top: 14px;
      font-weight: bold;
      font-size: 14px;
    }
    select, input, button {
      width: 100%;
      padding: 10px;
      margin-top: 6px;
      border-radius: 6px;
      border: 1px solid #ccc;
      font-size: 14px;
      box-sizing: border-box;
    }
    button {
      margin-top: 20px;
      background: #198754;
      color: #fff;
      border: none;
      font-weight: bold;
      cursor: pointer;
    }
    button:hover {
      background: #157347;
    }
    .resume {
      margin-top: 20px;
      padding: 14px;
      background: #eef6ff;
      border-left: 4px solid #0d6efd;
      border-radius: 6px;
      display: none;
    }
  </style>
</head>
<body>
  <div class="container">
    <span class="badge">MODE TEST — AUCUNE VENTE RÉELLE</span>
    <h1>Joint France — Passer une commande test</h1>

    <form id="commandeForm">
      <label for="produit">Modèle / Type de joint</label>
      <select id="produit" required>
        <option value="Joint torique standard (Pack x10)" data-prix="12">Joint torique standard (Pack x10) — 12 €</option>
        <option value="Joint plat renforcé (Pack x5)" data-prix="15">Joint plat renforcé (Pack x5) — 15 €</option>
        <option value="Kit complet d'étanchéité" data-prix="29">Kit complet d'étanchéité — 29 €</option>
      </select>

      <label for="quantite">Quantité</label>
      <input type="number" id="quantite" min="1" max="50" value="1" required />

      <label for="nom">Nom complet (fictif autorisé)</label>
      <input type="text" id="nom" placeholder="Ex. : Jean Dupont" required />

      <label for="ville">Ville de livraison (France)</label>
      <input type="text" id="ville" placeholder="Ex. : Lyon" required />

      <button type="submit">Simuler la commande</button>
    </form>

    <div id="resume" class="resume"></div>
  </div>

  <script>
    const form = document.getElementById("commandeForm");
    const resume = document.getElementById("resume");

    form.addEventListener("submit", function (e) {
      e.preventDefault();

      const select = document.getElementById("produit");
      const produitTexte = select.options[select.selectedIndex].text;
      const prixUnitaire = Number(select.options[select.selectedIndex].dataset.prix);
      const quantite = Number(document.getElementById("quantite").value);
      const nom = document.getElementById("nom").value.trim();
      const ville = document.getElementById("ville").value.trim();
      const total = prixUnitaire * quantite;

      resume.style.display = "block";
      resume.innerHTML = `
        <strong>Commande fictive enregistrée (test)</strong><br />
        Client : ${nom}<br />
        Destination : ${ville} (France)<br />
        Article : ${produitTexte}<br />
        Quantité : ${quantite}<br />
        Total simulé : <strong>${total} €</strong> (aucun débit effectué)
      `;
    });
  </script>
</body>
</html>
```
<!-- À coller juste avant la fermeture de </style> ou dans une balise <style> dédiée -->
<style>
  body {
    background:
      radial-gradient(circle at 15% 20%, rgba(13, 110, 253, 0.14), transparent 45%),
      radial-gradient(circle at 85% 80%, rgba(25, 135, 84, 0.14), transparent 45%),
      linear-gradient(135deg, #eef2f7 0%, #f8fafc 50%, #e9eff5 100%);
    min-height: 100vh;
  }

  .container {
    background: rgba(255, 255, 255, 0.95);
    backdrop-filter: blur(6px);
  }
</style>
<style>
  body.fond-technique {
    background-color: #f1f5f9;
    background-image:
      linear-gradient(to right, rgba(15, 23, 42, 0.05) 1px, transparent 1px),
      linear-gradient(to bottom, rgba(15, 23, 42, 0.05) 1px, transparent 1px);
    background-size: 24px 24px;
  }
</style>

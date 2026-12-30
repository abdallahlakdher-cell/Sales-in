# Sales-intechna-sales-app/from flask import Flask, render_template, request, redirect, url_for
import sqlite3
from datetime import datetime

app = Flask(__name__)
DB_NAME = "techna_sales.db"

def init_db():
    with sqlite3.connect(DB_NAME) as conn:
        conn.execute('''
            CREATE TABLE IF NOT EXISTS commandes (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                client TEXT NOT NULL,
                produit TEXT NOT NULL,
                quantite INTEGER NOT NULL,
                montant REAL NOT NULL,
                commercial TEXT NOT NULL,
                statut_adv TEXT DEFAULT 'En attente',
                statut_recouvrement TEXT DEFAULT 'Non payé',
                date_creation TEXT NOT NULL
            )
        ''')
        conn.commit()

@app.route('/', methods=['GET'])
def index():
    with sqlite3.connect(DB_NAME) as conn:
        conn.row_factory = sqlite3.Row
        commandes = conn.execute('SELECT * FROM commandes ORDER BY id DESC').fetchall()
    return render_template('index.html', commandes=commandes)

@app.route('/ajouter', methods=['POST'])
def ajouter():
    client = request.form['client']
    produit = request.form['produit']
    quantite = int(request.form['quantite'])
    montant = float(request.form['montant'])
    commercial = request.form['commercial']
    date_creation = datetime.now().strftime("%Y-%m-%d %H:%M")

    with sqlite3.connect(DB_NAME) as conn:
        conn.execute('''
            INSERT INTO commandes (client, produit, quantite, montant, commercial, date_creation)
            VALUES (?, ?, ?, ?, ?, ?)
        ''', (client, produit, quantite, montant, commercial, date_creation))
        conn.commit()
    return redirect(url_for('index'))

@app.route('/update_adv/<int:id>', methods=['POST'])
def update_adv(id):
    nouveau_statut = request.form['statut_adv']
    with sqlite3.connect(DB_NAME) as conn:
        conn.execute('UPDATE commandes SET statut_adv = ? WHERE id = ?', (nouveau_statut, id))
        conn.commit()
    return redirect(url_for('index'))

@app.route('/update_recouvrement/<int:id>', methods=['POST'])
def update_recouvrement(id):
    nouveau_statut = request.form['statut_recouvrement']
    with sqlite3.connect(DB_NAME) as conn:
        conn.execute('UPDATE commandes SET statut_recouvrement = ? WHERE id = ?', (nouveau_statut, id))
        conn.commit()
    return redirect(url_for('index'))

if __name__ == '__main__':
    init_db()
    # host='0.0.0.0' est indispensable pour que GitHub Codespaces expose le port correctement
    app.run(host='0.0.0.0', port=5000, debug=True) 
    <!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Techna Tunisie - Suivi des Commandes & Recouvrement</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body class="bg-light">

<nav class="navbar navbar-dark bg-primary mb-4">
    <div class="container-fluid">
        <span class="navbar-brand mb-0 h1">Techna Tunisie | Sales & ADV</span>
    </div>
</nav>

<div class="container">
    <!-- Formulaire d'ajout (Commercial) -->
    <div class="card shadow-sm mb-4">
        <div class="card-header bg-white fw-bold">Nouvelle Commande (Espace Commercial)</div>
        <div class="card-body">
            <form action="/ajouter" method="POST" class="row g-3">
                <div class="col-md-3">
                    <input type="text" name="client" class="form-control" placeholder="Nom du client" required>
                </div>
                <div class="col-md-3">
                    <input type="text" name="produit" class="form-control" placeholder="Produit / Référence" required>
                </div>
                <div class="col-md-1">
                    <input type="number" name="quantite" class="form-control" placeholder="Qté" min="1" required>
                </div>
                <div class="col-md-2">
                    <input type="number" step="0.001" name="montant" class="form-control" placeholder="Montant (TND)" required>
                </div>
                <div class="col-md-2">
                    <input type="text" name="commercial" class="form-control" placeholder="Commercial" required>
                </div>
                <div class="col-md-1">
                    <button type="submit" class="btn btn-success w-100">Ajouter</button>
                </div>
            </form>
        </div>
    </div>

    <!-- Tableau de suivi (ADV & Recouvrement) -->
    <div class="card shadow-sm">
        <div class="card-header bg-white fw-bold">Suivi des Commandes</div>
        <div class="card-body table-responsive">
            <table class="table table-hover align-middle">
                <thead class="table-light">
                    <tr>
                        <th>#</th>
                        <th>Date</th>
                        <th>Client</th>
                        <th>Produit (Qté)</th>
                        <th>Montant</th>
                        <th>Commercial</th>
                        <th>Statut ADV</th>
                        <th>Recouvrement (Commercial)</th>
                    </tr>
                </thead>
                <tbody>
                    {% for c in commandes %}
                    <tr>
                        <td>{{ c.id }}</td>
                        <td class="text-muted small">{{ c.date_creation }}</td>
                        <td class="fw-semibold">{{ c.client }}</td>
                        <td>{{ c.produit }} ({{ c.quantite }})</td>
                        <td>{{ "%.3f"|format(c.montant) }} TND</td>
                        <td>{{ c.commercial }}</td>
                        
                        <!-- Mise à jour ADV -->
                        <td>
                            <form action="/update_adv/{{ c.id }}" method="POST" class="d-flex">
                                <select name="statut_adv" class="form-select form-select-sm me-1" onchange="this.form.submit()">
                                    <option value="En attente" {% if c.statut_adv == 'En attente' %}selected{% endif %}>En attente</option>
                                    <option value="Validée" {% if c.statut_adv == 'Validée' %}selected{% endif %}>Validée</option>
                                    <option value="En préparation" {% if c.statut_adv == 'En préparation' %}selected{% endif %}>En préparation</option>
                                    <option value="Livrée" {% if c.statut_adv == 'Livrée' %}selected{% endif %}>Livrée</option>
                                </select>
                            </form>
                        </td>

                        <!-- Mise à jour Recouvrement -->
                        <td>
                            <form action="/update_recouvrement/{{ c.id }}" method="POST" class="d-flex">
                                <select name="statut_recouvrement" class="form-select form-select-sm me-1" onchange="this.form.submit()">
                                    <option value="Non payé" {% if c.statut_recouvrement == 'Non payé' %}selected{% endif %}>Non payé</option>
                                    <option value="Partiellement payé" {% if c.statut_recouvrement == 'Partiellement payé' %}selected{% endif %}>Partiellement payé</option>
                                    <option value="Payé" {% if c.statut_recouvrement == 'Payé' %}selected{% endif %}>Payé</option>
                                </select>
                            </form>
                        </td>
                    </tr>
                    {% else %}
                    <tr>
                        <td colspan="8" class="text-center text-muted py-4">Aucune commande enregistrée pour le moment.</td>
                    </tr>
                    {% endfor %}
                </tbody>
            </table>
        </div>
    </div>
</div>

</body>
</html>
# 1. Créer le dossier templates (si ce n'est pas déjà fait)
mkdir -p templates

# 2. Installer Flask
pip install -r requirements.txt

# 3. Lancer le serveur
python app.py

📘 Carpin App – Wiki
🔹 Introduzione

Carpin App è un’applicazione web sviluppata con Symfony per la gestione dei camion.
Permette di aggiungere, visualizzare ed eliminare camion, con immagini e statistiche rapide.
L’interfaccia è stata progettata con uno stile moderno basato su colori freddi e gradienti.

🔹 Funzionalità Principali

🚚 Gestione Camion – Aggiungi, modifica ed elimina camion dal database.

🖼 Visualizzazione Immagini – Ogni camion può avere un’immagine associata.

📊 Statistiche – Panoramica veloce dello stato e del numero dei camion.

🎨 UI Moderna – Navbar responsive, gradienti freddi e card con immagini.

🔹 Struttura del Progetto

Backend → Framework Symfony (PHP)

Frontend → Twig + CSS personalizzato

Database → Doctrine ORM (MySQL/PostgreSQL a seconda della configurazione)

Template → base.html.twig come layout principale

CSS → Stile unico definito in public/css/style.css

🔹 Rotte Principali

/ → Home Page con elenco camion

/camion/nuovo → Form per aggiungere un nuovo camion

/camion/elimina/{id} → Eliminazione camion selezionato

🔹 Esempio di Codice
Controller – Eliminazione Camion
#[Route('/camion/elimina/{id}', name: 'camion_elimina', methods: ['POST'])]
public function elimina(EntityManagerInterface $em, Camion $camion): Response
{
    $em->remove($camion);
    $em->flush();

    return $this->redirectToRoute('home');
}

Template – Pulsante Elimina
<form action="{{ path('camion_elimina', {'id': camion.id}) }}" method="post" 
      onsubmit="return confirm('Sei sicuro di voler eliminare questo camion?');">
    <button type="submit" class="btn-delete">Elimina</button>
</form>

🔹 Stile Grafico

Colori principali: gradienti freddi (blu, azzurro, viola)

Navbar: sticky con sfondo sfumato

Card camion: immagini con angoli arrotondati + pulsante elimina

Bottoni: effetto hover con transizione e ombre

🔹 To-Do Futuro

✅ Aggiunta immagini ai camion

✅ Pulsante elimina con conferma

🔲 Sistema di autenticazione utenti

🔲 Statistiche avanzate con grafici

🔲 Dashboard Admin

Vuoi che trasformi questa pagina wiki in un file README.md pronto per GitHub o preferisci che sia una pagina wiki interna al sito (ad esempio una rotta /wiki in Twig)?
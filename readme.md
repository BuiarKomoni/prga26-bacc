## Come gestire il progetto

Leggi il vademecum pubblicato in Opencampus e come primo compito compila l'annuncio di progetto dentro la cartella "Documentazione" di questo repository.

Settimanalmente aggiorna il repository Gitlab:

- Metti a giorno il diario di bordo all'interno del manuale di progetto nella cartella "Documentazione"
- Aggiorna il [calendario](https://edutich-my.sharepoint.com/:x:/g/personal/khp034_edu_ti_ch/EYAuATvC0bFHoaGgG584wOsBLEfSinxq62gKKgEjxEyVTw?e=fnLayO) con le riunioni/videochat che hai programmato con il committente
- Aggiungi tutto il materiale (diagrammi, analisi, ...) nel manuale di progetto presente nella cartella "Documentazione"
- Il codice realizzato va aggiunto in una cartella separata (meglio se zippato).

## Come aggiornare il repository Gitlab

Il repository Gitlab si può aggiornare online, ma ci sono delle limitazioni come la grandezza massima del singolo file (10MB). Le indicazioni per effettuare le operazioni base le trovi qui: [upload files](https://gitlab.com/-/experiment/new_project_readme_content:f5521ba35721ae84793b41f03b2b332a?https://docs.gitlab.com/ee/user/project/repository/web_editor.html#upload-a-file) e [crea nuovo file](https://gitlab.com/-/experiment/new_project_readme_content:f5521ba35721ae84793b41f03b2b332a?https://docs.gitlab.com/ee/user/project/repository/web_editor.html#create-a-file) .

La cosa migliore è però [clonare il progetto](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository) in locale. Successivamente puoi utilizzare un software per gestire il repository come[ "Sourcetree", "Gitnuro", ... ](https://git-scm.com/tools/guis)oppure aggiornare il repository da linea di comando:

```plaintext
cd cartella_dove_è_stato_clonato_il_progetto
git pull
git add -A && git commit -m "Commento relativo al caricaento dei files (esempio:Inserimento documenti iniziali)"
git push 
```



Vai nella cartella [ "risorse e software"](https://opencampus.edu.ti.ch/contentfolder/11398) pubblicata in Opencampus per avere un riassunto dei comandi Git.
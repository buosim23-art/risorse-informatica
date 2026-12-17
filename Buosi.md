# Mattia Buosi


1. Spiega la differenza tra Working Directory, Staging Area e Repository locale?

Working Directory: è la cartella sul tuo computer in cui lavori fisicamente sui file del progetto . Le modifiche qui non sono ancora state salvate nella cronologia di Git.
Staging Area: è un'area di preparazione intermedia dove inserisci solo le modifiche che vuoi includere nel prossimo salvataggio.
Repository locale: è il database nascosto di Git sul tuo PC in cui le modifiche vengono salvate in modo permanente nella cronologia del progetto.

2. Qual è la differenza operativa tra collegare un progetto già esistente sul PC tramite `git remote add origin` e scaricare un progetto con `git clone`?

Con `git remote add origin` si parte da un progetto già presente sul proprio computer e lo si collega manualmente a un repository remoto vuoto su GitHub per poterne poi caricare i file. Con `git clone`, invece, si parte da un repository già esistente su GitHub e se ne scarica una copia completa sul PC, creando automaticamente la cartella del progetto e impostando già il collegamento al repository remoto.

* Accounts von Nutzern welche länger als der entsprechende config Wert inaktiv waren (USER_INACTIVITY_BEFORE_DELETE) erhalten ein Ablaufdatum 
* dieses Ablaufdatum ist das aktuelle Datum plus der config Eintrag USER_INACTIVITY_TIME_TILL_DELETE (z.B. 3 Wochen)
* Nutzer erhalten eine entsprechende Infomail und die Möglichkeit der Löschung zu wiedersprechen (Nutzer deren Account ain Ablaufdatum haben werden nach dem Login gefragt ob sie wirklich gelöscht werden wollen)
* Nutzer erhalten vor der tatsächlichen Löschung noch eine Erinnerungsmail  
* Nach Erreichen des Ablaufdatums können Sie sich nicht mehr einloggen (derzeit wird der Account aber noch nicht gelöscht)
 
* Nutzer an welche die Mails nicht zugestellt werden konnte werden derzeit nicht zur Löschung vorgemerkt. Das soll ggf. noch geändert werden
* Nutzer die als einziger Dozent in einer Veranstaltung eingetragen sind sollten nicht gelöscht werden, dafür braucht es noch einen gesonderten Prozess, s. Ticket #1

* Nutzer können über eine Admin Oberfläche von dieser gesamtregelung ausgenommen werden dh. sie werden auch bei Inaktivität nicht gelöscht


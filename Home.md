* Accounts von Nutzer welche länger als der entsprechende config Wert inaktiv waren (USER_INACTIVITY_BEFORE_DELETE) erhalten ein Ablaufdatum 
* diese Ablaufdatum ist das aktuelle Datum plus der config Eintrag USER_INACTIVITY_TIME_TILL_DELETE (z.B. 3 Wochen)
* Nutzer erhalten eine entsprechende Infomail und die Möglichkeit der Löschung zu wiedersprechen (Nuter deren ccount ain Ablaufdatum haben werden nach dem Login gefragt ob sie wirklich gelöscht werden wollen)
* Nutzer erhalten vor der tatsächlichen Löschung noch eine Erinnerungsmail  
 
* Nutzer an welche die Mails nicht zugestellt werden konnten werden derzeit nicht zur löschung vorgemerkt. Das soll ggf. noch geändert werden
* Nutzer die als einziger Dozent in einer Veranstaltung eingetragen sind sollten nicht gelöscht werden, dafür braucht es noch einen gesonderte Prozess

* Nutzer können über eine Admin Oberfläche von dieser gesamtregelung ausgenommen werden dh. sie werden auch bei Inaktivität nicht gelöscht


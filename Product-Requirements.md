# Use Case Diagram

TEST

```mermaid
graph LR;
    A(User)-->B(Login);
    A(User)-->C(Giessen_aller_Pflanzentopfen)-->CA(Giessen_aller_Pflanzen);
    A(User)-->D(Giessen_spezifische_Pflanzentopfen)-->DA(Giessen_spezifische_Pflanzen);
    A(User)-->E(Status_von_Pflanzentopfen)-->EA(Temperatur_anzeigen)-->EB(Sonnenlicht_anzeigen)-->EC(Regenwahrscheinlichkeit_anzeigen)-->ED(Nährstoffe_anzeigen)-->EE{Kalk<br/>Hummus<br/>PH-Wert<br/>Phosphor<br/>Stickstoff<br/>Salz}
    Z(Administrator)-->F(Mehrsprachig)-->FE{Deutsch<br/>Englisch<br/>Französisch}
    Z(Administrator)-..->A(User)
    


linkStyle default stroke:white

```

![use_case_diagram](https://github.com/berufsbildung-basel/awmps/assets/132879041/befb039d-ff0b-4106-bc81-4c7f4653ae97)

Miro Board:
https://miro.com/welcomeonboard/THo5QVhyQ1ZyOVRkSDBsZHpmVWFBemQwNm9lU08zMDZZV3dTWFUyejl5bDRyNW9VbWVBRW1nOGlHYk9XUHFNNXwzNDU4NzY0NTMzNTEyMTA4MTcyfDI=?share_link_id=890950798798

| UseCaseNr | Titel | Beschreibung | Status |
| --- | --- | --- | --- |
| UC1 | Login | Als Benutzer muss ich ein Login besitzen damit nur ich Zugriff auf die Applikation habe damit andere nicht unbefugt Zugriff haben. | To Do |
| UC2 | Giessen der Pflanzen | Als Benutzer muss ich die Pflanzen manuell oder automatisch giessen indem ich dies in dem UI die Option giessen wähle. | To Do |
| UC3 | Status der Pflanzentöpfe | Als Benutzer muss ich den Status der Pflanzentöpfe auf der Benutzeroberfläche überprüfen um sicher zu gehen, dass die Pflanzen gut wachsen oder etwas benötigen. | To Do |
| UC4 | Mehrsprachigkeit | Als Benutzer brauche ich Mehrsprachigkeit um ein Verständnis für die Informationen zu haben auf der Benutzeroberfläche. | To Do |
| UC5 | Giessen spezifischer Pflanzen | Als Benutzer muss ich Optionen haben um individuell spezifische Pflanzen zu giessen und Optionen auf der Benutzeroberfläche zu haben. | To Do |
| UC6 | Temperaturen anzeigen | Als Benutzer brauche ich eine Temperaturen Anzeige damit ich sehen kann wie die Temperaturen im Pflanzen Topf aussehen. | To Do |
| UC7 | Sonnenlicht Werte anzeigen | Als Benutzer brauche ich eine Übersicht auf die Sonnenlicht Werte auf der Benutzeroberfläche um zu Prüfen, dass gerade genug Sonneneinstrahlung auf die Pflanzen einwirkt. | To Do |
| UC8 | Benachrichtigungen | Als Benutzer rauche ich Benachrichtigungen um mich zum Status der Pflanzen aufmerksam zu machen. | To Do |
| UC9 | Regeln fürs Giessen | Als Benutzer kann ich verschiedene Regeln individueller Pflanzen abhängig vom Wetter, Temperatur oder Sonneneinstrahlung betrachten. | To Do |
| UC10 (Admin) | Bearbeitung von Pflanzen | Als Admin habe ich Zugriff auf Bearbeitungsberechtigungen um die Informationen der Pflanzen anzupassen auf der Benutzeroberfläche. | To Do | 
| UC11 (Admin) | Entfernung von Pflanzen |Als Admin habe ich Zugriff auf Bearbeitungsberechtigungen um Pflanzen zu entfernen auf der Benutzeroberfläche. | To Do |
| UC12 (Admin) | Hinzufügen von Pflanzen | Als Admin habe ich Zugriff auf Bearbeitungsberechtigungen um Pflanzen auf der Benutzeroberfläche hinzuzufügen. | To Do | Als Benutzer rauche ich Benachrichtigungen um mich zum Status der Pflanzen aufmerksam zu machen. | To Do |
| UC13 (Admin) | Rollen erstellen | Als Admin kann ich verschiedenen Nutzern verschiedene Rollen zuteilen und somit auch verschiedene Freigaberechte geben. | To Do |
| UC14 (Admn) | Benutzer hinzufügen | Als Admin habe ich die Fähigkeit weitere Nutzer auf der Applikation hinzuzufügen. | To Do |
| UC15 (System) | Regeln fürs Giessen (Erstellen und Anpassen) | Das System erkennt welche Pflanze im Topf ist und erstellt eine Liste der regeln und kann diese auch ändern abhängig vom Wetter. | To Do |

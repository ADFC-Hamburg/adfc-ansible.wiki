1 Zunächst das git aktualisieren:

cd adfc-ansible
git pull origin master

1a. Sicherstellen das SSH Key geladen ist und funktioniert

ansible meet.adfc-intern.de -m ping

2. Event Rescale

ansible-playbook -v event-rescale.yml

Dann eine andere CPU größe angeben, z.B. cpx11

3. Eine VB für Event starten:

ansible-playbook -v -l vbedh01.dyndns.adfc-intern.de setup-meet-vb.yml


4. Die VB wieder löschen (bitte erst 20 Minuten nach dem Start)

ansible-playbook -v -l vbedh01.dyndns.adfc-intern.de delete-meet-vb.yml

(Schritte3 und 4 könnten natürlich auch für andere VBs vbedh02..03 gemacht 
werden).

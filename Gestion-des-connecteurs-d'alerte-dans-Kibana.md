Ce document explique comment créer et configurer les canaux de distributions des alertes en provenance d'ELK, en configurant des connecteurs d'alertes Teams et des connecteurs d'alertes Mail.

# Configuration du connecteur d'alertes : vers Teams
## 1. Dans Teams
### Configurer le Incomming Webhook
1. Clic droit sur le canal Teams concerné > **Connecteurs**
2. Catégorie : Tous > Webhook entrant (Incoming Webhook) : **Configurer**
3. Nommer la connexion
4. Copier l'URL. Vous aurez besoin de cette URL lorsque vous accéderez au service à partir duquel vous souhaitez envoyer des données à votre groupe.
⚠️ _Cette url ne sera plus visible une fois cette configuration terminée_ ⚠️ 
5. Valider : Une notification arrivera sur le canal concerné.


## 2. Dans ELK
| Action | Description |
1. Management
2. Rules and Connectors
3. Connectors
4. Create Connector 
5. Selectionner le connector Teams
6. Connector Name 
7. Webhook url <br>⚠️ _Cette url ne sera plus visible une fois cette configuration terminée_ ⚠️|
Tester le connecteur:
8. Cliquer sur le connecteur à tester
9. Test
10. Inscrire le message
11. Run the test
12. Save & Close
Le connecteur Teams nouvellement créé apparaît|
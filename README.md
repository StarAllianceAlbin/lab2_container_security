I den här labben jobbade jag med att hitta och fixa säkerhetsproblem i Docker-containrar, samt testa policies i Kubernetes med Gatekeeper.

Jag började med att skapa en enkel Flask-app och bygga en Docker image som medvetet var osäker.
Den använde:
Python 3.8
Flask 1.0.0
Problem med denna:
gamla versioner (kan innehålla vulnerabilities)
körs som root
större image än nödvändigt

Jag byggde imagen och körde en scan med Trivy. Resultatet sparades i scan-before.txt.
Sen gjorde jag en säkrare version av containern.

Jag ändrade:
uppgraderade till Python 3.12-slim
uppdaterade Flask till 3.0.0
skapade en non-root user
la till healthcheck
gjorde imagen mindre

Efter det körde jag Trivy igen och sparade resultatet i scan-after.txt.
Skillnad
Den nya imagen hade:
färre vulnerabilities
mindre storlek
bättre säkerhet generellt

Jag skapade också en SBOM med Trivy (sbom.json).
Den visar alla dependencies i containern, vilket är bra för att kunna se 
vad som faktiskt finns med och om något är osäkert.

I sista delen använde jag Gatekeeper för att testa policies.
Jag deployade en policy som kräver att alla Pods måste ha en label:
https://imgur.com/a/cy2Ry8Q
Båda av dem bilderna är i imgur länken ovan.

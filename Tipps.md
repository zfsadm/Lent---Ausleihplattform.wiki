Hinweis zum Build der Applikation:
In VS2017 müssen nach dem Clonen des Repos. die Datenbankkontexte von lentContext und AuthContext in Datenbanken umgewandelt werden. Weil 2 Kontexte existieren, muss der **jeweilige Kontext explizit** angegeben werden.


PM> add-Migration AddedAuth -Context "lentContext"
PM> update-Database -Context "lentContext"
PM> add-Migration AddedAuth -Context "AuthContext"
PM> update-Database -Context "AuthContext"

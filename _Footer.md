USE TP9;

CREATE TABLE IF NOT EXISTS Devis (
    ID_Devis INT AUTO_INCREMENT PRIMARY KEY,
    ID_Client INT,
    Date_Devis DATE,
    Montant_Total DECIMAL(10, 2),
    Statut_Devis VARCHAR(20),
    FOREIGN KEY (ID_Client) REFERENCES Clients(client_id)
);

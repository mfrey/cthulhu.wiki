The ``evaluation`` script in the repository allows to create ``Packet Recption Rate vs. Beacon Offset`` plots. The behavior of the script is controlled via an JSON file. The repository also contains an example JSON file:
```json
{
    "directory" : "/home/michael//Castalia/Simulations/802154_interference/results/",
    "plot" : {
        "title" : "Packet Reception Rate vs. Beacon Offset (Scenario: GTS/GTS)",
        "xlabel" : "Beacon Offset",
        "ylabel" : "Packet Reception Rate",
        "file" : "csma-csma.pdf",
        "std" : true,
        "file" : "gts-gts.pdf"
    },
    "network-properties" : {
        "0" : "gts",
        "1" : "gts"
    }
}
```
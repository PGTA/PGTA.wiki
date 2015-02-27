Proposed format for track definitions FBS:

    file_identifier "PGTA";
    namespace PGTASchema;

    table UUID
    {
        uuid:[byte];
    }

    table Sample
    {
        name:string;
        defaultFile:string;
        startTime:long = 0;
        frequency:long;
        probability:float;
        volumeMultiplier:float = 1;
        group:UUID;
    }

    table Group
    {
        groupName:string;
        uuid:UUID;
    }

    table Restriction
    {
        group1:UUID;
        group2:UUID;
    }

    table Track
    {
        samples:[Sample];
        groups:[Group];
        restrictions:[Restriction];
    }

    root_type Track;

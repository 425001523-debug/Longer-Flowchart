flowchart TD
    Start([Start: main]) --> Init["Initialize Data Structures: PriorityQueue, ActiveList, UndoStack, Binary Tree & 3x3 Grid"]

    Init --> Menu["Display Menu (1-8) and Read User Choice"]
    Menu --> Switch{Action Type?}

    Switch -->|"1. Ingest Order"| Ingest["Validate ID and Apply 20% PWD/Senior Discount"]
    Ingest --> Enqueue["Enqueue Order into PriorityQueue (Urgency + FIFO)"]
    Enqueue --> Menu

    Switch -->|"2. Process Order"| Process["Dequeue Highest Priority Order"]
    Process --> Active["Add Order to ActiveList"]
    Active --> Grid["Update 3x3 Grid"]
    Grid --> UndoPush["Push Action to UndoStack"]
    UndoPush --> Menu

    Switch -->|"3. Undo"| Undo["Reverse Last Action Using UndoStack"]
    Undo --> Menu

    Switch -->|"4. Merge Sort"| Sort["Sort Order Records Using Merge Sort"]
    Sort --> Menu

    Switch -->|"4. Binary Search"| Search["Find Specific Order Using Binary Search"]
    Search --> Menu

    Switch -->|"5. Binary Tree"| Tree["Perform Inorder Traversal"]
    Tree --> Preorder["Perform Preorder Traversal"]
    Preorder --> Postorder["Perform Postorder Traversal"]
    Postorder --> Menu

    Switch -->|"6. Exit"| Exit["Exit Program"]
    Exit --> Dashboard["Print Executive Dashboard"]
    Dashboard --> Export["Export SQL: hay_cafe_export.sql"]
    Export --> Cleanup["Free All Dynamic Memory and Verify g_allocs == 0"]
    Cleanup --> EndNode([End Program])

    Switch -->|"7. Display PriorityQueue"| Queue["Display PriorityQueue"]
    Queue --> Menu

    Switch -->|"7. Display ActiveList"| DisplayActive["Display ActiveList"]
    DisplayActive --> Menu

    Switch -->|"8. Remove Completed Order"| Remove["Remove Completed Order from ActiveList"]
    Remove --> Menu

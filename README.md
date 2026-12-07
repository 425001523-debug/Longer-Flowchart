# HAY Cafe POS & Ordering System Flowchart

```mermaid
flowchart TD
    Start(["Start main()"]) --> Init["new PriorityQueue, ActiveList, UndoStack<br/>root = buildTree()<br/>grid[3][3] = {0}"]
    Init --> Menu{"Choose 1–8<br/>(or g_eof -> 6)"}

    Menu -->|1: ingest| C1["Check ID unique in Queue & ActiveList<br/>Set custType, priority (0/1/2), items, payMethod<br/>computeTotals() & seq = ++g_seq -> q.push(r)"]
    Menu -->|2: processNext| C2["If !q.empty(): read empId<br/>q.pop(r) -> r.employeeId = empId<br/>list.add(r) -> grid[cat][prio]++ -> push ACT_PROCESS"]
    Menu -->|3: undoLast| C3{"Pop UndoStack<br/>(action, r)"}
    Menu -->|4: sortAndSearch| C4["If list.size() > 0: new LNode*[n] arr & tmp<br/>mergeSort() by rec.id (g_cmp, g_moves)<br/>Optional Binary Search -> delete[] arr & tmp"]
    Menu -->|5: showHierarchy| C5["preorder(), inorder(), postorder() on root"]
    Menu -->|7: viewAll| C7["q.display() and list.display()"]
    Menu -->|8: removeActive| C8["list.remove(id, r) -> grid[cat][prio]--<br/>push ACT_REMOVE to UndoStack"]
    Menu -->|6 or g_eof| C6["dashboard() + exportSQL()<br/>(writes hay_cafe_export.sql)"]

    C3 -->|ACT_PROCESS| U1["list.remove(r.id) -> grid[cat][prio]--<br/>r.employeeId = 0 -> q.push(r)"]
    C3 -->|ACT_REMOVE| U2["list.add(r) -> grid[cat][prio]++"]

    C1 --> Menu
    C2 --> Menu
    U1 --> Menu
    U2 --> Menu
    C4 --> Menu
    C5 --> Menu
    C7 --> Menu
    C8 --> Menu

    C6 --> Cleanup["delete queue, active, undo<br/>destroyTree(root) [post-order]"]
    Cleanup --> Leak{"g_allocs == 0?"}
    Leak -->|Yes| ExitOK(["Exit 0: Zero leaks"])
    Leak -->|No| ExitErr(["Exit 0: Leak warning"])
```

### Priority & Discount Reference (from `ingest` & `computeTotals`)
* **Level 2 (`PWD`):** Priority lane + **20% discount** (`DISCOUNT_FOR[2] = true`)
* **Level 1 (`Senior Citizen`):** Priority lane + **20% discount** (`DISCOUNT_FOR[1] = true`)
* **Level 1 (`Pregnant`):** Priority lane + **0% discount** (`DISCOUNT_FOR[3] = false`)
* **Level 0 (`Regular`):** Standard lane + **0% discount** (`DISCOUNT_FOR[0] = false`)
* **Same Priority Tie-Break:** Smaller `seq` (`++g_seq`) is served first (FIFO)

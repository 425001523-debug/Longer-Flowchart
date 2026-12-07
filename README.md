flowchart TD
    Start([sortAndSearch ActiveList]) --> Empty{"list.size() == 0?"}
    Empty -->|Yes| NoRec([Print no active records & return])
    Empty -->|No| Alloc["Allocate dynamic pointer arrays:<br/>LNode** arr and LNode** tmp of size n<br/>g_allocs += 2"]

    Alloc --> Copy["Copy doubly linked list node pointers<br/>into arr[0..n-1]"]
    Copy --> Sort["Run mergeSort(arr, tmp, 0, n-1)<br/>Sort by rec.id ascending<br/>Track g_cmp and g_moves"]
    Sort --> PrintSorted["Print sorted orders +<br/>comparisons and moves counters"]

    PrintSorted --> Prompt["Prompt target Order ID<br/>0 = skip"]
    Prompt --> CheckTarget{"target != 0<br/>and !g_eof?"}

    CheckTarget -->|No| FreeMem["delete[] arr and delete[] tmp<br/>g_allocs -= 2"]
    CheckTarget -->|Yes| InitBS["lo = 0, hi = n - 1, steps = 0, found = -1"]

    InitBS --> LoopCond{"lo <= hi?"}
    LoopCond -->|Yes| Mid["steps++<br/>mid = lo + (hi - lo) / 2"]
    Mid --> Match{"arr[mid]->rec.id == target?"}
    Match -->|Yes| SetFound["found = mid -> break"]
    Match -->|No| Less{"arr[mid]->rec.id < target?"}
    Less -->|Yes| MoveLo["lo = mid + 1"]
    Less -->|No| MoveHi["hi = mid - 1"]
    MoveLo --> LoopCond
    MoveHi --> LoopCond

    SetFound --> Report
    LoopCond -->|No| Report{"found >= 0?"}
    Report -->|Yes| FoundOut["Print index, steps, record,<br/>employeeId, and payMethod"]
    Report -->|No| NotFoundOut["Print NOT FOUND and steps"]

    FoundOut --> FreeMem
    NotFoundOut --> FreeMem
    FreeMem --> End([Return to menu])

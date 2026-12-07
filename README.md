void printFlowchart() {
    cout << "\n================ HAY CAFE POS FLOWCHART ================\n"
         << "  [Start main()] --> new Queue, ActiveList, UndoStack;\n"
         << "                    buildTree(); grid[3][3] = {0}\n"
         << "         |\n"
         << "         v\n"
         << "  <Choice 1..8 or EOF>\n"
         << "    |-- 1 (ingest) -------> check unique ID -> set prio & discount -> push Queue\n"
         << "    |-- 2 (processNext) --> pop Queue -> ActiveList + grid++ -> push ACT_PROCESS\n"
         << "    |-- 3 (undoLast) ----> pop UndoStack -> revert Queue/ActiveList/grid\n"
         << "    |-- 4 (sortAndSearch)-> copy ptrs -> mergeSort -> binary search -> delete[]\n"
         << "    |-- 5 (showHierarchy)-> Pre-order / In-order / Post-order tree print\n"
         << "    |-- 7 (viewAll) ------> display Queue & ActiveList\n"
         << "    |-- 8 (removeActive) -> remove ActiveList -> grid-- -> push ACT_REMOVE\n"
         << "    +-- 6 / EOF ----------> dashboard() -> exportSQL() -> cleanup -> g_allocs==0?\n"
         << "========================================================\n";
}

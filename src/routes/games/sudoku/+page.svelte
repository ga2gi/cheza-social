
<script>
  import { onMount } from 'svelte';
  import { page } from '$app/state';
  import { supabase } from '$lib/supabaseClient.js';

  const SIZE = 9;
  const BOX = 3;

  let venueCode = page.url.searchParams.get('venue') || '';

  let board = [];
  let solution = [];
  let initialBoard = [];
  let notes = {};

  let selectedCell = null;
  let selectedNumber = null;

  let difficulty = 'Easy';
  let gameStarted = false;
  let gameWon = false;
  let showNewGameModal = false;
  let notesMode = false;

  let mistakes = 0;
  let hints = 3;
  let seconds = 0;

  let timer;

  const difficulties = {
    Easy: 40,
    Medium: 32,
    Hard: 27
  };

  $: formattedTime = formatTime(seconds);
  $: filledCells = board.flat().filter(value => value !== 0).length;
  $: progress = Math.round((filledCells / 81) * 100);

  $: selectedValue = selectedCell
    ? board[selectedCell.row][selectedCell.col]
    : 0;

  $: numberCounts = Array.from({ length: 10 }, (_, number) => {
    if (number === 0) return 0;

    return board.flat().filter(value => value === number).length;
  });

  function formatTime(value) {
    const minutes = Math.floor(value / 60);
    const remainingSeconds = value % 60;

    return `${String(minutes).padStart(2, '0')}:${String(remainingSeconds).padStart(2, '0')}`;
  }

  function shuffle(array) {
    const result = [...array];

    for (let i = result.length - 1; i > 0; i--) {
      const j = Math.floor(Math.random() * (i + 1));
      [result[i], result[j]] = [result[j], result[i]];
    }

    return result;
  }

  function isValid(grid, row, col, number) {
    for (let i = 0; i < SIZE; i++) {
      if (grid[row][i] === number) return false;
      if (grid[i][col] === number) return false;
    }

    const startRow = Math.floor(row / BOX) * BOX;
    const startCol = Math.floor(col / BOX) * BOX;

    for (let r = startRow; r < startRow + BOX; r++) {
      for (let c = startCol; c < startCol + BOX; c++) {
        if (grid[r][c] === number) return false;
      }
    }

    return true;
  }

  function findEmptyCell(grid) {
    for (let row = 0; row < SIZE; row++) {
      for (let col = 0; col < SIZE; col++) {
        if (grid[row][col] === 0) {
          return { row, col };
        }
      }
    }

    return null;
  }

  function fillGrid(grid) {
    const empty = findEmptyCell(grid);

    if (!empty) return true;

    const { row, col } = empty;

    for (const number of shuffle([1, 2, 3, 4, 5, 6, 7, 8, 9])) {
      if (isValid(grid, row, col, number)) {
        grid[row][col] = number;

        if (fillGrid(grid)) return true;

        grid[row][col] = 0;
      }
    }

    return false;
  }

  function countSolutions(grid, limit = 2) {
    let bestCell = null;
    let bestCandidates = null;

    for (let row = 0; row < SIZE; row++) {
      for (let col = 0; col < SIZE; col++) {
        if (grid[row][col] !== 0) continue;

        const candidates = [];

        for (let number = 1; number <= 9; number++) {
          if (isValid(grid, row, col, number)) {
            candidates.push(number);
          }
        }

        if (candidates.length === 0) return 0;

        if (!bestCandidates || candidates.length < bestCandidates.length) {
          bestCell = { row, col };
          bestCandidates = candidates;
        }

        if (bestCandidates.length === 1) break;
      }

      if (bestCandidates?.length === 1) break;
    }

    if (!bestCell) return 1;

    let total = 0;

    for (const number of bestCandidates) {
      const { row, col } = bestCell;

      grid[row][col] = number;
      total += countSolutions(grid, limit);
      grid[row][col] = 0;

      if (total >= limit) return total;
    }

    return total;
  }

  function generatePuzzle(level) {
    const completed = Array.from(
      { length: SIZE },
      () => Array(SIZE).fill(0)
    );

    fillGrid(completed);

    const puzzle = completed.map(row => [...row]);
    const cells = shuffle(
      Array.from({ length: 81 }, (_, index) => index)
    );

    const targetClues = difficulties[level];

    let clues = 81;

    for (const index of cells) {
      if (clues <= targetClues) break;

      const row = Math.floor(index / SIZE);
      const col = index % SIZE;
      const original = puzzle[row][col];

      puzzle[row][col] = 0;

      const testGrid = puzzle.map(row => [...row]);

      if (countSolutions(testGrid) !== 1) {
        puzzle[row][col] = original;
      } else {
        clues--;
      }
    }

    return {
      puzzle,
      solution: completed
    };
  }

  async function recordSudokuStart() {
    if (!venueCode) return;

    const { error } = await supabase.rpc('cs_record_game_start', {
      p_venue_code: venueCode,
      p_game_name: 'Sudoku'
    });

    if (error) {
      console.error('Could not record Sudoku game start:', error);
    }
  }

  function startNewGame(level = difficulty) {
    clearInterval(timer);

    difficulty = level;

    const generated = generatePuzzle(level);

    board = generated.puzzle.map(row => [...row]);
    initialBoard = generated.puzzle.map(row => [...row]);
    solution = generated.solution.map(row => [...row]);

    notes = {};
    selectedCell = null;
    selectedNumber = null;

    mistakes = 0;
    hints = 3;
    seconds = 0;

    gameStarted = true;
    gameWon = false;
    showNewGameModal = false;
    notesMode = false;

    recordSudokuStart();

    timer = setInterval(() => {
      if (gameStarted && !gameWon) {
        seconds++;
      }
    }, 1000);
  }

  function isFixed(row, col) {
    return initialBoard[row]?.[col] !== 0;
  }

  function selectCell(row, col) {
    selectedCell = { row, col };

    const value = board[row][col];
    selectedNumber = value || null;
  }

  function removeNotes(row, col, number) {
    const key = `${row}-${col}`;

    if (!notes[key]) return;

    const updated = { ...notes };
    updated[key] = updated[key].filter(value => value !== number);

    if (updated[key].length === 0) {
      delete updated[key];
    }

    notes = updated;
  }

  function addNote(row, col, number) {
    const key = `${row}-${col}`;
    const current = notes[key] || [];

    const updated = { ...notes };

    if (current.includes(number)) {
      updated[key] = current.filter(value => value !== number);
    } else {
      updated[key] = [...current, number].sort((a, b) => a - b);
    }

    notes = updated;
  }

  function enterNumber(number) {
    if (!gameStarted || gameWon || !selectedCell) return;

    const { row, col } = selectedCell;

    if (isFixed(row, col)) return;

    if (notesMode) {
      addNote(row, col, number);
      return;
    }

    if (solution[row][col] !== number) {
      mistakes++;
      return;
    }

    const updated = board.map(row => [...row]);
    updated[row][col] = number;
    board = updated;

    removeNotes(row, col, number);

    const key = `${row}-${col}`;
    const updatedNotes = { ...notes };
    delete updatedNotes[key];
    notes = updatedNotes;

    selectedNumber = number;

    checkWin();
  }

  function eraseCell() {
    if (!selectedCell || gameWon) return;

    const { row, col } = selectedCell;

    if (isFixed(row, col)) return;

    const updated = board.map(row => [...row]);
    updated[row][col] = 0;
    board = updated;

    const key = `${row}-${col}`;
    const updatedNotes = { ...notes };
    delete updatedNotes[key];
    notes = updatedNotes;

    selectedNumber = null;
  }

  function useHint() {
    if (!selectedCell || hints <= 0 || gameWon) return;

    const { row, col } = selectedCell;

    if (isFixed(row, col)) return;
    if (board[row][col] !== 0) return;

    const updated = board.map(row => [...row]);
    updated[row][col] = solution[row][col];
    board = updated;

    const key = `${row}-${col}`;
    const updatedNotes = { ...notes };
    delete updatedNotes[key];
    notes = updatedNotes;

    hints--;
    selectedNumber = solution[row][col];

    checkWin();
  }

  function checkWin() {
    const complete = board.every((row, rowIndex) =>
      row.every((value, colIndex) =>
        value === solution[rowIndex][colIndex]
      )
    );

    if (complete) {
      gameWon = true;
      clearInterval(timer);
    }
  }

  function handleKeydown(event) {
    if (!gameStarted || gameWon || showNewGameModal) return;

    if (event.key >= '1' && event.key <= '9') {
      enterNumber(Number(event.key));
      return;
    }

    if (event.key === 'Backspace' || event.key === 'Delete') {
      eraseCell();
      return;
    }

    if (!selectedCell) {
      if (event.key.startsWith('Arrow')) {
        event.preventDefault();
        selectCell(0, 0);
      }
      return;
    }

    const { row, col } = selectedCell;
    let nextRow = row;
    let nextCol = col;

    if (event.key === 'ArrowUp') nextRow--;
    if (event.key === 'ArrowDown') nextRow++;
    if (event.key === 'ArrowLeft') nextCol--;
    if (event.key === 'ArrowRight') nextCol++;

    if (nextRow !== row || nextCol !== col) {
      event.preventDefault();

      nextRow = Math.max(0, Math.min(8, nextRow));
      nextCol = Math.max(0, Math.min(8, nextCol));

      selectCell(nextRow, nextCol);
    }
  }

  function isRelated(row, col) {
    if (!selectedCell) return false;

    return (
      selectedCell.row === row ||
      selectedCell.col === col ||
      (
        Math.floor(selectedCell.row / 3) === Math.floor(row / 3) &&
        Math.floor(selectedCell.col / 3) === Math.floor(col / 3)
      )
    );
  }

  function isSameNumber(value) {
    return selectedNumber !== null && value === selectedNumber;
  }

  onMount(() => {
    startNewGame('Easy');

    return () => {
      clearInterval(timer);
    };
  });
</script>

<svelte:head>
  <title>Sudoku | Cheza Social</title>
  <meta
    name="description"
    content="Challenge yourself with Sudoku on Cheza Social."
  />
</svelte:head>

<svelte:window onkeydown={handleKeydown} />

<div class="game-page">
  <div class="game-container">
    <header class="game-header">
      <a href="/" class="back-link">← Back to games</a>

      <div class="eyebrow">CHEZA SOCIAL · PUZZLE GAME</div>
      <h1>Sudoku<span>.</span></h1>
      <p>Take a moment. Find your focus. Fill the grid.</p>
    </header>

    <div class="game-toolbar">
      <div class="difficulty-selector">
        {#each Object.keys(difficulties) as level}
          <button
            class:active={difficulty === level}
            onclick={() => startNewGame(level)}
          >
            {level}
          </button>
        {/each}
      </div>

      <button
        class="new-game-button"
        onclick={() => (showNewGameModal = true)}
      >
        + New game
      </button>
    </div>

    <div class="stats">
      <div class="stat">
        <span class="stat-label">TIME</span>
        <strong>{formattedTime}</strong>
      </div>

      <div class="stat">
        <span class="stat-label">MISTAKES</span>
        <strong>{mistakes}</strong>
      </div>

      <div class="stat">
        <span class="stat-label">HINTS</span>
        <strong>{hints}</strong>
      </div>

      <div class="stat">
        <span class="stat-label">PROGRESS</span>
        <strong>{progress}%</strong>
      </div>
    </div>

    <div class="progress-track">
      <div class="progress-fill" style={`width: ${progress}%`}></div>
    </div>

    <div class="game-layout">
      <section class="board-section">
        <div class="board">
          {#each board as row, rowIndex}
            {#each row as value, colIndex}
              <button
                class="cell"
                class:fixed={isFixed(rowIndex, colIndex)}
                class:selected={
                  selectedCell?.row === rowIndex &&
                  selectedCell?.col === colIndex
                }
                class:related={isRelated(rowIndex, colIndex)}
                class:same-number={isSameNumber(value) && value !== 0}
                class:box-right={(colIndex + 1) % 3 === 0 && colIndex !== 8}
                class:box-bottom={(rowIndex + 1) % 3 === 0 && rowIndex !== 8}
                onclick={() => selectCell(rowIndex, colIndex)}
              >
                {#if value !== 0}
                  {value}
                {:else if notes[`${rowIndex}-${colIndex}`]?.length}
                  <span class="notes">
                    {#each notes[`${rowIndex}-${colIndex}`] as note}
                      <span>{note}</span>
                    {/each}
                  </span>
                {/if}
              </button>
            {/each}
          {/each}
        </div>

        {#if gameWon}
          <div class="win-message">
            <div class="win-icon">✦</div>
            <h2>Puzzle complete!</h2>
            <p>You solved it in {formattedTime}.</p>
            <button onclick={() => startNewGame(difficulty)}>
              Play again
            </button>
          </div>
        {/if}
      </section>

      <aside class="controls">
        <div class="controls-heading">
          <span class="eyebrow">YOUR MOVE</span>
          <h2>Choose a number</h2>
        </div>

        <div class="number-pad">
          {#each [1, 2, 3, 4, 5, 6, 7, 8, 9] as number}
            <button
              class:chosen={selectedNumber === number}
              class:completed={numberCounts[number] === 9}
              disabled={numberCounts[number] === 9 || gameWon}
              onclick={() => enterNumber(number)}
            >
              {number}
            </button>
          {/each}
        </div>

        <div class="control-actions">
          <button
            class:active={notesMode}
            onclick={() => (notesMode = !notesMode)}
          >
            <span>✎</span>
            Notes {notesMode ? 'On' : 'Off'}
          </button>

          <button onclick={eraseCell}>
            <span>⌫</span>
            Erase
          </button>

          <button onclick={useHint} disabled={hints <= 0 || gameWon}>
            <span>✦</span>
            Hint ({hints})
          </button>
        </div>

        <div class="game-tip">
          <span class="tip-icon">✧</span>
          <div>
            <strong>Quick tip</strong>
            <p>
              Each row, column and 3 × 3 box must contain the numbers 1–9
              without repetition.
            </p>
          </div>
        </div>
      </aside>
    </div>

    <footer class="game-footer">
      <span>SCAN. CHOOSE. PLAY.</span>
      <span>CHEZA SOCIAL</span>
    </footer>
  </div>
</div>

{#if showNewGameModal}
  <div class="modal-backdrop" role="presentation" onclick={(event) => {
    if (event.target === event.currentTarget) {
      showNewGameModal = false;
    }
  }}>
    <div class="modal" role="dialog" aria-modal="true" aria-labelledby="modal-title">
      <button
        class="modal-close"
        aria-label="Close"
        onclick={() => (showNewGameModal = false)}
      >
        ×
      </button>

      <span class="eyebrow">A FRESH CHALLENGE</span>
      <h2 id="modal-title">Start a new game?</h2>
      <p>Your current puzzle progress will be lost.</p>

      <div class="modal-difficulties">
        {#each Object.keys(difficulties) as level}
          <button
            class:active={difficulty === level}
            onclick={() => startNewGame(level)}
          >
            {level}
          </button>
        {/each}
      </div>

      <button
        class="confirm-button"
        onclick={() => startNewGame(difficulty)}
      >
        Start new puzzle
      </button>

      <button
        class="cancel-button"
        onclick={() => (showNewGameModal = false)}
      >
        Keep playing
      </button>
    </div>
  </div>
{/if}

<style>
  :global(body) {
    margin: 0;
    background: #f7f5f0;
  }

  .game-page {
    min-height: 100vh;
    padding: 48px 20px 60px;
    color: #252820;
    background: #f7f5f0;
    font-family: 'DM Sans', sans-serif;
  }

  .game-container {
    width: min(100%, 1000px);
    margin: 0 auto;
  }

  .game-header {
    text-align: center;
    margin-bottom: 36px;
  }

  .back-link {
    display: inline-block;
    margin-bottom: 34px;
    color: #737b5a;
    text-decoration: none;
    font-size: 13px;
  }

  .eyebrow {
    display: block;
    color: #737b5a;
    font-size: 10px;
    font-weight: 700;
    letter-spacing: 2px;
  }

  h1 {
    margin: 10px 0;
    font-family: 'DM Serif Display', Georgia, serif;
    font-size: clamp(44px, 8vw, 68px);
    font-weight: 400;
    line-height: 1;
  }

  h1 span {
    color: #b96d4e;
  }

  .game-header p {
    color: #77786f;
    font-size: 14px;
  }

  .game-toolbar {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 12px;
    margin-bottom: 22px;
  }

  .difficulty-selector {
    display: flex;
    gap: 5px;
    padding: 5px;
    background: #edeae2;
    border-radius: 8px;
  }

  .difficulty-selector button,
  .modal-difficulties button {
    border: 0;
    border-radius: 6px;
    padding: 9px 15px;
    color: #77786f;
    background: transparent;
    cursor: pointer;
    font-size: 12px;
  }

  .difficulty-selector button.active,
  .modal-difficulties button.active {
    color: #fff;
    background: #737b5a;
  }

  .new-game-button {
    border: 1px solid #737b5a;
    border-radius: 6px;
    padding: 11px 16px;
    color: #737b5a;
    background: transparent;
    cursor: pointer;
    font-size: 12px;
  }

  .stats {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 10px;
    margin-bottom: 14px;
  }

  .stat {
    padding: 14px;
    background: #edeae2;
    border-radius: 8px;
  }

  .stat-label {
    display: block;
    margin-bottom: 6px;
    color: #88877d;
    font-size: 9px;
    letter-spacing: 1.4px;
  }

  .stat strong {
    font-size: 19px;
    font-weight: 600;
    font-variant-numeric: tabular-nums;
  }

  .progress-track {
    height: 4px;
    margin-bottom: 30px;
    overflow: hidden;
    background: #e6e2d8;
    border-radius: 5px;
  }

  .progress-fill {
    height: 100%;
    background: #737b5a;
    transition: width 0.2s ease;
  }

  .game-layout {
    display: grid;
    grid-template-columns: minmax(0, 1.4fr) minmax(240px, 0.8fr);
    gap: 30px;
    align-items: start;
  }

  .board {
    display: grid;
    grid-template-columns: repeat(9, 1fr);
    width: 100%;
    aspect-ratio: 1;
    overflow: hidden;
    border: 2px solid #252820;
    border-radius: 4px;
    background: #fff;
  }

  .cell {
    display: flex;
    align-items: center;
    justify-content: center;
    min-width: 0;
    padding: 0;
    border: 0;
    border-right: 1px solid #dddcd5;
    border-bottom: 1px solid #dddcd5;
    color: #737b5a;
    background: #fff;
    cursor: pointer;
    font-size: clamp(14px, 2.8vw, 25px);
    font-weight: 500;
    position: relative;
  }

  .cell.fixed {
    color: #252820;
    font-weight: 700;
  }

  .cell.related {
    background: #f0f0e9;
  }

  .cell.same-number {
    background: #e2e6d8;
    color: #252820;
    font-weight: 700;
  }

  .cell.selected {
    background: #dce2ce;
    outline: 2px solid #737b5a;
    outline-offset: -2px;
    z-index: 1;
  }

  .cell.box-right {
    border-right: 2px solid #252820;
  }

  .cell.box-bottom {
    border-bottom: 2px solid #252820;
  }

  .notes {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    width: 100%;
    height: 100%;
    padding: 2px;
    color: #737b5a;
    font-size: clamp(7px, 1.1vw, 10px);
    line-height: 1;
  }

  .notes span {
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .controls {
    padding: 22px;
    border: 1px solid #e7e4db;
    border-radius: 10px;
    background: #fff;
  }

  .controls-heading h2 {
    margin: 8px 0 20px;
    font-family: 'DM Serif Display', Georgia, serif;
    font-size: 25px;
    font-weight: 400;
  }

  .number-pad {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 8px;
  }

  .number-pad button {
    aspect-ratio: 1.2;
    border: 1px solid #e7e4db;
    border-radius: 6px;
    color: #252820;
    background: #f7f5f0;
    cursor: pointer;
    font-family: 'DM Serif Display', Georgia, serif;
    font-size: 25px;
  }

  .number-pad button.chosen {
    border-color: #737b5a;
    color: #fff;
    background: #737b5a;
  }

  .number-pad button.completed {
    opacity: 0.3;
    cursor: not-allowed;
  }

  .control-actions {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 6px;
    margin-top: 20px;
  }

  .control-actions button {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 7px;
    padding: 12px 4px;
    border: 1px solid #e7e4db;
    border-radius: 6px;
    color: #55584d;
    background: #fff;
    cursor: pointer;
    font-size: 10px;
  }

  .control-actions button span {
    font-size: 19px;
  }

  .control-actions button.active {
    border-color: #737b5a;
    color: #737b5a;
    background: #f0f0e9;
  }

  .control-actions button:disabled {
    opacity: 0.4;
    cursor: not-allowed;
  }

  .game-tip {
    display: flex;
    gap: 12px;
    margin-top: 22px;
    padding: 14px;
    border-radius: 7px;
    background: #f7f5f0;
  }

  .tip-icon {
    color: #b96d4e;
    font-size: 21px;
  }

  .game-tip strong {
    font-size: 11px;
  }

  .game-tip p {
    margin: 5px 0 0;
    color: #77786f;
    font-size: 11px;
    line-height: 1.6;
  }

  .win-message {
    margin-top: 18px;
    padding: 25px;
    text-align: center;
    border-radius: 8px;
    background: #e8ecdf;
  }

  .win-icon {
    color: #737b5a;
    font-size: 30px;
  }

  .win-message h2 {
    margin: 8px 0;
    font-family: 'DM Serif Display', Georgia, serif;
    font-size: 25px;
    font-weight: 400;
  }

  .win-message p {
    color: #77786f;
    font-size: 13px;
  }

  .win-message button,
  .confirm-button {
    width: 100%;
    margin-top: 12px;
    padding: 13px;
    border: 0;
    border-radius: 6px;
    color: #fff;
    background: #737b5a;
    cursor: pointer;
    font-size: 12px;
  }

  .game-footer {
    display: flex;
    justify-content: space-between;
    margin-top: 45px;
    padding-top: 18px;
    border-top: 1px solid #e7e4db;
    color: #88877d;
    font-size: 9px;
    letter-spacing: 1.5px;
  }

  .modal-backdrop {
    position: fixed;
    inset: 0;
    z-index: 10;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 20px;
    background: rgb(37 40 32 / 55%);
  }

  .modal {
    position: relative;
    width: min(100%, 380px);
    padding: 32px;
    border-radius: 10px;
    background: #f7f5f0;
  }

  .modal-close {
    position: absolute;
    top: 12px;
    right: 16px;
    border: 0;
    color: #77786f;
    background: transparent;
    cursor: pointer;
    font-size: 25px;
  }

  .modal h2 {
    margin: 12px 0 8px;
    font-family: 'DM Serif Display', Georgia, serif;
    font-size: 30px;
    font-weight: 400;
  }

  .modal p {
    color: #77786f;
    font-size: 13px;
    line-height: 1.6;
  }

  .modal-difficulties {
    display: flex;
    gap: 5px;
    margin: 20px 0;
    padding: 5px;
    border-radius: 7px;
    background: #edeae2;
  }

  .modal-difficulties button {
    flex: 1;
    padding: 10px 5px;
  }

  .cancel-button {
    width: 100%;
    margin-top: 10px;
    padding: 12px;
    border: 1px solid #dddcd5;
    border-radius: 6px;
    color: #55584d;
    background: transparent;
    cursor: pointer;
    font-size: 12px;
  }

  @media (max-width: 700px) {
    .game-page {
      padding: 25px 14px 40px;
    }

    .game-layout {
      grid-template-columns: 1fr;
      gap: 20px;
    }

    .controls {
      padding: 18px;
    }

    .stats {
      gap: 6px;
    }

    .stat {
      padding: 10px;
    }

    .stat strong {
      font-size: 16px;
    }

    .game-toolbar {
      align-items: stretch;
      flex-direction: column;
    }

    .difficulty-selector {
      justify-content: center;
    }

    .new-game-button {
      width: 100%;
    }

    .board {
      max-width: 520px;
      margin: 0 auto;
    }
  }
</style>

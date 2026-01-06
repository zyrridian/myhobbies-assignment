<script>
  let audioContext = $state(null);
  let currentNote = $state(null);
  let visualizerActive = $state(false);
  let selectedInstrument = $state(0);
  let bpm = $state(120);
  let isPlaying = $state(false);
  let currentStep = $state(-1);
  let playingTrack = $state(null);
  let activeComposition = $state(null); // Track the composition object being played
  let compositionInstrument = $state(0); // Track instrument for composition
  
  // 8 steps x 8 notes grid for sequencer
  let grid = $state(Array(8).fill(null).map(() => Array(8).fill(false)));
  
  const notes = [
    { name: 'C5', freq: 523.25 },
    { name: 'B4', freq: 493.88 },
    { name: 'A4', freq: 440.00 },
    { name: 'G4', freq: 392.00 },
    { name: 'F4', freq: 349.23 },
    { name: 'E4', freq: 329.63 },
    { name: 'D4', freq: 293.66 },
    { name: 'C4', freq: 261.63 }
  ];
  
  const instruments = [
    { name: 'Piano', icon: '♪', type: 'triangle' },
    { name: 'Guitar', icon: '♫', type: 'sawtooth' },
    { name: 'Bass', icon: '♬', type: 'square' },
    { name: 'Synth', icon: '♩', type: 'sine' }
  ];
  
  const myCompositions = [
    {
      name: 'Game Menu Theme',
      instrument: 0,
      bpm: 100,
      pattern: [
        [true, false, false, false, true, false, false, false],
        [false, false, true, false, false, false, false, false],
        [false, false, false, false, false, true, false, false],
        [false, false, false, true, false, false, false, false],
        [true, false, false, false, false, false, true, false],
        [false, false, false, false, false, false, false, false],
        [false, false, false, false, false, false, false, false],
        [false, false, false, false, false, false, false, false]
      ]
    },
    {
      name: 'Battle Music',
      instrument: 1,
      bpm: 140,
      pattern: [
        [false, false, false, false, false, false, false, false],
        [true, false, false, true, false, false, true, false],
        [false, false, false, false, false, false, false, false],
        [false, true, false, false, true, false, false, false],
        [true, false, true, false, true, false, true, false],
        [false, false, false, false, false, false, false, false],
        [false, false, false, false, false, false, false, false],
        [false, false, false, false, false, false, false, false]
      ]
    },
    {
      name: 'Ambient Loop',
      instrument: 3,
      bpm: 80,
      pattern: [
        [true, false, false, false, false, false, false, false],
        [false, false, false, false, false, false, false, false],
        [false, false, true, false, false, false, false, false],
        [false, false, false, false, false, false, false, false],
        [false, false, false, false, true, false, false, false],
        [false, false, false, false, false, false, false, false],
        [false, false, false, false, false, false, true, false],
        [false, false, false, false, false, false, false, false]
      ]
    }
  ];
  
  function initAudioContext() {
    if (!audioContext) {
      const AudioContext = window.AudioContext || window['webkitAudioContext'];
      audioContext = new AudioContext();
    }
  }
  
  function playNote(freq, duration = 150, instrumentType = 'sine') {
    initAudioContext();
    
    const oscillator = audioContext.createOscillator();
    const gainNode = audioContext.createGain();
    
    oscillator.connect(gainNode);
    gainNode.connect(audioContext.destination);
    
    oscillator.frequency.value = freq;
    oscillator.type = instrumentType;
    
    // ADSR envelope
    const now = audioContext.currentTime;
    gainNode.gain.setValueAtTime(0, now);
    gainNode.gain.linearRampToValueAtTime(0.3, now + 0.01); // Attack
    gainNode.gain.linearRampToValueAtTime(0.2, now + 0.05); // Decay
    gainNode.gain.setValueAtTime(0.2, now + duration / 1000 - 0.05); // Sustain
    gainNode.gain.linearRampToValueAtTime(0, now + duration / 1000); // Release
    
    oscillator.start(now);
    oscillator.stop(now + duration / 1000);
    
    visualizerActive = true;
    setTimeout(() => { visualizerActive = false; }, duration);
  }
  
  function toggleCell(step, noteIdx) {
    // If composition is playing, just play sound without toggling
    if (playingTrack) {
      playNote(notes[noteIdx].freq, 150, instruments[compositionInstrument].type);
      return;
    }
    
    // Normal mode: toggle and play
    grid[noteIdx][step] = !grid[noteIdx][step];
    if (grid[noteIdx][step]) {
      playNote(notes[noteIdx].freq, 150, instruments[selectedInstrument].type);
    }
  }
  
  function clearGrid() {
    grid = Array(8).fill(null).map(() => Array(8).fill(false));
  }
  
  function playSequence() {
    // Stop composition if playing
    if (playingTrack) {
      stopAllPlayback();
    }
    
    if (isPlaying) {
      isPlaying = false;
      currentStep = -1;
      return;
    }
    
    isPlaying = true;
    currentStep = 0;
    
    const playStep = () => {
      if (!isPlaying) return;
      
      // Recalculate stepDuration on each step for live BPM changes
      const stepDuration = (60 / bpm) * 1000 / 2; // 16th notes
      
      // Play all active notes in current step
      grid.forEach((row, noteIdx) => {
        if (row[currentStep]) {
          playNote(notes[noteIdx].freq, stepDuration * 0.8, instruments[selectedInstrument].type);
        }
      });
      
      currentStep = (currentStep + 1) % 8;
      
      if (currentStep === 0 && !isPlaying) return;
      setTimeout(playStep, stepDuration);
    };
    
    playStep();
  }
  
  function playComposition(composition) {
    // Stop if same composition is playing
    if (playingTrack === composition.name) {
      stopAllPlayback();
      return;
    }
    
    // Stop any other playback first
    stopAllPlayback();
    
    playingTrack = composition.name;
    activeComposition = composition;
    compositionInstrument = composition.instrument;
    bpm = composition.bpm; // Sync BPM display with composition
    isPlaying = true;
    currentStep = 0;
    
    const playStep = () => {
      if (playingTrack !== composition.name) return;
      
      // Recalculate stepDuration on each step for live BPM changes
      const stepDuration = (60 / bpm) * 1000 / 2;
      
      composition.pattern.forEach((row, noteIdx) => {
        if (row[currentStep]) {
          // Use compositionInstrument which can be changed live
          playNote(notes[noteIdx].freq, stepDuration * 0.8, instruments[compositionInstrument].type);
        }
      });
      
      currentStep = (currentStep + 1) % 8;
      setTimeout(playStep, stepDuration);
    };
    
    playStep();
  }
  
  function stopAllPlayback() {
    isPlaying = false;
    playingTrack = null;
    activeComposition = null;
    currentStep = -1;
  }
</script>

<div class="creative-hub">
  <header class="section-header">
    <div class="pixel-box">
      <h2>[ CREATIVE ARTS ZONE ]</h2>
    </div>
  </header>
  
  <div class="music-studio">
    <div class="studio-header">♫ MUSIC STUDIO ♫</div>
    
    <!-- Visualizer -->
    <div class="visualizer {visualizerActive ? 'active' : ''}">
      <div class="wave"></div>
      <div class="wave"></div>
      <div class="wave"></div>
      <div class="wave"></div>
      <div class="wave"></div>
    </div>
    
    <!-- Instrument Selection -->
    <div class="instrument-selector">
      <span class="selector-label">INSTRUMENT:</span>
      {#each instruments as instrument, idx}
        <button 
          class="instrument-tab {(playingTrack ? compositionInstrument : selectedInstrument) === idx ? 'active' : ''}"
          onclick={() => {
            if (playingTrack) {
              compositionInstrument = idx;
            } else {
              selectedInstrument = idx;
            }
          }}
        >
          {instrument.icon} {instrument.name}
        </button>
      {/each}
    </div>
    
    <!-- Step Sequencer -->
    <div class="sequencer-container">
      <div class="sequencer-header">
        <span class="seq-label">[ STEP SEQUENCER ]</span>
        <div class="controls-inline">
          <label class="bpm-control">
            BPM: <input type="number" bind:value={bpm} min="60" max="200" />
          </label>
          <button class="seq-btn play-stop-btn" onclick={playSequence}>
            {isPlaying && !playingTrack ? '■ STOP' : '▶ PLAY'}
          </button>
          <button class="seq-btn secondary" onclick={clearGrid}>
            ✕ CLEAR
          </button>
        </div>
      </div>
      
      <div class="sequencer-grid">
        <div class="note-labels">
          {#each notes as note}
            <div class="note-label">{note.name}</div>
          {/each}
        </div>
        
        <div class="grid-container">
          {#each grid as row, noteIdx}
            <div class="grid-row">
              {#each row as cell, stepIdx}
                {@const isCompositionNote = activeComposition?.pattern[noteIdx]?.[stepIdx]}
                <button 
                  class="grid-cell 
                    {cell ? 'active' : ''} 
                    {isCompositionNote ? 'comp-note' : ''}
                    {currentStep === stepIdx && isPlaying ? 'playing' : ''}"
                  onclick={() => toggleCell(stepIdx, noteIdx)}
                >
                  {cell ? '■' : (isCompositionNote ? '▪' : '')}
                </button>
              {/each}
            </div>
          {/each}
        </div>
      </div>
    </div>
    
    <!-- My Compositions -->
    <div class="compositions-section">
      <h3>[ MY COMPOSITIONS ]</h3>
      <div class="compositions-list">
        {#each myCompositions as comp}
          <button 
            class="composition-item {playingTrack === comp.name ? 'playing' : ''}"
            onclick={() => playComposition(comp)}
          >
            <div class="comp-play-icon">
              {playingTrack === comp.name ? '■' : '▶'}
            </div>
            <div class="comp-info">
              <div class="comp-name">{comp.name}</div>
              <div class="comp-meta">
                {instruments[comp.instrument].icon} {instruments[comp.instrument].name} • {comp.bpm} BPM
              </div>
            </div>
          </button>
        {/each}
      </div>
    </div>
  </div>
  
  <div class="creative-tools">
    <h3>[ OTHER CREATIVE TOOLS ]</h3>
    <div class="tools-grid">
      <div class="tool-card">
        <div class="tool-pixel">▣</div>
        <div class="tool-name">LORE WRITING</div>
      </div>
      <div class="tool-card">
        <div class="tool-pixel">▦</div>
        <div class="tool-name">CHARACTER DESIGN</div>
      </div>
      <div class="tool-card">
        <div class="tool-pixel">▧</div>
        <div class="tool-name">VIDEO EDITING</div>
      </div>
      <div class="tool-card">
        <div class="tool-pixel">▨</div>
        <div class="tool-name">MULTIMEDIA</div>
      </div>
    </div>
  </div>
</div>

<style>
  .creative-hub {
    color: #e0e0e0;
  }
  
  .section-header {
    text-align: center;
    margin-bottom: 2rem;
  }
  
  .pixel-box {
    display: inline-block;
    background: #000;
    border: 3px solid #fff;
    padding: 1rem 2rem;
    box-shadow: 6px 6px 0 rgba(255,255,255,0.1);
  }
  
  .section-header h2 {
    font-size: 1.8rem;
    margin: 0;
    color: #fff;
    letter-spacing: 0.2em;
    text-shadow: 2px 2px 0 #333;
  }
  
  .music-studio {
    background: #000;
    border: 3px solid #fff;
    padding: 2rem;
    margin-bottom: 2rem;
    box-shadow: 6px 6px 0 rgba(255,255,255,0.1);
  }
  
  .studio-header {
    text-align: center;
    font-size: 1.2rem;
    font-weight: bold;
    letter-spacing: 0.2em;
    margin-bottom: 1.5rem;
    color: #fff;
  }
  
  .visualizer {
    height: 60px;
    display: flex;
    align-items: flex-end;
    justify-content: center;
    gap: 0.5rem;
    margin-bottom: 1.5rem;
    background: repeating-linear-gradient(0deg, #333 0px, #333 2px, transparent 2px, transparent 4px);
    border: 2px solid #666;
    padding: 0.5rem;
  }
  
  .wave {
    width: 8px;
    height: 10px;
    background: #fff;
    transition: height 0.1s ease;
  }
  
  .visualizer.active .wave {
    animation: pixelPulse 0.2s ease-in-out infinite alternate;
  }
  
  .visualizer.active .wave:nth-child(1) { animation-delay: 0s; }
  .visualizer.active .wave:nth-child(2) { animation-delay: 0.04s; }
  .visualizer.active .wave:nth-child(3) { animation-delay: 0.08s; }
  .visualizer.active .wave:nth-child(4) { animation-delay: 0.12s; }
  .visualizer.active .wave:nth-child(5) { animation-delay: 0.16s; }
  
  @keyframes pixelPulse {
    0% { height: 10px; }
    100% { height: 40px; }
  }
  
  .instrument-selector {
    display: flex;
    gap: 0.5rem;
    margin-bottom: 1.5rem;
    flex-wrap: wrap;
    align-items: center;
  }
  
  .selector-label {
    color: #999;
    font-size: 0.85rem;
    letter-spacing: 0.1em;
  }
  
  .instrument-tab {
    background: #000;
    border: 2px solid #666;
    color: #999;
    padding: 0.5rem 1rem;
    cursor: pointer;
    font-size: 0.85rem;
    letter-spacing: 0.05em;
    transition: all 0.1s ease;
    font-family: 'Courier New', monospace;
  }
  
  .instrument-tab.active {
    border-color: #fff;
    color: #fff;
    background: #222;
  }
  
  .instrument-tab:hover {
    border-color: #fff;
  }
  
  .sequencer-container {
    background: #111;
    border: 2px solid #666;
    padding: 1rem;
    margin-bottom: 1.5rem;
  }
  
  .sequencer-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 1rem;
    flex-wrap: wrap;
    gap: 1rem;
  }
  
  .seq-label {
    color: #fff;
    font-weight: bold;
    letter-spacing: 0.15em;
  }
  
  .controls-inline {
    display: flex;
    gap: 0.5rem;
    align-items: center;
    flex-wrap: wrap;
  }
  
  .bpm-control {
    color: #ccc;
    font-size: 0.85rem;
    display: flex;
    align-items: center;
    gap: 0.5rem;
  }
  
  .bpm-control input {
    width: 60px;
    background: #000;
    border: 2px solid #666;
    color: #fff;
    padding: 0.25rem 0.5rem;
    font-family: 'Courier New', monospace;
    font-size: 0.85rem;
  }
  
  .bpm-control input:focus {
    outline: none;
    border-color: #fff;
  }
  
  .seq-btn {
    background: #fff;
    color: #000;
    border: 2px solid #fff;
    padding: 0.4rem 0.8rem;
    cursor: pointer;
    font-size: 0.8rem;
    font-weight: bold;
    letter-spacing: 0.1em;
    transition: all 0.1s ease;
    font-family: 'Courier New', monospace;
  }
  
  .seq-btn.play-stop-btn {
    min-width: 90px;
  }
  
  .seq-btn:hover {
    background: #ccc;
  }
  
  .seq-btn.secondary {
    background: #000;
    color: #fff;
  }
  
  .sequencer-grid {
    display: flex;
    gap: 0.5rem;
  }
  
  .note-labels {
    display: flex;
    flex-direction: column;
    gap: 2px;
  }
  
  .note-label {
    height: 32px;
    display: flex;
    align-items: center;
    justify-content: flex-end;
    padding-right: 0.5rem;
    font-size: 0.75rem;
    color: #999;
    font-family: 'Courier New', monospace;
  }
  
  .grid-container {
    flex: 1;
    display: flex;
    flex-direction: column;
    gap: 2px;
  }
  
  .grid-row {
    display: flex;
    gap: 2px;
  }
  
  .grid-cell {
    width: 32px;
    height: 32px;
    background: #000;
    border: 1px solid #444;
    color: #fff;
    cursor: pointer;
    font-size: 1.2rem;
    display: flex;
    align-items: center;
    justify-content: center;
    transition: all 0.05s ease;
    font-family: 'Courier New', monospace;
  }
  
  .grid-cell:hover {
    border-color: #888;
    background: #111;
  }
  
  .grid-cell.active {
    background: #fff;
    color: #000;
    border-color: #fff;
  }
  
  .grid-cell.comp-note {
    background: #333;
    color: #999;
    border-color: #666;
  }
  
  .grid-cell.playing {
    box-shadow: inset 0 0 0 2px #fff;
  }
  
  .compositions-section h3 {
    text-align: center;
    color: #fff;
    margin-bottom: 1rem;
    letter-spacing: 0.2em;
    font-size: 1rem;
  }
  
  .compositions-list {
    display: flex;
    flex-direction: column;
    gap: 0.5rem;
  }
  
  .composition-item {
    background: #000;
    border: 2px solid #666;
    padding: 1rem;
    display: flex;
    align-items: center;
    gap: 1rem;
    cursor: pointer;
    transition: all 0.1s ease;
    text-align: left;
    font-family: 'Courier New', monospace;
  }
  
  .composition-item:hover {
    border-color: #fff;
    background: #111;
  }
  
  .composition-item.playing {
    border-color: #fff;
    background: #222;
  }
  
  .comp-play-icon {
    width: 30px;
    height: 30px;
    display: flex;
    align-items: center;
    justify-content: center;
    background: #fff;
    color: #000;
    font-size: 1rem;
    font-weight: bold;
  }
  
  .comp-info {
    flex: 1;
  }
  
  .comp-name {
    color: #fff;
    font-weight: bold;
    margin-bottom: 0.25rem;
    font-size: 0.9rem;
  }
  
  .comp-meta {
    color: #999;
    font-size: 0.75rem;
  }
  
  .creative-tools {
    margin-top: 2rem;
  }
  
  .creative-tools h3 {
    text-align: center;
    color: #fff;
    margin-bottom: 1.5rem;
    letter-spacing: 0.2em;
    font-size: 1.1rem;
  }
  
  .tools-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
    gap: 1rem;
  }
  
  .tool-card {
    background: #000;
    border: 2px solid #fff;
    padding: 1.5rem;
    text-align: center;
    transition: all 0.1s ease;
    box-shadow: 4px 4px 0 rgba(255,255,255,0.1);
  }
  
  .tool-card:hover {
    transform: translate(-2px, -2px);
    box-shadow: 6px 6px 0 rgba(255,255,255,0.2);
    background: #111;
  }
  
  .tool-pixel {
    font-size: 3rem;
    margin-bottom: 0.5rem;
    color: #fff;
  }
  
  .tool-name {
    font-size: 0.75rem;
    color: #ccc;
    letter-spacing: 0.1em;
  }
  
  @media (max-width: 768px) {
    .sequencer-header {
      flex-direction: column;
      align-items: flex-start;
    }
    
    .grid-cell {
      width: 28px;
      height: 28px;
      font-size: 1rem;
    }
    
    .note-label {
      height: 28px;
    }
    
    .tools-grid {
      grid-template-columns: repeat(2, 1fr);
    }
  }
  
  @media (max-width: 480px) {
    .grid-cell {
      width: 24px;
      height: 24px;
      font-size: 0.8rem;
    }
    
    .note-label {
      height: 24px;
      font-size: 0.65rem;
    }
  }
</style>

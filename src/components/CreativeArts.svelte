<script>
  let audioContext = $state(null);
  let currentNote = $state(null);
  let isRecording = $state(false);
  let recordedNotes = $state([]);
  let visualizerActive = $state(false);
  
  const instruments = [
    { name: 'Guitar', icon: '♫', freq: 329.63 },
    { name: 'Piano', icon: '♪', freq: 261.63 },
    { name: 'Bass', icon: '♬', freq: 110.00 },
    { name: 'Synth', icon: '♩', freq: 440.00 }
  ];
  
  function playNote(freq, duration = 300) {
    if (!audioContext) {
    //   audioContext = new (window.AudioContext || window.webkitAudioContext)();
    // Use bracket notation to bypass the type error
      const AudioContext = window.AudioContext || window['webkitAudioContext'];
      audioContext = new AudioContext();
    }
    
    const oscillator = audioContext.createOscillator();
    const gainNode = audioContext.createGain();
    
    oscillator.connect(gainNode);
    gainNode.connect(audioContext.destination);
    
    oscillator.frequency.value = freq;
    oscillator.type = 'sine';
    
    gainNode.gain.setValueAtTime(0.3, audioContext.currentTime);
    gainNode.gain.exponentialRampToValueAtTime(0.01, audioContext.currentTime + duration / 1000);
    
    oscillator.start(audioContext.currentTime);
    oscillator.stop(audioContext.currentTime + duration / 1000);
    
    currentNote = freq;
    visualizerActive = true;
    
    if (isRecording) {
      recordedNotes.push({ freq, time: Date.now() });
    }
    
    setTimeout(() => {
      currentNote = null;
      if (!isRecording || recordedNotes.length === 0) {
        visualizerActive = false;
      }
    }, duration);
  }
  
  function toggleRecording() {
    isRecording = !isRecording;
    if (!isRecording && recordedNotes.length > 0) {
      playRecording();
    } else if (isRecording) {
      recordedNotes = [];
    }
  }
  
  function playRecording() {
    if (recordedNotes.length === 0) return;
    
    const startTime = recordedNotes[0].time;
    recordedNotes.forEach((note, i) => {
      const delay = note.time - startTime;
      setTimeout(() => {
        playNote(note.freq, 300);
      }, delay);
    });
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
    
    <div class="visualizer {visualizerActive ? 'active' : ''}">
      <div class="wave"></div>
      <div class="wave"></div>
      <div class="wave"></div>
      <div class="wave"></div>
      <div class="wave"></div>
    </div>
    
    <div class="instruments-grid">
      {#each instruments as instrument}
        <button 
          class="instrument-btn" 
          onclick={() => playNote(instrument.freq, 400)}
        >
          <span class="instrument-icon">{instrument.icon}</span>
          <span class="instrument-name">{instrument.name}</span>
        </button>
      {/each}
    </div>
    
    <div class="controls">
      <button class="control-btn" onclick={toggleRecording}>
        {isRecording ? '■ STOP REC' : '● START REC'}
      </button>
      {#if recordedNotes.length > 0 && !isRecording}
        <button class="control-btn secondary" onclick={playRecording}>
          ► PLAY ({recordedNotes.length})
        </button>
      {/if}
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
    height: 100px;
    display: flex;
    align-items: flex-end;
    justify-content: center;
    gap: 0.5rem;
    margin-bottom: 2rem;
    background: repeating-linear-gradient(0deg, #333 0px, #333 2px, transparent 2px, transparent 4px);
    border: 2px solid #666;
    padding: 1rem;
  }
  
  .wave {
    width: 8px;
    height: 10px;
    background: #fff;
    transition: height 0.1s ease;
  }
  
  .visualizer.active .wave {
    animation: pixelPulse 0.3s ease-in-out infinite alternate;
  }
  
  .visualizer.active .wave:nth-child(1) { animation-delay: 0s; }
  .visualizer.active .wave:nth-child(2) { animation-delay: 0.05s; }
  .visualizer.active .wave:nth-child(3) { animation-delay: 0.1s; }
  .visualizer.active .wave:nth-child(4) { animation-delay: 0.15s; }
  .visualizer.active .wave:nth-child(5) { animation-delay: 0.2s; }
  
  @keyframes pixelPulse {
    0% { height: 10px; }
    100% { height: 60px; }
  }
  
  .instruments-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(120px, 1fr));
    gap: 1rem;
    margin-bottom: 1.5rem;
  }
  
  .instrument-btn {
    background: #000;
    border: 3px solid #fff;
    color: #fff;
    padding: 1.5rem;
    cursor: pointer;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0.5rem;
    transition: all 0.1s ease;
    box-shadow: 4px 4px 0 rgba(255,255,255,0.1);
    font-family: 'Courier New', monospace;
  }
  
  .instrument-btn:hover {
    transform: translate(-2px, -2px);
    box-shadow: 6px 6px 0 rgba(255,255,255,0.2);
    background: #111;
  }
  
  .instrument-btn:active {
    transform: translate(2px, 2px);
    box-shadow: 2px 2px 0 rgba(255,255,255,0.1);
    background: #fff;
    color: #000;
  }
  
  .instrument-icon {
    font-size: 2rem;
    font-weight: bold;
  }
  
  .instrument-name {
    font-size: 0.8rem;
    letter-spacing: 0.1em;
  }
  
  .controls {
    display: flex;
    gap: 1rem;
    flex-wrap: wrap;
    justify-content: center;
  }
  
  .control-btn {
    background: #fff;
    color: #000;
    border: 3px solid #000;
    padding: 0.75rem 1.5rem;
    cursor: pointer;
    font-size: 0.9rem;
    font-weight: bold;
    letter-spacing: 0.1em;
    transition: all 0.1s ease;
    box-shadow: 4px 4px 0 rgba(255,255,255,0.1);
    font-family: 'Courier New', monospace;
  }
  
  .control-btn:hover {
    transform: translate(-2px, -2px);
    box-shadow: 6px 6px 0 rgba(255,255,255,0.2);
  }
  
  .control-btn:active {
    transform: translate(2px, 2px);
    box-shadow: 2px 2px 0 rgba(255,255,255,0.1);
  }
  
  .control-btn.secondary {
    background: #000;
    color: #fff;
    border-color: #fff;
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
    .instruments-grid {
      grid-template-columns: repeat(2, 1fr);
    }
    
    .tools-grid {
      grid-template-columns: repeat(2, 1fr);
    }
  }
</style>

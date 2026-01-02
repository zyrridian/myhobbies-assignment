<script>
  let score = $state(0);
  let gameActive = $state(false);
  let targetPosition = $state({ x: 50, y: 50 });
  let clickCount = $state(0);
  let animeWatched = $state(0);
  let gamesPlayed = $state(0);
  
  function startGame() {
    gameActive = true;
    score = 0;
    clickCount = 0;
  }
  
  function hitTarget() {
    if (!gameActive) return;
    
    score += 10;
    clickCount++;
    
    // Move target to random position
    targetPosition = {
      x: Math.random() * 80 + 10,
      y: Math.random() * 70 + 15
    };
    
    if (clickCount >= 10) {
      endGame();
    }
  }
  
  function endGame() {
    gameActive = false;
    gamesPlayed++;
  }
  
  function watchAnime() {
    animeWatched++;
  }
</script>

<div class="entertainment-hub">
  <header class="section-header">
    <div class="pixel-box">
      <h2>[ ENTERTAINMENT & RELAX ZONE ]</h2>
    </div>
  </header>
  
  <div class="stats-bar">
    <div class="stat-item">
      <span class="stat-label">ANIME WATCHED</span>
      <span class="stat-value">[{animeWatched}]</span>
    </div>
    <div class="stat-item">
      <span class="stat-label">GAMES PLAYED</span>
      <span class="stat-value">[{gamesPlayed}]</span>
    </div>
    <div class="stat-item">
      <span class="stat-label">RELAX SCORE</span>
      <span class="stat-value">[{score}]</span>
    </div>
  </div>
  
  <div class="entertainment-grid">
    <!-- Mini Game Section -->
    <div class="game-section">
      <div class="retro-card">
        <div class="card-header">
          <h3>► QUICK REFLEX GAME</h3>
        </div>
        
        {#if !gameActive}
          <div class="game-menu">
            {#if gamesPlayed > 0}
              <div class="high-score">LAST SCORE: {score}</div>
            {/if}
            <button class="start-btn" onclick={startGame}>
              {gamesPlayed > 0 ? '► PLAY AGAIN' : '► START GAME'}
            </button>
            <p class="game-instructions">Click the target 10 times as fast as you can!</p>
          </div>
        {:else}
          <div class="game-area">
            <div class="game-info">
              <span>SCORE: {score}</span>
              <span>CLICKS: {clickCount}/10</span>
            </div>
            <button 
              class="target"
              style="left: {targetPosition.x}%; top: {targetPosition.y}%"
              onclick={hitTarget}
            >
              ●
            </button>
          </div>
        {/if}
      </div>
    </div>
    
    <!-- Anime Section -->
    <div class="anime-section">
      <div class="retro-card">
        <div class="card-header">
          <h3>▣ ANIME CORNER</h3>
        </div>
        
        <div class="anime-list">
          <div class="anime-item">
            <div class="anime-icon">►</div>
            <div class="anime-info">
              <div class="anime-title">Action & Adventure</div>
              <div class="anime-genre">Shonen, Seinen</div>
            </div>
          </div>
          
          <div class="anime-item">
            <div class="anime-icon">■</div>
            <div class="anime-info">
              <div class="anime-title">Sci-Fi & Fantasy</div>
              <div class="anime-genre">Isekai, Mecha</div>
            </div>
          </div>
          
          <div class="anime-item">
            <div class="anime-icon">●</div>
            <div class="anime-info">
              <div class="anime-title">Slice of Life</div>
              <div class="anime-genre">Comedy, Drama</div>
            </div>
          </div>
        </div>
        
        <button class="watch-btn" onclick={watchAnime}>
          ► MARK AS WATCHED
        </button>
      </div>
    </div>
  </div>
  
  <div class="relax-quote">
    <p>[ Balance in life comes from knowing when to work hard and when to relax ]</p>
  </div>
</div>

<style>
  .entertainment-hub {
    color: #e0e0e0;
    font-family: 'Courier New', monospace;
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
  
  .stats-bar {
    display: flex;
    justify-content: center;
    gap: 2rem;
    margin-bottom: 2rem;
    flex-wrap: wrap;
  }
  
  .stat-item {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0.5rem;
    padding: 1rem 2rem;
    background: #000;
    border: 3px solid #fff;
    box-shadow: 4px 4px 0 rgba(255,255,255,0.1);
  }
  
  .stat-label {
    font-size: 0.75rem;
    color: #ccc;
    letter-spacing: 0.1em;
  }
  
  .stat-value {
    font-size: 1.5rem;
    font-weight: bold;
    color: #fff;
  }
  
  .entertainment-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 2rem;
    margin-bottom: 2rem;
  }
  
  .retro-card {
    background: #000;
    border: 3px solid #fff;
    overflow: hidden;
    box-shadow: 6px 6px 0 rgba(255,255,255,0.1);
  }
  
  .card-header {
    background: #fff;
    color: #000;
    padding: 1rem;
    text-align: center;
    border-bottom: 3px solid #000;
  }
  
  .card-header h3 {
    margin: 0;
    font-size: 1.1rem;
    letter-spacing: 0.15em;
  }
  
  .game-menu {
    padding: 2rem;
    text-align: center;
    background: repeating-linear-gradient(0deg, #000 0px, #000 2px, #111 2px, #111 4px);
  }
  
  .high-score {
    font-size: 1.2rem;
    color: #fff;
    margin-bottom: 1rem;
    font-weight: bold;
    letter-spacing: 0.1em;
  }
  
  .start-btn {
    background: #fff;
    color: #000;
    border: 3px solid #000;
    padding: 1rem 2rem;
    font-size: 1rem;
    font-weight: bold;
    cursor: pointer;
    margin-bottom: 1rem;
    transition: all 0.1s ease;
    box-shadow: 4px 4px 0 rgba(255,255,255,0.1);
    font-family: 'Courier New', monospace;
    letter-spacing: 0.1em;
  }
  
  .start-btn:hover {
    transform: translate(-2px, -2px);
    box-shadow: 6px 6px 0 rgba(255,255,255,0.2);
  }
  
  .start-btn:active {
    transform: translate(2px, 2px);
    box-shadow: 2px 2px 0 rgba(255,255,255,0.1);
  }
  
  .game-instructions {
    font-size: 0.85rem;
    color: #ccc;
    margin: 0;
  }
  
  .game-area {
    height: 300px;
    position: relative;
    padding: 1rem;
    background: repeating-linear-gradient(0deg, #000 0px, #000 2px, #111 2px, #111 4px);
  }
  
  .game-info {
    display: flex;
    justify-content: space-between;
    margin-bottom: 1rem;
    font-weight: bold;
    color: #fff;
    letter-spacing: 0.1em;
    font-size: 0.9rem;
  }
  
  .target {
    position: absolute;
    font-size: 3rem;
    background: #000;
    border: 3px solid #fff;
    width: 60px;
    height: 60px;
    cursor: pointer;
    transform: translate(-50%, -50%);
    transition: all 0.1s ease;
    color: #fff;
    display: flex;
    align-items: center;
    justify-content: center;
    box-shadow: 4px 4px 0 rgba(255,255,255,0.1);
  }
  
  .target:hover {
    transform: translate(-50%, -50%) translate(-2px, -2px);
    box-shadow: 6px 6px 0 rgba(255,255,255,0.2);
    background: #111;
  }
  
  .target:active {
    transform: translate(-50%, -50%) translate(2px, 2px);
    box-shadow: 2px 2px 0 rgba(255,255,255,0.1);
    background: #fff;
    color: #000;
  }
  
  .anime-list {
    padding: 1.5rem;
    display: flex;
    flex-direction: column;
    gap: 1rem;
    background: repeating-linear-gradient(0deg, #000 0px, #000 2px, #111 2px, #111 4px);
  }
  
  .anime-item {
    display: flex;
    align-items: center;
    gap: 1rem;
    padding: 1rem;
    background: #000;
    border: 2px solid #666;
    transition: all 0.1s ease;
    box-shadow: 3px 3px 0 rgba(255,255,255,0.05);
  }
  
  .anime-item:hover {
    border-color: #fff;
    transform: translate(-2px, -2px);
    box-shadow: 5px 5px 0 rgba(255,255,255,0.1);
    background: #111;
  }
  
  .anime-icon {
    font-size: 2rem;
    width: 50px;
    text-align: center;
    color: #fff;
  }
  
  .anime-info {
    flex: 1;
  }
  
  .anime-title {
    font-weight: bold;
    margin-bottom: 0.25rem;
    color: #fff;
  }
  
  .anime-genre {
    font-size: 0.85rem;
    color: #999;
  }
  
  .watch-btn {
    width: 100%;
    background: #000;
    border: 3px solid #fff;
    border-top: none;
    color: #fff;
    padding: 1rem;
    font-size: 0.9rem;
    font-weight: bold;
    cursor: pointer;
    transition: all 0.1s ease;
    font-family: 'Courier New', monospace;
    letter-spacing: 0.1em;
  }
  
  .watch-btn:hover {
    background: #fff;
    color: #000;
  }
  
  .watch-btn:active {
    background: #ccc;
  }
  
  .relax-quote {
    text-align: center;
    padding: 2rem;
    margin-top: 2rem;
    background: #000;
    border: 3px solid #fff;
    box-shadow: 6px 6px 0 rgba(255,255,255,0.1);
  }
  
  .relax-quote p {
    margin: 0;
    font-size: 1.1rem;
    color: #ccc;
    letter-spacing: 0.05em;
    line-height: 1.6;
  }
  
  @media (max-width: 768px) {
    .entertainment-grid {
      grid-template-columns: 1fr;
    }
    
    .stats-bar {
      gap: 1rem;
    }
    
    .stat-item {
      padding: 0.75rem 1.5rem;
    }
  }
</style>

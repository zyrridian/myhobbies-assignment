<script>
  let score = $state(0);
  let gameActive = $state(false);
  let targetPosition = $state({ x: 50, y: 50 });
  let clickCount = $state(0);
  let animeWatched = $state(0);
  let gamesPlayed = $state(0);
  let startTime = $state(0);
  let endTime = $state(0);
  let bestTime = $state(null);
  let currentTab = $state('anime'); // 'anime' or 'games'
  let currentTime = $state(0);
  let timerInterval = null;
  
  const animeList = [
    { title: 'Demon Slayer', genre: 'Action, Dark Fantasy', icon: '⚔', status: 'watching' },
    { title: 'Jujutsu Kaisen', genre: 'Action, Supernatural', icon: '呪', status: 'completed' },
    { title: 'One Piece', genre: 'Adventure, Fantasy', icon: '☠', status: 'watching' },
    { title: 'Attack on Titan', genre: 'Action, Dark Fantasy', icon: '⚡', status: 'completed' }
  ];
  
  const gamesList = [
    { title: 'Elden Ring', genre: 'RPG, Souls-like', icon: '🗡', platform: 'PC' },
    { title: 'Hollow Knight', genre: 'Metroidvania', icon: '🦋', platform: 'PC' },
    { title: 'Celeste', genre: 'Platformer', icon: '🏔', platform: 'PC' },
    { title: 'Hades', genre: 'Roguelike', icon: '🔥', platform: 'PC' }
  ];
  
  function startGame() {
    gameActive = true;
    score = 0;
    clickCount = 0;
    startTime = Date.now();
    currentTime = 0;
    
    // Start timer update
    timerInterval = setInterval(() => {
      if (gameActive) {
        currentTime = (Date.now() - startTime) / 1000;
      }
    }, 10); // Update every 10ms for smooth display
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
    endTime = Date.now();
    const timeTaken = ((endTime - startTime) / 1000).toFixed(2);
    
    // Clear timer interval
    if (timerInterval) {
      clearInterval(timerInterval);
      timerInterval = null;
    }
    
    if (!bestTime || timeTaken < bestTime) {
      bestTime = timeTaken;
    }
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
      <span class="stat-label">ANIME EPISODES</span>
      <span class="stat-value">[{animeWatched}]</span>
    </div>
    <div class="stat-item">
      <span class="stat-label">GAMES PLAYED</span>
      <span class="stat-value">[{gamesPlayed}]</span>
    </div>
    <div class="stat-item">
      <span class="stat-label">BEST TIME</span>
      <span class="stat-value">[{bestTime ? bestTime + 's' : '--'}]</span>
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
            {#if bestTime}
              <div class="high-score">BEST TIME: {bestTime}s</div>
            {/if}
            <button class="start-btn" onclick={startGame}>
              {gamesPlayed > 0 ? '► PLAY AGAIN' : '► START GAME'}
            </button>
            <p class="game-instructions">Click the target 10 times as fast as you can!</p>
          </div>
        {:else}
          <div class="game-area">
            <div class="game-info">
              <span>CLICKS: {clickCount}/10</span>
              <span>TIME: {currentTime.toFixed(2)}s</span>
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
    
    <!-- Anime/Games Section -->
    <div class="anime-section">
      <div class="retro-card">
        <div class="card-header">
          <h3>▣ ENTERTAINMENT LIBRARY</h3>
        </div>
        
        <div class="tab-selector">
          <button 
            class="tab-btn {currentTab === 'anime' ? 'active' : ''}"
            onclick={() => currentTab = 'anime'}
          >
            ► ANIME
          </button>
          <button 
            class="tab-btn {currentTab === 'games' ? 'active' : ''}"
            onclick={() => currentTab = 'games'}
          >
            ■ GAMES
          </button>
        </div>
        
        {#if currentTab === 'anime'}
          <div class="content-list">
            {#each animeList as anime}
              <div class="content-item">
                <div class="content-icon">{anime.icon}</div>
                <div class="content-info">
                  <div class="content-title">{anime.title}</div>
                  <div class="content-genre">{anime.genre}</div>
                </div>
                <div class="content-status {anime.status}">
                  {anime.status === 'watching' ? '▶' : '✓'}
                </div>
              </div>
            {/each}
          </div>
          
          <button class="action-btn" onclick={watchAnime}>
            ► MARK EPISODE WATCHED
          </button>
        {:else}
          <div class="content-list">
            {#each gamesList as game}
              <div class="content-item">
                <div class="content-icon">{game.icon}</div>
                <div class="content-info">
                  <div class="content-title">{game.title}</div>
                  <div class="content-genre">{game.genre} • {game.platform}</div>
                </div>
                <div class="platform-badge">{game.platform}</div>
              </div>
            {/each}
          </div>
          
          <button class="action-btn" onclick={() => gamesPlayed++}>
            ► ADD GAME SESSION
          </button>
        {/if}
      </div>
    </div>
  </div>
  
  <div class="relax-quote">
    <p>[ "The best way to predict the future is to create it while enjoying the journey" ]</p>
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
  
  .tab-selector {
    display: flex;
    border-bottom: 3px solid #fff;
    background: #000;
  }
  
  .tab-btn {
    flex: 1;
    background: #000;
    border: none;
    border-right: 2px solid #666;
    color: #999;
    padding: 1rem;
    cursor: pointer;
    font-family: 'Courier New', monospace;
    font-weight: bold;
    letter-spacing: 0.1em;
    transition: all 0.1s ease;
  }
  
  .tab-btn:last-child {
    border-right: none;
  }
  
  .tab-btn.active {
    background: #fff;
    color: #000;
  }
  
  .tab-btn:hover:not(.active) {
    background: #111;
    color: #fff;
  }
  
  .content-list {
    padding: 1.5rem;
    display: flex;
    flex-direction: column;
    gap: 1rem;
    background: repeating-linear-gradient(0deg, #000 0px, #000 2px, #111 2px, #111 4px);
    min-height: 280px;
  }
  
  .content-item {
    display: flex;
    align-items: center;
    gap: 1rem;
    padding: 1rem;
    background: #000;
    border: 2px solid #666;
    transition: all 0.1s ease;
    box-shadow: 3px 3px 0 rgba(255,255,255,0.05);
  }
  
  .content-item:hover {
    border-color: #fff;
    transform: translate(-2px, -2px);
    box-shadow: 5px 5px 0 rgba(255,255,255,0.1);
    background: #111;
  }
  
  .content-icon {
    font-size: 2rem;
    width: 50px;
    text-align: center;
    color: #fff;
  }
  
  .content-info {
    flex: 1;
  }
  
  .content-title {
    font-weight: bold;
    margin-bottom: 0.25rem;
    color: #fff;
  }
  
  .content-genre {
    font-size: 0.85rem;
    color: #999;
  }
  
  .content-status {
    font-size: 1.5rem;
    color: #fff;
    padding: 0.5rem;
  }
  
  .content-status.watching {
    color: #fff;
  }
  
  .content-status.completed {
    color: #aaa;
  }
  
  .platform-badge {
    background: #fff;
    color: #000;
    padding: 0.25rem 0.75rem;
    font-size: 0.75rem;
    font-weight: bold;
    letter-spacing: 0.05em;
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
  
  .action-btn {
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
  
  .action-btn:hover {
    background: #fff;
    color: #000;
  }
  
  .action-btn:active {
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

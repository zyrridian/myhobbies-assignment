<script>
  import CreativeArts from './components/CreativeArts.svelte'
  import TechProgramming from './components/TechProgramming.svelte'
  import Learning from './components/Learning.svelte'
  import Entertainment from './components/Entertainment.svelte'
  let activeHub = $state(null);
  
  function openHub(hubName) {
    activeHub = hubName;
  }
  
  function closeHub() {
    activeHub = null;
  }
</script>

<main>
  <div class="hub-container">
    {#if !activeHub}
      <header class="header">
        <div class="pixel-title">
          <div class="title-box">PIXEL HOBBY WORLD</div>
          <div class="subtitle-box">[ SELECT YOUR ZONE ]</div>
        </div>
      </header>
      
      <div class="hub-grid">
        <button class="hub-card" onclick={() => openHub('creative')}>
          <div class="card-pixel-art creative-art"></div>
          <div class="card-label">CREATIVE</div>
          <div class="card-sublabel">ARTS</div>
        </button>
        
        <button class="hub-card" onclick={() => openHub('tech')}>
          <div class="card-pixel-art tech-art"></div>
          <div class="card-label">TECH</div>
          <div class="card-sublabel">CODE</div>
        </button>
        
        <button class="hub-card" onclick={() => openHub('learning')}>
          <div class="card-pixel-art learning-art"></div>
          <div class="card-label">LEARNING</div>
          <div class="card-sublabel">KNOWLEDGE</div>
        </button>
        
        <button class="hub-card" onclick={() => openHub('entertainment')}>
          <div class="card-pixel-art entertainment-art"></div>
          <div class="card-label">PLAY</div>
          <div class="card-sublabel">RELAX</div>
        </button>
      </div>
      
      <div class="footer-info">
        <div class="pixel-border"></div>
        <p>▲ ▼ ◄ ► Click to explore each zone</p>
      </div>
    {:else}
      <div class="hub-view">
        <button class="back-btn" onclick={closeHub}>
          ◄ BACK TO HUB
        </button>
        
        <div class="hub-content">
          {#if activeHub === 'creative'}
            <CreativeArts />
          {:else if activeHub === 'tech'}
            <TechProgramming />
          {:else if activeHub === 'learning'}
            <Learning />
          {:else if activeHub === 'entertainment'}
            <Entertainment />
          {/if}
        </div>
      </div>
    {/if}
  </div>
</main>

<style>
  main {
    min-height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 1rem;
  }
  
  .hub-container {
    width: 100%;
    max-width: 1200px;
    margin: 0 auto;
  }
  
  .header {
    text-align: center;
    margin-bottom: 3rem;
  }
  
  .pixel-title {
    display: inline-block;
    background: #000;
    border: 4px solid #fff;
    padding: 2rem;
    box-shadow: 8px 8px 0 rgba(255,255,255,0.1);
  }
  
  .title-box {
    font-size: clamp(1.5rem, 4vw, 3rem);
    font-weight: bold;
    letter-spacing: 0.3em;
    color: #fff;
    text-shadow: 4px 4px 0 #333;
    margin-bottom: 0.5rem;
  }
  
  .subtitle-box {
    font-size: clamp(0.8rem, 2vw, 1rem);
    letter-spacing: 0.2em;
    color: #999;
  }
  
  .hub-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 2rem;
    padding: 1rem;
    margin-bottom: 2rem;
  }
  
  .hub-card {
    background: #000;
    border: 3px solid #fff;
    padding: 0;
    cursor: pointer;
    transition: all 0.1s ease;
    position: relative;
    aspect-ratio: 1;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 0.5rem;
    box-shadow: 6px 6px 0 rgba(255,255,255,0.1);
  }
  
  .hub-card:hover {
    transform: translate(-2px, -2px);
    box-shadow: 8px 8px 0 rgba(255,255,255,0.2);
    border-color: #ccc;
  }
  
  .hub-card:active {
    transform: translate(2px, 2px);
    box-shadow: 2px 2px 0 rgba(255,255,255,0.1);
  }
  
  .card-pixel-art {
    width: 80px;
    height: 80px;
    position: relative;
    margin-bottom: 1rem;
  }
  
  .creative-art {
    background: 
      linear-gradient(90deg, #fff 0%, #fff 20%, transparent 20%, transparent 40%, #fff 40%, #fff 60%, transparent 60%, transparent 80%, #fff 80%),
      linear-gradient(0deg, #fff 0%, #fff 20%, transparent 20%, transparent 40%, #fff 40%, #fff 60%, transparent 60%, transparent 80%, #fff 80%);
    background-size: 20px 20px;
  }
  
  .tech-art {
    background: #fff;
    clip-path: polygon(20% 0%, 80% 0%, 100% 20%, 100% 80%, 80% 100%, 20% 100%, 0% 80%, 0% 20%);
  }
  
  .learning-art {
    background: 
      linear-gradient(45deg, #fff 25%, transparent 25%, transparent 75%, #fff 75%),
      linear-gradient(-45deg, #fff 25%, transparent 25%, transparent 75%, #fff 75%);
    background-size: 40px 40px;
    background-position: 0 0, 20px 20px;
  }
  
  .entertainment-art {
    background: 
      radial-gradient(circle at 30% 30%, #fff 8px, transparent 8px),
      radial-gradient(circle at 70% 30%, #fff 8px, transparent 8px),
      linear-gradient(0deg, #fff 20%, transparent 20%);
    background-size: 100% 100%;
    background-repeat: no-repeat;
  }
  
  .card-label {
    font-size: 1.3rem;
    font-weight: bold;
    color: #fff;
    letter-spacing: 0.2em;
    text-shadow: 2px 2px 0 #333;
  }
  
  .card-sublabel {
    font-size: 0.8rem;
    color: #999;
    letter-spacing: 0.15em;
  }
  
  .footer-info {
    text-align: center;
    margin-top: 3rem;
  }
  
  .pixel-border {
    height: 3px;
    background: repeating-linear-gradient(90deg, #fff 0px, #fff 10px, transparent 10px, transparent 20px);
    margin-bottom: 1rem;
  }
  
  .footer-info p {
    color: #666;
    font-size: 0.9rem;
    letter-spacing: 0.1em;
  }
  
  .hub-view {
    animation: slideIn 0.3s ease;
  }
  
  @keyframes slideIn {
    from {
      opacity: 0;
      transform: translateX(-20px);
    }
    to {
      opacity: 1;
      transform: translateX(0);
    }
  }
  
  .back-btn {
    display: inline-flex;
    align-items: center;
    gap: 0.5rem;
    background: #000;
    border: 3px solid #fff;
    color: #fff;
    padding: 0.75rem 1.5rem;
    cursor: pointer;
    font-size: 1rem;
    font-weight: bold;
    letter-spacing: 0.1em;
    margin-bottom: 2rem;
    transition: all 0.1s ease;
    box-shadow: 4px 4px 0 rgba(255,255,255,0.1);
    font-family: 'Courier New', monospace;
  }
  
  .back-btn:hover {
    transform: translate(-2px, -2px);
    box-shadow: 6px 6px 0 rgba(255,255,255,0.2);
  }
  
  .back-btn:active {
    transform: translate(2px, 2px);
    box-shadow: 2px 2px 0 rgba(255,255,255,0.1);
  }
  
  .hub-content {
    min-height: 60vh;
  }
  
  @media (max-width: 768px) {
    .hub-grid {
      grid-template-columns: repeat(2, 1fr);
      gap: 1rem;
    }
    
    .hub-card {
      padding: 1rem;
    }
    
    .card-pixel-art {
      width: 60px;
      height: 60px;
    }
    
    .card-label {
      font-size: 1rem;
    }
    
    .card-sublabel {
      font-size: 0.7rem;
    }
  }
</style>


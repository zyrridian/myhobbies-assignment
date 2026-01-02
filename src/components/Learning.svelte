<script>
  let selectedTopic = $state(null);
  let knowledgePoints = $state(0);
  
  const topics = [
    {
      id: 'science',
      name: 'Science',
      icon: '▣',
      facts: [
        'The human brain has about 86 billion neurons',
        'Light travels at 299,792,458 meters per second',
        'DNA was first isolated in 1869'
      ]
    },
    {
      id: 'history',
      name: 'History',
      icon: '▦',
      facts: [
        'The Library of Alexandria held over 400,000 scrolls',
        'The printing press was invented around 1440',
        'The internet was created in 1969 (ARPANET)'
      ]
    },
    {
      id: 'tech',
      name: 'Technology',
      icon: '▧',
      facts: [
        'The first computer bug was an actual moth in 1947',
        'Python was named after Monty Python',
        'The first 1GB hard drive weighed 550 pounds'
      ]
    },
    {
      id: 'languages',
      name: 'Languages',
      icon: '▨',
      facts: [
        'There are over 7,000 languages in the world',
        'JavaScript was created in just 10 days',
        'C++ was originally called "C with Classes"'
      ]
    }
  ];
  
  function exploreTopic(topic) {
    selectedTopic = topic;
    knowledgePoints += 10;
  }
  
  function closeTopic() {
    selectedTopic = null;
  }
  
  function getRandomFact(topic) {
    return topic.facts[Math.floor(Math.random() * topic.facts.length)];
  }
</script>

<div class="learning-hub">
  <header class="section-header">
    <div class="pixel-box">
      <h2>[ LEARNING & KNOWLEDGE ZONE ]</h2>
    </div>
    <div class="knowledge-counter">
      <span class="label">KNOWLEDGE POINTS:</span>
      <span class="points">[{knowledgePoints}]</span>
    </div>
  </header>
  
  {#if !selectedTopic}
    <div class="knowledge-map">
      <div class="topics-grid">
        {#each topics as topic}
          <button 
            class="topic-node"
            onclick={() => exploreTopic(topic)}
          >
            <div class="node-content">
              <span class="node-icon">{topic.icon}</span>
              <span class="node-name">{topic.name}</span>
            </div>
            <div class="node-hint">CLICK TO EXPLORE</div>
          </button>
        {/each}
      </div>
      
      <div class="learning-activities">
        <h3>[ LEARNING ACTIVITIES ]</h3>
        <div class="activities-list">
          <div class="activity-item">
            <span class="activity-icon">■</span>
            <span class="activity-name">Reading scientific papers</span>
          </div>
          <div class="activity-item">
            <span class="activity-icon">●</span>
            <span class="activity-name">Writing educational articles</span>
          </div>
          <div class="activity-item">
            <span class="activity-icon">►</span>
            <span class="activity-name">Taking online courses</span>
          </div>
          <div class="activity-item">
            <span class="activity-icon">▣</span>
            <span class="activity-name">Exploring new topics daily</span>
          </div>
        </div>
      </div>
    </div>
  {:else}
    <div class="topic-detail">
      <button class="close-btn" onclick={closeTopic}>◄ BACK TO TOPICS</button>
      
      <div class="topic-card">
        <div class="topic-header">
          <span class="topic-icon-large">{selectedTopic.icon}</span>
          <h3>{selectedTopic.name.toUpperCase()}</h3>
        </div>
        
        <div class="fact-display">
          <div class="fact-label">[ RANDOM FACT ]</div>
          <div class="fact-text">{getRandomFact(selectedTopic)}</div>
        </div>
        
        <button class="new-fact-btn" onclick={() => selectedTopic = {...selectedTopic}}>
          ► GET ANOTHER FACT
        </button>
      </div>
    </div>
  {/if}
</div>

<style>
  .learning-hub {
    color: #e0e0e0;/* color: white; */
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
    margin-bottom: 1rem;
  }
  
  .section-header h2 {
    font-size: 1.8rem;
    margin: 0;
    color: #fff;
    letter-spacing: 0.2em;
    text-shadow: 2px 2px 0 #333;
  }
  
  .knowledge-counter {
    display: inline-flex;
    align-items: center;
    gap: 0.5rem;
    background: #000;
    padding: 0.5rem 1rem;
    border: 3px solid #fff;
    box-shadow: 4px 4px 0 rgba(255,255,255,0.1);
  }
  
  .label {
    font-size: 0.8rem;
    color: #ccc;
    letter-spacing: 0.1em;
  }
  
  .points {
    font-size: 1.2rem;
    font-weight: bold;
    color: #fff;
  }
  
  .knowledge-map {
    animation: fadeIn 0.4s ease;
  }
  
  @keyframes fadeIn {
    from {
      opacity: 0;
      transform: translateY(20px);
    }
    to {
      opacity: 1;
      transform: translateY(0);
    }
  }
  
  .topics-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 2rem;
    margin-bottom: 3rem;
  }
  
  .topic-node {
    background: #000;
    border: 3px solid #fff;
    padding: 2rem;
    cursor: pointer;
    position: relative;
    overflow: hidden;
    transition: all 0.1s ease;
    box-shadow: 4px 4px 0 rgba(255,255,255,0.1);
  }
  
  .topic-node:hover {
    transform: translate(-2px, -2px);
    box-shadow: 6px 6px 0 rgba(255,255,255,0.2);
    background: #111;
  }
  
  .topic-node:active {
    transform: translate(2px, 2px);
    box-shadow: 2px 2px 0 rgba(255,255,255,0.1);
  }
  
  .node-content {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 1rem;
    position: relative;
    z-index: 1;
  }
  
  .node-icon {
    font-size: 3rem;
    color: #fff;
  }
  
  .node-name {
    font-size: 1.2rem;
    font-weight: bold;
    color: #fff;
    letter-spacing: 0.1em;
  }
  
  .node-hint {
    margin-top: 0.5rem;
    font-size: 0.7rem;
    opacity: 0;
    transition: opacity 0.3s ease;
    color: #ccc;
    letter-spacing: 0.1em;
  }
  
  .topic-node:hover .node-hint {
    opacity: 1;
  }
  
  .learning-activities h3 {
    text-align: center;
    color: #fff;
    margin-bottom: 1.5rem;
    letter-spacing: 0.2em;
    font-size: 1.1rem;
  }
  
  .activities-list {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 1rem;
  }
  
  .activity-item {
    display: flex;
    align-items: center;
    gap: 1rem;
    background: #000;
    padding: 1rem;
    border: 2px solid #fff;
    transition: all 0.1s ease;
    box-shadow: 3px 3px 0 rgba(255,255,255,0.1);
  }
  
  .activity-item:hover {
    transform: translate(-2px, -2px);
    box-shadow: 5px 5px 0 rgba(255,255,255,0.2);
    background: #111;
  }
  
  .activity-icon {
    font-size: 1.5rem;
    color: #fff;
  }
  
  .activity-name {
    font-size: 0.9rem;
    color: #ccc;
  }
  
  .topic-detail {
    animation: fadeIn 0.4s ease;
  }
  
  .close-btn {
    background: #000;
    border: 3px solid #fff;
    color: #fff;
    padding: 0.75rem 1.5rem;
    cursor: pointer;
    margin-bottom: 2rem;
    transition: all 0.1s ease;
    box-shadow: 4px 4px 0 rgba(255,255,255,0.1);
    font-family: 'Courier New', monospace;
    font-weight: bold;
    letter-spacing: 0.1em;
  }
  
  .close-btn:hover {
    transform: translate(-2px, -2px);
    box-shadow: 6px 6px 0 rgba(255,255,255,0.2);
    background: #111;
  }
  
  .close-btn:active {
    transform: translate(2px, 2px);
    box-shadow: 2px 2px 0 rgba(255,255,255,0.1);
  }
  
  .topic-card {
    background: #000;
    border: 3px solid #fff;
    padding: 2rem;
    max-width: 600px;
    margin: 0 auto;
    box-shadow: 6px 6px 0 rgba(255,255,255,0.1);
  }
  
  .topic-header {
    display: flex;
    align-items: center;
    gap: 1rem;
    margin-bottom: 2rem;
    padding-bottom: 1rem;
    border-bottom: 3px solid #fff;
  }
  
  .topic-icon-large {
    font-size: 4rem;
    color: #fff;
  }
  
  .topic-card h3 {
    font-size: 2rem;
    margin: 0;
    color: #fff;
    letter-spacing: 0.15em;
  }
  
  .fact-display {
    background: #111;
    padding: 1.5rem;
    border: 2px solid #666;
    margin-bottom: 1.5rem;
  }
  
  .fact-label {
    font-size: 0.8rem;
    color: #ccc;
    margin-bottom: 0.75rem;
    font-weight: bold;
    letter-spacing: 0.15em;
  }
  
  .fact-text {
    font-size: 1.1rem;
    line-height: 1.6;
    color: #fff;
  }
  
  .new-fact-btn {
    width: 100%;
    background: #fff;
    color: #000;
    border: 3px solid #000;
    padding: 1rem;
    font-size: 0.9rem;
    font-weight: bold;
    cursor: pointer;
    transition: all 0.1s ease;
    box-shadow: 4px 4px 0 rgba(255,255,255,0.1);
    font-family: 'Courier New', monospace;
    letter-spacing: 0.1em;
  }
  
  .new-fact-btn:hover {
    transform: translate(-2px, -2px);
    box-shadow: 6px 6px 0 rgba(255,255,255,0.2);
  }
  
  .new-fact-btn:active {
    transform: translate(2px, 2px);
    box-shadow: 2px 2px 0 rgba(255,255,255,0.1);
  }
  
  @media (max-width: 768px) {
    .topics-grid {
      grid-template-columns: repeat(2, 1fr);
      gap: 1rem;
    }
    
    .activities-list {
      grid-template-columns: 1fr;
    }
  }
</style>

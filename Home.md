!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>InnovateX - AI Tools Hub</title>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: Arial, sans-serif;
      background-color: #f0f0f0;
      color: #333;
      overflow-x: hidden;
    }

    canvas {
      position: fixed;
      top: 0;
      left: 0;
      z-index: -1;
      width: 100%;
      height: 100%;
    }

    .navbar {
      background-color: #1a1a1a;
      padding: 15px 20px;
      position: fixed;
      width: 100%;
      top: 0;
      z-index: 1000;
    }

    .navbar .logo {
      color: white;
      font-size: 24px;
      font-weight: bold;
      display: inline-block;
    }

    .nav-links {
      display: inline-block;
      margin-left: 20px;
    }

    .nav-links a {
      color: white;
      text-decoration: none;
      margin: 0 15px;
      transition: color 0.3s;
    }

    .nav-links a:hover, .nav-links a.active {
      color: #4CAF50;
    }

    .hamburger {
      display: none;
      color: white;
      font-size: 24px;
      cursor: pointer;
      float: right;
    }

    .section {
      display: none;
      padding: 80px 20px;
      max-width: 1200px;
      margin: 0 auto;
      animation: fadeIn 0.5s;
    }

    .section.active {
      display: block;
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(20px); }
      to { opacity: 1; transform: translateY(0); }
    }

    @keyframes slideIn {
      from { opacity: 0; transform: translateX(-20px); }
      to { opacity: 1; transform: translateX(0); }
    }

    .hero {
      text-align: center;
      padding: 100px 20px;
      color: white;
      background: linear-gradient(rgba(0,0,0,0.5), rgba(0,0,0,0.5));
    }

    .hero h1 {
      font-size: 48px;
      margin-bottom: 20px;
    }

    .hero p {
      font-size: 18px;
      margin-bottom: 30px;
    }

    .cta-button {
      padding: 10px 20px;
      background-color: #4CAF50;
      color: white;
      border: none;
      border-radius: 5px;
      cursor: pointer;
      transition: background-color 0.3s;
    }

    .cta-button:hover {
      background-color: #45a049;
    }

    .banner {
      display: flex;
      gap: 20px;
      overflow-x: auto;
      padding: 20px;
      margin-bottom: 40px;
    }

    .banner-item {
      flex: 0 0 300px;
      background-color: white;
      padding: 20px;
      border-radius: 10px;
      text-align: center;
      box-shadow: 0 0 10px rgba(0,0,0,0.1);
      animation: slideIn 0.5s;
    }

    .banner-item img {
      width: 100%;
      height: 150px;
      object-fit: cover;
      border-radius: 5px;
    }

    .categories {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 20px;
      margin-bottom: 40px;
    }

    .category-card {
      background-color: white;
      padding: 20px;
      border-radius: 10px;
      text-align: center;
      box-shadow: 0 0 10px rgba(0,0,0,0.1);
      transition: transform 0.3s;
      animation: slideIn 0.5s;
    }

    .category-card:hover {
      transform: translateY(-5px);
    }

    .testimonials {
      margin-bottom: 40px;
    }

    .testimonial {
      background-color: white;
      padding: 20px;
      border-radius: 10px;
      margin-bottom: 20px;
      box-shadow: 0 0 10px rgba(0,0,0,0.1);
      animation: slideIn 0.5s;
    }

    .stats {
      display: flex;
      justify-content: space-around;
      text-align: center;
      padding: 20px;
      background-color: white;
      border-radius: 10px;
      box-shadow: 0 0 10px rgba(0,0,0,0.1);
      margin-bottom: 40px;
      flex-wrap: wrap;
    }

    .stat {
      font-size: 24px;
      font-weight: bold;
      flex: 1;
      min-width: 150px;
    }

    .search-bar {
      margin-bottom: 20px;
      text-align: center;
    }

    .search-bar input {
      padding: 10px;
      width: 100%;
      max-width: 500px;
      border: 1px solid #ccc;
      border-radius: 5px;
    }

    .filters {
      margin-bottom: 20px;
      text-align: center;
      position: sticky;
      top: 60px;
      background-color: #f0f0f0;
      padding: 10px;
      z-index: 100;
      overflow-x: auto;
      white-space: nowrap;
    }

    .filters button {
      padding: 8px 16px;
      margin: 5px;
      border: none;
      background-color: #eee;
      cursor: pointer;
      border-radius: 5px;
    }

    .filters button.active {
      background-color: #4CAF50;
      color: white;
    }

    .category-intro {
      margin-bottom: 20px;
      padding: 20px;
      background-color: white;
      border-radius: 10px;
      box-shadow: 0 0 10px rgba(0,0,0,0.1);
      display: none;
      animation: fadeIn 0.5s;
    }

    .category-intro.active {
      display: block;
    }

    .tool-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px;
    }

    .tool-card {
      background-color: white;
      padding: 20px;
      border-radius: 10px;
      box-shadow: 0 0 10px rgba(0,0,0,0.1);
      transition: transform 0.3s;
      animation: fadeIn 0.5s forwards;
    }

    .tool-card:hover {
      transform: translateY(-5px);
    }

    .tool-card h3 {
      margin-bottom: 10px;
    }

    .tool-card a, .tool-card button {
      color: #4CAF50;
      text-decoration: none;
      margin-right: 10px;
      background: none;
      border: none;
      cursor: pointer;
    }

    .tool-card[data-category="content"] { background-color: #E3F2FD; }
    .tool-card[data-category="image"] { background-color: #FFF3E0; }
    .tool-card[data-category="video"] { background-color: #FEE2E2; }
    .tool-card[data-category="3d"] { background-color: #E8F5E9; }
    .tool-card[data-category="productivity"] { background-color: #F3E5F5; }
    .tool-card[data-category="audio"] { background-color: #E0F7FA; }
    .tool-card[data-category="research"] { background-color: #FFFDE7; }
    .tool-card[data-category="coding"] { background-color: #E6EE9C; }
    .tool-card[data-category="marketing"] { background-color: #FCE4EC; }
    .tool-card[data-category="misc"] { background-color: #E0ECE4; }

    .pagination {
      text-align: center;
      margin-top: 20px;
    }

    .pagination button {
      padding: 8px 16px;
      margin: 5px;
      border: none;
      background-color: #eee;
      cursor: pointer;
      border-radius: 5px;
    }

    .pagination button.active {
      background-color: #4CAF50;
      color: white;
    }

    .modal {
      display: none;
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background-color: rgba(0,0,0,0.5);
      justify-content: center;
      align-items: center;
      z-index: 2000;
    }

    .modal-content {
      background-color: white;
      padding: 20px;
      border-radius: 10px;
      max-width: 500px;
      width: 90%;
    }

    .modal-content button {
      margin-top: 10px;
      padding: 10px;
      background-color: #4CAF50;
      color: white;
      border: none;
      border-radius: 5px;
      cursor: pointer;
    }

    .blog-post {
      background-color: white;
      padding: 20px;
      margin-bottom: 20px;
      border-radius: 10px;
      box-shadow: 0 0 10px rgba(0,0,0,0.1);
      display: flex;
      gap: 20px;
      animation: slideIn 0.5s;
    }

    .blog-post img {
      width: 150px;
      height: 100px;
      object-fit: cover;
      border-radius: 5px;
    }

    .blog-post .content {
      flex-grow: 1;
    }

    .blog-tags {
      margin-bottom: 20px;
      text-align: center;
    }

    .blog-tags button {
      padding: 8px 16px;
      margin: 5px;
      border: none;
      background-color: #eee;
      cursor: pointer;
      border-radius: 5px;
    }

    .blog-tags button.active {
      background-color: #4CAF50;
      color: white;
    }

    .newsletter {
      background-color: white;
      padding: 20px;
      border-radius: 10px;
      box-shadow: 0 0 10px rgba(0,0,0,0.1);
      margin-top: 20px;
      text-align: center;
    }

    .newsletter form {
      display: flex;
      gap: 10px;
      justify-content: center;
      margin-top: 10px;
    }

    .newsletter input {
      padding: 10px;
      border: 1px solid #ccc;
      border-radius: 5px;
      width: 100%;
      max-width: 300px;
    }

    .about, .contact {
      background-color: white;
      padding: 40px;
      border-radius: 10px;
      box-shadow: 0 0 10px rgba(0,0,0,0.1);
    }

    .team, .timeline, .partners {
      margin-top: 20px;
    }

    .team-member, .timeline-item, .partner {
      background-color: #f9f9f9;
      padding: 20px;
      margin-bottom: 20px;
      border-radius: 5px;
      animation: slideIn 0.5s;
    }

    .contact form {
      display: flex;
      flex-direction: column;
      gap: 15px;
      max-width: 500px;
      margin: 0 auto;
    }

    .contact input, .contact textarea {
      padding: 10px;
      border: 1px solid #ccc;
      border-radius: 5px;
    }

    .contact button {
      padding: 10px;
      background-color: #4CAF50;
      color: white;
      border: none;
      border-radius: 5px;
      cursor: pointer;
    }

    .contact-info, .faq, .map {
      margin-top: 20px;
      background-color: #f9f9f9;
      padding: 20px;
      border-radius: 5px;
    }

    .faq details {
      margin-bottom: 10px;
    }

    .faq summary {
      cursor: pointer;
      font-weight: bold;
    }

    footer {
      background-color: #1a1a1a;
      color: white;
      padding: 40px 20px;
      display: flex;
      justify-content: space-around;
      flex-wrap: wrap;
      gap: 20px;
      animation: fadeIn 0.5s;
    }

    footer .logo {
      font-size: 24px;
      font-weight: bold;
    }

    footer .quick-links a {
      color: white;
      text-decoration: none;
      display: block;
      margin-bottom: 10px;
      transition: color 0.3s;
    }

    footer .quick-links a:hover {
      color: #4CAF50;
    }

    footer .social a {
      color: white;
      font-size: 24px;
      margin: 0 10px;
      transition: color 0.3s, transform 0.3s;
    }

    footer .social a:hover {
      color: #4CAF50;
      transform: scale(1.2);
    }

    footer .back-to-top {
      padding: 10px 20px;
      background-color: #4CAF50;
      color: white;
      border: none;
      border-radius: 5px;
      cursor: pointer;
    }

    @media (max-width: 768px) {
      .nav-links {
        display: none;
        position: absolute;
        top: 60px;
        left: 0;
        width: 100%;
        background-color: #1a1a1a;
        padding: 20px;
        text-align: center;
      }

      .nav-links.active {
        display: block;
      }

      .nav-links a {
        display: block;
        margin: 10px 0;
      }

      .hamburger {
        display: inline-block;
      }

      .hero h1 {
        font-size: 32px;
      }

      .tool-grid {
        grid-template-columns: 1fr;
      }

      footer {
        flex-direction: column;
        text-align: center;
      }

      .blog-post {
        flex-direction: column;
      }

      .blog-post img {
        width: 100%;
      }

      .stats {
        flex-direction: column;
        gap: 20px;
      }
    }
  </style>
</head>
<body>
  <nav class="navbar" role="navigation" aria-label="Main navigation">
    <div class="logo">InnovateX</div>
    <div class="hamburger" aria-label="Toggle menu">☰</div>
    <div class="nav-links">
      <a href="#" data-section="home" class="nav-link active" aria-current="page">Home</a>
      <a href="#" data-section="tools" class="nav-link">Tools</a>
      <a href="#" data-section="blog" class="nav-link">Blog</a>
      <a href="#" data-section="about" class="nav-link">About Us</a>
      <a href="#" data-section="contact" class="nav-link">Contact</a>
    </div>
  </nav>

  <section id="home" class="section active">
    <div class="hero">
      <h1>Welcome to InnovateX</h1>
      <p>Discover over 100 AI tools to transform creativity, productivity, and innovation.</p>
      <button class="cta-button" onclick="showSection('tools')">Explore Tools</button>
    </div>
    <div class="banner">
      <div class="banner-item">
        <img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVR42mP8z8BQDwAEhQGAhKmMIQAAAABJRU5ErkJggg==" alt="ChatGPT">
        <h3>ChatGPT</h3>
        <p>Conversational AI for all your needs.</p>
        <button class="cta-button" onclick="showSection('tools')">Learn More</button>
      </div>
      <div class="banner-item">
        <img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVR42mP8z8BQDwAEhQGAhKmMIQAAAABJRU5ErkJggg==" alt="Midjourney">
        <h3>Midjourney</h3>
        <p>Create stunning AI-generated art.</p>
        <button class="cta-button" onclick="showSection('tools')">Learn More</button>
      </div>
      <div class="banner-item">
        <img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVR42mP8z8BQDwAEhQGAhKmMIQAAAABJRU5ErkJggg==" alt="Synthesia">
        <h3>Synthesia</h3>
        <p>AI videos with realistic avatars.</p>
        <button class="cta-button" onclick="showSection('tools')">Learn More</button>
      </div>
      <div class="banner-item">
        <img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVR42mP8z8BQDwAEhQGAhKmMIQAAAABJRU5ErkJggg==" alt="Notion AI">
        <h3>Notion AI</h3>
        <p>Boost productivity with AI-driven notes.</p>
        <button class="cta-button" onclick="showSection('tools')">Learn More</button>
      </div>
    </div>
    <div class="categories">
      <div class="category-card">
        <h3>Content Creation</h3>
        <p>Tools for writing and editing.</p>
        <button class="cta-button" onclick="showSection('tools')">Explore</button>
      </div>
      <div class="category-card">
        <h3>Image Generation</h3>
        <p>Create visuals with AI.</p>
        <button class="cta-button" onclick="showSection('tools')">Explore</button>
      </div>
      <div class="category-card">
        <h3>Video Editing</h3>
        <p>AI-powered video tools.</p>
        <button class="cta-button" onclick="showSection('tools')">Explore</button>
      </div>
      <div class="category-card">
        <h3>3D Modeling</h3>
        <p>Generate 3D assets.</p>
        <button class="cta-button" onclick="showSection('tools')">Explore</button>
      </div>
      <div class="category-card">
        <h3>Productivity</h3>
        <p>Streamline workflows.</p>
        <button class="cta-button" onclick="showSection('tools')">Explore</button>
      </div>
      <div class="category-card">
        <h3>Research</h3>
        <p>AI for data and insights.</p>
        <button class="cta-button" onclick="showSection('tools')">Explore</button>
      </div>
    </div>
    <div class="testimonials">
      <h2>What Our Users Say</h2>
      <div class="testimonial">
        <p>"InnovateX is a game-changer for finding AI tools!"</p>
        <p><strong>Jane D., Entrepreneur</strong></p>
      </div>
      <div class="testimonial">
        <p>"My productivity has soared with these tools."</p>
        <p><strong>Mike S., Freelancer</strong></p>
      </div>
      <div class="testimonial">
        <p>"A must-have for creatives exploring AI."</p>
        <p><strong>Anna L., Designer</strong></p>
      </div>
      <div class="testimonial">
        <p>"The best resource for AI innovation."</p>
        <p><strong>Tom R., Developer</strong></p>
      </div>
    </div>
    <div class="stats">
      <div class="stat"><span>100+</span><p>Tools Curated</p></div>
      <div class="stat"><span>10+</span><p>Categories</p></div>
      <div class="stat"><span>50K+</span><p>Users</p></div>
      <div class="stat"><span>1000+</span><p>Blog Readers</p></div>
    </div>
    <div style="text-align: center;">
      <button class="cta-button" onclick="showSection('contact')">Join Our Community</button>
    </div>
  </section>

  <section id="tools" class="section">
    <h2>100 AI Tools for Anything</h2>
    <div class="search-bar">
      <input type="text" id="tool-search" placeholder="Search tools..." aria-label="Search tools">
    </div>
    <div class="filters">
      <button class="filter active" data-category="all">All</button>
      <button class="filter" data-category="content">Content Creation</button>
      <button class="filter" data-category="image">Image Generation</button>
      <button class="filter" data-category="video">Video Editing</button>
      <button class="filter" data-category="3d">3D Modeling</button>
      <button class="filter" data-category="productivity">Productivity</button>
      <button class="filter" data-category="audio">Audio Processing</button>
      <button class="filter" data-category="research">Research</button>
      <button class="filter" data-category="coding">Coding</button>
      <button class="filter" data-category="marketing">Marketing</button>
      <button class="filter" data-category="misc">Miscellaneous</button>
    </div>
    <div class="category-intro" data-category="content">
      <h3>Content Creation</h3>
      <p>Tools to write, edit, and optimize content for blogs, ads, and more.</p>
    </div>
    <div class="category-intro" data-category="image">
      <h3>Image Generation</h3>
      <p>Create stunning visuals and artwork with AI-powered tools.</p>
    </div>
    <div class="category-intro" data-category="video">
      <h3>Video Editing</h3>
      <p>Edit and generate professional videos with AI assistance.</p>
    </div>
    <div class="category-intro" data-category="3d">
      <h3>3D Modeling</h3>
      <p>Generate 3D assets and models from text or images.</p>
    </div>
    <div class="category-intro" data-category="productivity">
      <h3>Productivity</h3>
      <p>Streamline tasks and workflows with AI-driven solutions.</p>
    </div>
    <div class="category-intro" data-category="audio">
      <h3>Audio Processing</h3>
      <p>Create and edit audio with AI-powered voice and sound tools.</p>
    </div>
    <div class="category-intro" data-category="research">
      <h3>Research</h3>
      <p>AI tools for data analysis, academic research, and insights.</p>
    </div>
    <div class="category-intro" data-category="coding">
      <h3>Coding</h3>
      <p>Enhance development with AI-powered coding assistants.</p>
    </div>
    <div class="category-intro" data-category="marketing">
      <h3>Marketing</h3>
      <p>AI solutions for advertising, social media, and campaigns.</p>
    </div>
    <div class="category-intro" data-category="misc">
      <h3>Miscellaneous</h3>
      <p>Unique AI tools for translation, no-code apps, and more.</p>
    </div>
    <div class="tool-grid" id="tool-grid">
      <div class="tool-card" data-category="content">
        <h3>ChatGPT</h3>
        <p>Conversational AI for writing and brainstorming.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('ChatGPT', 'Conversational AI', 'Free and paid plans', 'Writing, brainstorming, Q&A')">Learn More</button>
      </div>
      <div class="tool-card" data-category="content">
        <h3>Writesonic</h3>
        <p>Generate blog posts, ads, and more.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Writesonic', 'Content Generation', 'Subscription-based', 'Blogs, ads, SEO')">Learn More</button>
      </div>
      <div class="tool-card" data-category="content">
        <h3>Jasper</h3>
        <p>AI writing assistant for marketing content.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Jasper', 'Marketing Content', 'Paid plans', 'Ads, emails, social posts')">Learn More</button>
      </div>
      <div class="tool-card" data-category="content">
        <h3>Copy.ai</h3>
        <p>Create engaging copy for social media.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Copy.ai', 'Social Media Copy', 'Free and paid', 'Social posts, captions')">Learn More</button>
      </div>
      <div class="tool-card" data-category="content">
        <h3>Rytr</h3>
        <p>Fast content generation for various use cases.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Rytr', 'Content Generation', 'Affordable plans', 'Blogs, emails')">Learn More</button>
      </div>
      <div class="tool-card" data-category="content">
        <h3>Grammarly</h3>
        <p>AI-powered writing and grammar checker.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Grammarly', 'Writing Assistant', 'Free and premium', 'Grammar, style')">Learn More</button>
      </div>
      <div class="tool-card" data-category="content">
        <h3>QuillBot</h3>
        <p>Paraphrasing and writing enhancement tool.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('QuillBot', 'Paraphrasing', 'Free and premium', 'Rewriting, summarizing')">Learn More</button>
      </div>
      <div class="tool-card" data-category="content">
        <h3>Wordtune</h3>
        <p>Rewrite sentences for clarity and style.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Wordtune', 'Sentence Rewriting', 'Subscription', 'Clarity, tone')">Learn More</button>
      </div>
      <div class="tool-card" data-category="content">
        <h3>HIX AI</h3>
        <p>Versatile AI writer for multiple formats.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('HIX AI', 'Versatile Writing', 'Paid plans', 'Articles, ads')">Learn More</button>
      </div>
      <div class="tool-card" data-category="content">
        <h3>Peppertype</h3>
        <p>AI content generator for quick drafts.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Peppertype', 'Quick Drafts', 'Subscription', 'Content drafts')">Learn More</button>
      </div>
      <div class="tool-card" data-category="image">
        <h3>DALL·E 3</h3>
        <p>Create images from text prompts.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('DALL·E 3', 'Image Generation', 'Paid API', 'Art, design')">Learn More</button>
      </div>
      <div class="tool-card" data-category="image">
        <h3>Midjourney</h3>
        <p>High-quality AI art generation.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Midjourney', 'AI Art', 'Subscription', 'Digital art')">Learn More</button>
      </div>
      <div class="tool-card" data-category="image">
        <h3>Stable Diffusion</h3>
        <p>Open-source image generation model.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Stable Diffusion', 'Image Generation', 'Free and paid', 'Art, graphics')">Learn More</button>
      </div>
      <div class="tool-card" data-category="image">
        <h3>Adobe Firefly</h3>
        <p>AI tool for creative image editing.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Adobe Firefly', 'Image Editing', 'Subscription', 'Design, editing')">Learn More</button>
      </div>
      <div class="tool-card" data-category="image">
        <h3>Leonardo.ai</h3>
        <p>Generate game assets and images.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Leonardo.ai', 'Game Assets', 'Free and paid', 'Gaming, art')">Learn More</button>
      </div>
      <div class="tool-card" data-category="image">
        <h3>Canva AI</h3>
        <p>AI-powered design and image tools.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Canva AI', 'Design Tools', 'Free and pro', 'Graphics, presentations')">Learn More</button>
      </div>
      <div class="tool-card" data-category="image">
        <h3>Fotor</h3>
        <p>AI-enhanced photo editing and design.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Fotor', 'Photo Editing', 'Free and premium', 'Photos, design')">Learn More</button>
      </div>
      <div class="tool-card" data-category="image">
        <h3>Remove.bg</h3>
        <p>Automatically remove image backgrounds.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Remove.bg', 'Background Removal', 'Free and paid', 'Photo editing')">Learn More</button>
      </div>
      <div class="tool-card" data-category="image">
        <h3>Artbreeder</h3>
        <p>Create and blend AI-generated images.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Artbreeder', 'Image Blending', 'Free and premium', 'Art creation')">Learn More</button>
      </div>
      <div class="tool-card" data-category="image">
        <h3>BlueWillow</h3>
        <p>AI art generator for logos and graphics.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('BlueWillow', 'Logo Generation', 'Subscription', 'Logos, graphics')">Learn More</button>
      </div>
      <div class="tool-card" data-category="video">
        <h3>RunwayML</h3>
        <p>AI-powered video editing and creation.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('RunwayML', 'Video Editing', 'Paid plans', 'Video creation')">Learn More</button>
      </div>
      <div class="tool-card" data-category="video">
        <h3>Synthesia</h3>
        <p>Create videos with AI avatars.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Synthesia', 'AI Avatars', 'Subscription', 'Video production')">Learn More</button>
      </div>
      <div class="tool-card" data-category="video">
        <h3>HeyGen</h3>
        <p>AI video generation with avatars.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('HeyGen', 'Video Avatars', 'Paid plans', 'Marketing videos')">Learn More</button>
      </div>
      <div class="tool-card" data-category="video">
        <h3>InVideo</h3>
        <p>Text-to-video AI for quick edits.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('InVideo', 'Text-to-Video', 'Free and paid', 'Quick videos')">Learn More</button>
      </div>
      <div class="tool-card" data-category="video">
        <h3>VEED</h3>
        <p>AI-driven video editing platform.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('VEED', 'Video Editing', 'Free and pro', 'Video editing')">Learn More</button>
      </div>
      <div class="tool-card" data-category="video">
        <h3>Kling AI</h3>
        <p>Generate high-quality AI videos.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Kling AI', 'Video Generation', 'Subscription', 'Professional videos')">Learn More</button>
      </div>
      <div class="tool-card" data-category="video">
        <h3>Sora</h3>
        <p>OpenAI’s text-to-video model.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Sora', 'Text-to-Video', 'Paid API', 'Creative videos')">Learn More</button>
      </div>
      <div class="tool-card" data-category="video">
        <h3>Hailuo</h3>
        <p>AI video creation for professionals.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Hailuo', 'Video Creation', 'Subscription', 'Pro videos')">Learn More</button>
      </div>
      <div class="tool-card" data-category="video">
        <h3>Movavi</h3>
        <p>AI-enhanced video editing suite.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Movavi', 'Video Editing', 'Paid plans', 'Video suite')">Learn More</button>
      </div>
      <div class="tool-card" data-category="video">
        <h3>Krea</h3>
        <p>Generate videos across multiple models.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Krea', 'Video Models', 'Free and paid', 'Video generation')">Learn More</button>
      </div>
      <div class="tool-card" data-category="3d">
        <h3>Meshy</h3>
        <p>Text-to-3D asset creation.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Meshy', '3D Assets', 'Subscription', 'Game assets')">Learn More</button>
      </div>
      <div class="tool-card" data-category="3d">
        <h3>Leia Inc.</h3>
        <p>AI-powered 3D modeling.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Leia Inc.', '3D Modeling', 'Paid plans', '3D visuals')">Learn More</button>
      </div>
      <div class="tool-card" data-category="3d">
        <h3>Point-E</h3>
        <p>Text-to-3D model generator.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Point-E', '3D Generator', 'Free API', '3D models')">Learn More</button>
      </div>
      <div class="tool-card" data-category="3d">
        <h3>Kaedim</h3>
        <p>AI for 3D asset creation.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Kaedim', '3D Assets', 'Subscription', '3D design')">Learn More</button>
      </div>
      <div class="tool-card" data-category="3d">
        <h3>Tripo3D</h3>
        <p>Fast 3D model generation.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Tripo3D', '3D Modeling', 'Free and paid', 'Quick 3D')">Learn More</button>
      </div>
      <div class="tool-card" data-category="3d">
        <h3>CSM</h3>
        <p>AI-driven 3D content creation.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('CSM', '3D Content', 'Paid plans', '3D assets')">Learn More</button>
      </div>
      <div class="tool-card" data-category="3d">
        <h3>Luma AI</h3>
        <p>3D modeling with AI assistance.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Luma AI', '3D Modeling', 'Subscription', '3D visuals')">Learn More</button>
      </div>
      <div class="tool-card" data-category="3d">
        <h3>3DFY.ai</h3>
        <p>Create 3D models from images.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('3DFY.ai', 'Image-to-3D', 'Paid plans', '3D modeling')">Learn More</button>
      </div>
      <div class="tool-card" data-category="3d">
        <h3>Genmo AI</h3>
        <p>Generative AI for 3D visuals.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Genmo AI', '3D Visuals', 'Free and paid', '3D generation')">Learn More</button>
      </div>
      <div class="tool-card" data-category="3d">
        <h3>Alpha3D</h3>
        <p>AI for 3D product visualization.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Alpha3D', '3D Visualization', 'Subscription', 'Product 3D')">Learn More</button>
      </div>
      <div class="tool-card" data-category="productivity">
        <h3>Notion AI</h3>
        <p>AI-driven notes and task management.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Notion AI', 'Productivity', 'Free and pro', 'Notes, tasks')">Learn More</button>
      </div>
      <div class="tool-card" data-category="productivity">
        <h3>ClickUp</h3>
        <p>AI for project and task organization.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('ClickUp', 'Project Management', 'Free and paid', 'Tasks, projects')">Learn More</button>
      </div>
      <div class="tool-card" data-category="productivity">
        <h3>Asana</h3>
        <p>AI-powered task tracking.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Asana', 'Task Tracking', 'Free and premium', 'Workflows')">Learn More</button>
      </div>
      <div class="tool-card" data-category="productivity">
        <h3>Taskade</h3>
        <p>Collaborative AI productivity tool.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Taskade', 'Collaboration', 'Free and paid', 'Team tasks')">Learn More</button>
      </div>
      <div class="tool-card" data-category="productivity">
        <h3>Reclaim</h3>
        <p>AI for time management and scheduling.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Reclaim', 'Time Management', 'Subscription', 'Scheduling')">Learn More</button>
      </div>
      <div class="tool-card" data-category="productivity">
        <h3>Zapier</h3>
        <p>AI-powered automation platform.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Zapier', 'Automation', 'Free and paid', 'Workflow automation')">Learn More</button>
      </div>
      <div class="tool-card" data-category="productivity">
        <h3>Monica</h3>
        <p>Chrome extension for AI assistance.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Monica', 'Browser Assistant', 'Free and premium', 'Web tasks')">Learn More</button>
      </div>
      <div class="tool-card" data-category="productivity">
        <h3>Otter</h3>
        <p>AI transcription for meetings.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Otter', 'Transcription', 'Free and paid', 'Meeting notes')">Learn More</button>
      </div>
      <div class="tool-card" data-category="productivity">
        <h3>Fireflies</h3>
        <p>AI for meeting notes and summaries.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Fireflies', 'Meeting Notes', 'Subscription', 'Summaries')">Learn More</button>
      </div>
      <div class="tool-card" data-category="productivity">
        <h3>Trello</h3>
        <p>AI-enhanced project management.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Trello', 'Project Management', 'Free and premium', 'Task boards')">Learn More</button>
      </div>
      <div class="tool-card" data-category="audio">
        <h3>Speechify</h3>
        <p>Text-to-speech for multitasking.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Speechify', 'Text-to-Speech', 'Free and paid', 'Audio reading')">Learn More</button>
      </div>
      <div class="tool-card" data-category="audio">
        <h3>Suno</h3>
        <p>AI text-to-speech with natural voices.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Suno', 'Text-to-Speech', 'Subscription', 'Natural voices')">Learn More</button>
      </div>
      <div class="tool-card" data-category="audio">
        <h3>ElevenLabs</h3>
        <p>Realistic AI voice generation.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('ElevenLabs', 'Voice Generation', 'Paid plans', 'Voiceovers')">Learn More</button>
      </div>
      <div class="tool-card" data-category="audio">
        <h3>Wavel AI</h3>
        <p>Human-like AI voices for narration.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Wavel AI', 'AI Narration', 'Subscription', 'Narration')">Learn More</button>
      </div>
      <div class="tool-card" data-category="audio">
        <h3>Jammable</h3>
        <p>Create AI voice song covers.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Jammable', 'Voice Covers', 'Free and paid', 'Music covers')">Learn More</button>
      </div>
      <div class="tool-card" data-category="audio">
        <h3>HitPaw Voice Changer</h3>
        <p>Real-time AI voice effects.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('HitPaw Voice Changer', 'Voice Effects', 'Paid plans', 'Streaming')">Learn More</button>
      </div>
      <div class="tool-card" data-category="audio">
        <h3>Voicemod</h3>
        <p>AI voice modulation for streaming.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Voicemod', 'Voice Modulation', 'Free and paid', 'Streaming')">Learn More</button>
      </div>
      <div class="tool-card" data-category="audio">
        <h3>Murf AI</h3>
        <p>Professional AI voiceovers.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Murf AI', 'Voiceovers', 'Subscription', 'Pro audio')">Learn More</button>
      </div>
      <div class="tool-card" data-category="audio">
        <h3>Descript</h3>
        <p>AI-powered audio and video editing.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Descript', 'Audio Editing', 'Free and paid', 'Podcasts, videos')">Learn More</button>
      </div>
      <div class="tool-card" data-category="audio">
        <h3>Audacity AI</h3>
        <p>AI-enhanced audio editing.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Audacity AI', 'Audio Editing', 'Free', 'Audio production')">Learn More</button>
      </div>
      <div class="tool-card" data-category="research">
        <h3>Perplexity AI</h3>
        <p>Conversational AI search engine.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Perplexity AI', 'AI Search', 'Free and paid', 'Research, Q&A')">Learn More</button>
      </div>
      <div class="tool-card" data-category="research">
        <h3>Claude</h3>
        <p>AI chatbot for research and brainstorming.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Claude', 'AI Chatbot', 'Subscription', 'Research, ideas')">Learn More</button>
      </div>
      <div class="tool-card" data-category="research">
        <h3>Gemini</h3>
        <p>Google’s AI for research and queries.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Gemini', 'AI Queries', 'Free and paid', 'Research, search')">Learn More</button>
      </div>
      <div class="tool-card" data-category="research">
        <h3>YouChat</h3>
        <p>AI-powered search and answers.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('YouChat', 'AI Search', 'Free', 'Q&A, search')">Learn More</button>
      </div>
      <div class="tool-card" data-category="research">
        <h3>Abacus</h3>
        <p>AI for data analysis and insights.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Abacus', 'Data Analysis', 'Subscription', 'Analytics')">Learn More</button>
      </div>
      <div class="tool-card" data-category="research">
        <h3>Consensus</h3>
        <p>AI for scientific research summaries.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Consensus', 'Research Summaries', 'Free and paid', 'Academic research')">Learn More</button>
      </div>
      <div class="tool-card" data-category="research">
        <h3>Elicit</h3>
        <p>AI research assistant for literature reviews.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Elicit', 'Research Assistant', 'Subscription', 'Literature reviews')">Learn More</button>
      </div>
      <div class="tool-card" data-category="research">
        <h3>DeepSeek</h3>
        <p>AI model for advanced research.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('DeepSeek', 'Advanced Research', 'Free and paid', 'Deep research')">Learn More</button>
      </div>
      <div class="tool-card" data-category="research">
        <h3>Semantic Scholar</h3>
        <p>AI-powered academic search.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Semantic Scholar', 'Academic Search', 'Free', 'Research papers')">Learn More</button>
      </div>
      <div class="tool-card" data-category="research">
        <h3>Globe Explorer</h3>
        <p>AI-driven discovery engine.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Globe Explorer', 'Discovery Engine', 'Subscription', 'Exploration')">Learn More</button>
      </div>
      <div class="tool-card" data-category="coding">
        <h3>GitHub Copilot</h3>
        <p>AI-powered coding assistant.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('GitHub Copilot', 'Coding Assistant', 'Subscription', 'Code completion')">Learn More</button>
      </div>
      <div class="tool-card" data-category="coding">
        <h3>Cursor</h3>
        <p>AI-driven code editor for developers.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Cursor', 'Code Editor', 'Free and paid', 'Development')">Learn More</button>
      </div>
      <div class="tool-card" data-category="coding">
        <h3>BlackBox</h3>
        <p>AI for code search and generation.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('BlackBox', 'Code Search', 'Subscription', 'Code generation')">Learn More</button>
      </div>
      <div class="tool-card" data-category="coding">
        <h3>Amazon CodeWhisperer</h3>
        <p>ML-powered coding companion.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Amazon CodeWhisperer', 'Coding Companion', 'Free and paid', 'Code suggestions')">Learn More</button>
      </div>
      <div class="tool-card" data-category="coding">
        <h3>Phind AI</h3>
        <p>AI search engine for developers.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Phind AI', 'Developer Search', 'Free', 'Code Q&A')">Learn More</button>
      </div>
      <div class="tool-card" data-category="coding">
        <h3>Bolt.new</h3>
        <p>AI for prototyping web apps.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Bolt.new', 'Web Prototyping', 'Free and paid', 'App development')">Learn More</button>
      </div>
      <div class="tool-card" data-category="coding">
        <h3>Replit</h3>
        <p>AI-enhanced coding environment.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Replit', 'Coding Environment', 'Free and paid', 'Coding, collaboration')">Learn More</button>
      </div>
      <div class="tool-card" data-category="coding">
        <h3>Tabnine</h3>
        <p>AI code completion tool.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Tabnine', 'Code Completion', 'Free and paid', 'Coding efficiency')">Learn More</button>
      </div>
      <div class="tool-card" data-category="coding">
        <h3>Codium AI</h3>
        <p>AI for code testing and review.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Codium AI', 'Code Testing', 'Subscription', 'Code quality')">Learn More</button>
      </div>
      <div class="tool-card" data-category="coding">
        <h3>DeepCode</h3>
        <p>AI for code analysis and bugs.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('DeepCode', 'Code Analysis', 'Free and paid', 'Bug detection')">Learn More</button>
      </div>
      <div class="tool-card" data-category="marketing">
        <h3>AdCreative.ai</h3>
        <p>AI for ad creative generation.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('AdCreative.ai', 'Ad Creatives', 'Subscription', 'Ads, banners')">Learn More</button>
      </div>
      <div class="tool-card" data-category="marketing">
        <h3>HubSpot AI</h3>
        <p>AI-powered marketing campaigns.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('HubSpot AI', 'Marketing Campaigns', 'Free and paid', 'CRM, campaigns')">Learn More</button>
      </div>
      <div class="tool-card" data-category="marketing">
        <h3>Vista Social</h3>
        <p>AI for social media management.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Vista Social', 'Social Media', 'Subscription', 'Social scheduling')">Learn More</button>
      </div>
      <div class="tool-card" data-category="marketing">
        <h3>GoHighLevel</h3>
        <p>AI-driven marketing automation.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('GoHighLevel', 'Marketing Automation', 'Paid plans', 'CRM, automation')">Learn More</button>
      </div>
      <div class="tool-card" data-category="marketing">
        <h3>Repurpose</h3>
        <p>AI for content repurposing.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Repurpose', 'Content Repurposing', 'Subscription', 'Content reuse')">Learn More</button>
      </div>
      <div class="tool-card" data-category="marketing">
        <h3>Smartly.io</h3>
        <p>AI for digital advertising.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Smartly.io', 'Digital Ads', 'Paid plans', 'Ad campaigns')">Learn More</button>
      </div>
      <div class="tool-card" data-category="marketing">
        <h3>Hootsuite AI</h3>
        <p>AI-enhanced social media scheduling.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Hootsuite AI', 'Social Scheduling', 'Free and paid', 'Social media')">Learn More</button>
      </div>
      <div class="tool-card" data-category="marketing">
        <h3>Brand24</h3>
        <p>AI for social media monitoring.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Brand24', 'Social Monitoring', 'Subscription', 'Brand tracking')">Learn More</button>
      </div>
      <div class="tool-card" data-category="marketing">
        <h3>Sprout Social</h3>
        <p>AI-driven social analytics.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Sprout Social', 'Social Analytics', 'Paid plans', 'Social insights')">Learn More</button>
      </div>
      <div class="tool-card" data-category="marketing">
        <h3>Buffer AI</h3>
        <p>AI for social media content planning.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Buffer AI', 'Content Planning', 'Free and paid', 'Social posts')">Learn More</button>
      </div>
      <div class="tool-card" data-category="misc">
        <h3>Google Translate</h3>
        <p>AI-powered multilingual translation.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Google Translate', 'Translation', 'Free', 'Multilingual')">Learn More</button>
      </div>
      <div class="tool-card" data-category="misc">
        <h3>DeepL</h3>
        <p>Accurate AI translation tool.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('DeepL', 'Translation', 'Free and paid', 'Accurate translation')">Learn More</button>
      </div>
      <div class="tool-card" data-category="misc">
        <h3>Softr</h3>
        <p>No-code AI app builder.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Softr', 'No-Code Apps', 'Subscription', 'App development')">Learn More</button>
      </div>
      <div class="tool-card" data-category="misc">
        <h3>Hostinger AI</h3>
        <p>AI-powered website builder.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Hostinger AI', 'Website Builder', 'Paid plans', 'Websites')">Learn More</button>
      </div>
      <div class="tool-card" data-category="misc">
        <h3>Durabl</h3>
        <p>AI website builder with business tools.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Durabl', 'Business Websites', 'Subscription', 'Business sites')">Learn More</button>
      </div>
      <div class="tool-card" data-category="misc">
        <h3>GPTZero</h3>
        <p>AI plagiarism and content detection.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('GPTZero', 'Plagiarism Detection', 'Free and paid', 'Content verification')">Learn More</button>
      </div>
      <div class="tool-card" data-category="misc">
        <h3>Character.AI</h3>
        <p>AI chatbot for personalized interactions.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Character.AI', 'AI Chatbot', 'Free and paid', 'Personalized bots')">Learn More</button>
      </div>
      <div class="tool-card" data-category="misc">
        <h3>Poe</h3>
        <p>AI chatbot aggregator for custom bots.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Poe', 'Chatbot Aggregator', 'Free and paid', 'Custom bots')">Learn More</button>
      </div>
      <div class="tool-card" data-category="misc">
        <h3>Delphi AI</h3>
        <p>Personalized AI solutions.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Delphi AI', 'Personalized AI', 'Subscription', 'Custom AI')">Learn More</button>
      </div>
      <div class="tool-card" data-category="misc">
        <h3>Vidnoz AI</h3>
        <p>AI video creation with avatars.</p>
        <a href="https://example.com" target="_blank">Visit</a>
        <button onclick="showToolModal('Vidnoz AI', 'Video Avatars', 'Free and paid', 'Video creation')">Learn More</button>
      </div>
    </div>
    <div class="pagination" id="pagination"></div>
    <div class="modal" id="tool-modal">
      <div class="modal-content">
        <h3 id="modal-title"></h3>
        <p><strong>Type:</strong> <span id="modal-type"></span></p>
        <p><strong>Pricing:</strong> <span id="modal-pricing"></span></p>
        <p><strong>Use Cases:</strong> <span id="modal-use-cases"></span></p>
        <button onclick="document.getElementById('tool-modal').style.display='none'">Close</button>
      </div>
    </div>
  </section>

  <section id="blog" class="section">
    <h2>Blog</h2>
    <div class="blog-tags">
      <button class="blog-tag active" data-tag="all">All</button>
      <button class="blog-tag" data-tag="tutorials">Tutorials</button>
      <button class="blog-tag" data-tag="news">News</button>
      <button class="blog-tag" data-tag="reviews">Reviews</button>
      <button class="blog-tag" data-tag="ethics">Ethics</button>
    </div>
    <div class="blog-post" data-tags="news">
      <img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVR42mP8z8BQDwAEhQGAhKmMIQAAAABJRU5ErkJggg==" alt="Blog Post">
      <div class="content">
        <h3>The Future of AI in 2025</h3>
        <p>April 20, 2025 | 5 min read | Tags: News</p>
        <p>Explore how AI is transforming industries with cutting-edge tools.</p>
        <a href="#" class="cta-button">Read More</a>
      </div>
    </div>
    <div class="blog-post" data-tags="tutorials">
      <img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVR42mP8z8BQDwAEhQGAhKmMIQAAAABJRU5ErkJggg==" alt="Blog Post">
      <div class="content">
        <h3>How to Use Midjourney for Art</h3>
        <p>April 15, 2025 | 7 min read | Tags: Tutorials</p>
        <p>Step-by-step guide to creating stunning AI art.</p>
        <a href="#" class="cta-button">Read More</a>
      </div>
    </div>
    <div class="blog-post" data-tags="reviews">
      <img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVR42mP8z8BQDwAEhQGAhKmMIQAAAABJRU5ErkJggg==" alt="Blog Post">
      <div class="content">
        <h3>ChatGPT vs. Claude: A Comparison</h3>
        <p>April 10, 2025 | 6 min read | Tags: Reviews</p>
        <p>Which AI chatbot suits your needs?</p>
        <a href="#" class="cta-button">Read More</a>
      </div>
    </div>
    <div class="blog-post" data-tags="ethics">
      <img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVR42mP8z8BQDwAEhQGAhKmMIQAAAABJRU5ErkJggg==" alt="Blog Post">
      <div class="content">
        <h3>Ethics of AI in Creative Industries</h3>
        <p>April 5, 2025 | 8 min read | Tags: Ethics</p>
        <p>Navigating the moral landscape of AI-generated content.</p>
        <a href="#" class="cta-button">Read More</a>
      </div>
    </div>
    <div class="blog-post" data-tags="tutorials">
      <img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVR42mP8z8BQDwAEhQGAhKmMIQAAAABJRU5ErkJggg==" alt="Blog Post">
      <div class="content">
        <h3>Getting Started with RunwayML</h3>
        <p>March 30, 2025 | 5 min read | Tags: Tutorials</p>
        <p>Learn video editing with AI in this beginner guide.</p>
        <a href="#" class="cta-button">Read More</a>
      </div>
    </div>
    <div class="blog-post" data-tags="news">
      <img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVR42mP8z8BQDwAEhQGAhKmMIQAAAABJRU5ErkJggg==" alt="Blog Post">
      <div class="content">
        <h3>AI Advancements in 3D Modeling</h3>
        <p>March 25, 2025 | 4 min read | Tags: News</p>
        <p>New tools revolutionizing 3D asset creation.</p>
        <a href="#" class="cta-button">Read More</a>
      </div>
    </div>
    <div class="blog-post" data-tags="reviews">
      <img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVR42mP8z8BQDwAEhQGAhKmMIQAAAABJRU5ErkJggg==" alt="Blog Post">
      <div class="content">
        <h3>Notion AI: Productivity Boost?</h3>
        <p>March 20, 2025 | 5 min read | Tags: Reviews</p>
        <p>Our take on Notion’s AI features.</p>
        <a href="#" class="cta-button">Read More</a>
      </div>
    </div>
    <div class="blog-post" data-tags="tutorials">
      <img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVR42mP8z8BQDwAEhQGAhKmMIQAAAABJRU5ErkJggg==" alt="Blog Post">
      <div class="content">
        <h3>Using GitHub Copilot Effectively</h3>
        <p>March 15, 2025 | 6 min read | Tags: Tutorials</p>
        <p>Tips for coding faster with AI.</p>
        <a href="#" class="cta-button">Read More</a>
      </div>
    </div>
    <div class="blog-post" data-tags="ethics">
      <img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVR42mP8z8BQDwAEhQGAhKmMIQAAAABJRU5ErkJggg==" alt="Blog Post">
      <div class="content">
        <h3>AI Bias and Fairness</h3>
        <p>March 10, 2025 | 7 min read | Tags: Ethics</p>
        <p>Addressing bias in AI algorithms.</p>
        <a href="#" class="cta-button">Read More</a>
      </div>
    </div>
    <div class="blog-post" data-tags="news">
      <img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVR42m
      <div class="blog-post" data-tags="reviews">
      <img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVR42mP8z8BQDwAEhQGAhKmMIQAAAABJRU5ErkJggg==" alt="Blog Post">
      <div class="content">
        <h3>Synthesia Review: AI Video Creation</h3>
        <p>March 5, 2025 | 5 min read | Tags: Reviews</p>
        <p>Is Synthesia the best for AI video production?</p>
        <a href="#" class="cta-button">Read More</a>
      </div>
    </div>
    <div class="newsletter">
      <h3>Stay Updated</h3>
      <p>Subscribe to our newsletter for the latest AI trends and tool updates.</p>
      <form onsubmit="event.preventDefault(); alert('Subscribed!')">
        <input type="email" placeholder="Enter your email" required aria-label="Email for newsletter">
        <button type="submit" class="cta-button">Subscribe</button>
      </form>
    </div>
  </section>

  <section id="about" class="section about">
    <h2>About InnovateX</h2>
    <p>InnovateX is your ultimate hub for discovering AI tools that empower creativity, productivity, and innovation. Founded in 2023, our mission is to curate and share the best AI solutions for professionals, creatives, and enthusiasts.</p>
    <div class="team">
      <h3>Our Team</h3>
      <div class="team-member">
        <h4>SUTANTU DATTA</h4>
        <p>CEO & Founder - Passionate about AI's potential to transform industries.</p>
      </div>
      <div class="team-member">
        <h4>Bob Lee</h4>
        <p>CTO - Expert in AI and software development.</p>
      </div>
      <div class="team-member">
        <h4>Sara Kim</h4>
        <p>Content Lead - Curates insights on AI trends.</p>
      </div>
    </div>
    <div class="timeline">
      <h3>Our Journey</h3>
      <div class="timeline-item">
        <h4>2023: Founded</h4>
        <p>InnovateX launched with a vision to democratize AI tools.</p>
      </div>
      <div class="timeline-item">
        <h4>2024: 50K Users</h4>
        <p>Reached a milestone of 50,000 users exploring our platform.</p>
      </div>
      <div class="timeline-item">
        <h4>2025: 100+ Tools</h4>
        <p>Curated over 100 AI tools across 10+ categories.</p>
      </div>
    </div>
    <div class="partners">
      <h3>Our Partners</h3>
      <div class="partner">
        <h4>TechCorp</h4>
        <p>Collaborating on AI research and tool integration.</p>
      </div>
      <div class="partner">
        <h4>CreativeLabs</h4>
        <p>Partnering to advance AI-driven creative solutions.</p>
      </div>
    </div>
  </section>

  <section id="contact" class="section contact">
    <h2>Contact Us</h2>
    <p>Have questions or feedback? Reach out to us!</p>
    <form onsubmit="event.preventDefault(); alert('Message sent!')">
      <input type="text" placeholder="Your Name" required aria-label="Your name">
      <input type="email" placeholder="Your Email" required aria-label="Your email">
      <textarea placeholder="Your Message" rows="5" required aria-label="Your message"></textarea>
      <button type="submit" class="cta-button">Send Message</button>
    </form>
    <div class="contact-info">
      <h3>Contact Information</h3>
      <p>Email: support@innovatex.com</p>
      <p>Phone: +1 (555) 123-4567</p>
      <p>Address: 123 AI Street, Tech City, TX 75001</p>
    </div>
    <div class="faq">
      <h3>Frequently Asked Questions</h3>
      <details>
        <summary>How do I submit a tool?</summary>
        <p>Contact us via the form above with tool details.</p>
      </details>
      <details>
        <summary>Is InnovateX free?</summary>
        <p>Yes, our platform is free to explore!</p>
      </details>
      <details>
        <summary>Can I advertise with you?</summary>
        <p>Email us at support@innovatex.com for partnership inquiries.</p>
      </details>
    </div>
    <div class="map">
      <h3>Find Us</h3>
      <p><iframe src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3151.835434509374!2d144.9537363153167!3d-37.81627927975171!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x6ad642af0f11fd81%3A0xf577d9c6a6a3f1a7!2s123%20Tech%20St%2C%20Melbourne%20VIC%203001%2C%20Australia!5e0!3m2!1sen!2sus!4v1631234567890!5m2!1sen!2sus" width="100%" height="300" style="border:0;" allowfullscreen="" loading="lazy"></iframe></p>
    </div>
  </section>

  <footer role="contentinfo">
    <div class="logo">InnovateX</div>
    <div class="quick-links">
      <h3>Quick Links</h3>
      <a href="#" data-section="home">Home</a>
      <a href="#" data-section="tools">Tools</a>
      <a href="#" data-section="blog">Blog</a>
      <a href="#" data-section="about">About Us</a>
      <a href="#" data-section="contact">Contact</a>
    </div>
    <div class="social">
      <h3>Follow Us</h3>
      <a href="https://x.com" target="_blank" aria-label="Follow us on X"><i class="fab fa-x"></i></a>
      <a href="https://codepen.io" target="_blank" aria-label="Follow us on CodePen"><i class="fab fa-codepen"></i></a>
      <a href="https://github.com" target="_blank" aria-label="Follow us on GitHub"><i class="fab fa-github"></i></a>
    </div>
    <button class="back-to-top" onclick="window.scrollTo({top: 0, behavior: 'smooth'})">Back to Top</button>
  </footer>

  <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
  <script>
    // Three.js 3D Background
    const scene = new THREE.Scene();
    const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
    const renderer = new THREE.WebGLRenderer({ canvas: document.createElement('canvas'), alpha: true });
    document.body.appendChild(renderer.domElement);
    renderer.domElement.style.position = 'fixed';
    renderer.domElement.style.top = '0';
    renderer.domElement.style.left = '0';
    renderer.domElement.style.zIndex = '-1';

    const geometry = new THREE.SphereGeometry(0.5, 32, 32);
    const material = new THREE.MeshBasicMaterial({ color: 0x4CAF50, wireframe: true });
    const spheres = [];
    for (let i = 0; i < 50; i++) {
      const sphere = new THREE.Mesh(geometry, material);
      sphere.position.set(
        Math.random() * 20 - 10,
        Math.random() * 20 - 10,
        Math.random() * 20 - 10
      );
      spheres.push(sphere);
      scene.add(sphere);
    }

    camera.position.z = 15;

    function animate() {
      requestAnimationFrame(animate);
      spheres.forEach(sphere => {
        sphere.rotation.x += 0.01;
        sphere.rotation.y += 0.01;
        sphere.position.z += Math.sin(Date.now() * 0.001 + sphere.position.x) * 0.05;
        if (sphere.position.z > 10) sphere.position.z = -10;
      });
      renderer.render(scene, camera);
    }

    function resizeCanvas() {
      renderer.setSize(window.innerWidth, window.innerHeight);
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
    }
    window.addEventListener('resize', resizeCanvas);
    resizeCanvas();
    animate();

    // Navigation
    const navLinks = document.querySelectorAll('.nav-link');
    const sections = document.querySelectorAll('.section');
    const hamburger = document.querySelector('.hamburger');
    const navMenu = document.querySelector('.nav-links');

    function showSection(sectionId) {
      sections.forEach(section => section.classList.remove('active'));
      document.getElementById(sectionId).classList.add('active');
      navLinks.forEach(link => link.classList.remove('active'));
      document.querySelector(`[data-section="${sectionId}"]`).classList.add('active');
      navMenu.classList.remove('active');
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    navLinks.forEach(link => {
      link.addEventListener('click', (e) => {
        e.preventDefault();
        showSection(link.dataset.section);
      });
    });

    hamburger.addEventListener('click', () => {
      navMenu.classList.toggle('active');
      hamburger.textContent = navMenu.classList.contains('active') ? '✖' : '☰';
    });

    // Tool Search
    const toolSearch = document.getElementById('tool-search');
    const toolGrid = document.getElementById('tool-grid');
    const toolCards = toolGrid.querySelectorAll('.tool-card');

    toolSearch.addEventListener('input', () => {
      const query = toolSearch.value.toLowerCase();
      toolCards.forEach(card => {
        const title = card.querySelector('h3').textContent.toLowerCase();
        const desc = card.querySelector('p').textContent.toLowerCase();
        card.style.display = title.includes(query) || desc.includes(query) ? 'block' : 'none';
      });
      updatePagination();
    });

    // Tool Filters
    const filters = document.querySelectorAll('.filter');
    const categoryIntros = document.querySelectorAll('.category-intro');

    filters.forEach(filter => {
      filter.addEventListener('click', () => {
        const category = filter.dataset.category;
        filters.forEach(f => f.classList.remove('active'));
        filter.classList.add('active');
        categoryIntros.forEach(intro => intro.classList.remove('active'));
        if (category !== 'all') {
          document.querySelector(`.category-intro[data-category="${category}"]`).classList.add('active');
        }
        toolCards.forEach(card => {
          card.style.display = category === 'all' || card.dataset.category === category ? 'block' : 'none';
        });
        currentPage = 1;
        updatePagination();
      });
    });

    // Pagination
    let currentPage = 1;
    const toolsPerPage = 12;

    function updatePagination() {
      const visibleTools = Array.from(toolCards).filter(card => card.style.display !== 'none');
      const totalPages = Math.ceil(visibleTools.length / toolsPerPage);
      const pagination = document.getElementById('pagination');
      pagination.innerHTML = '';

      visibleTools.forEach((tool, index) => {
        tool.style.display = index >= (currentPage - 1) * toolsPerPage && index < currentPage * toolsPerPage ? 'block' : 'none';
      });

      for (let i = 1; i <= totalPages; i++) {
        const button = document.createElement('button');
        button.textContent = i;
        button.classList.toggle('active', i === currentPage);
        button.addEventListener('click', () => {
          currentPage = i;
          updatePagination();
        });
        pagination.appendChild(button);
      }
    }

    updatePagination();

    // Tool Modal
    function showToolModal(title, type, pricing, useCases) {
      document.getElementById('modal-title').textContent = title;
      document.getElementById('modal-type').textContent = type;
      document.getElementById('modal-pricing').textContent = pricing;
      document.getElementById('modal-use-cases').textContent = useCases;
      document.getElementById('tool-modal').style.display = 'flex';
    }

    // Blog Filters
    const blogTags = document.querySelectorAll('.blog-tag');
    const blogPosts = document.querySelectorAll('.blog-post');

    blogTags.forEach(tag => {
      tag.addEventListener('click', () => {
        const tagValue = tag.dataset.tag;
        blogTags.forEach(t => t.classList.remove('active'));
        tag.classList.add('active');
        blogPosts.forEach(post => {
          post.style.display = tagValue === 'all' || post.dataset.tags === tagValue ? 'flex' : 'none';
        });
      });
    });

    // Scroll Animations
    const observer = new IntersectionObserver(entries => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          entry.target.style.animation = 'fadeIn 0.5s forwards';
        }
      });
    }, { threshold: 0.1 });

    document.querySelectorAll('.tool-card, .blog-post, .category-card, .testimonial, .banner-item, .team-member, .timeline-item, .partner').forEach(el => observer.observe(el));
  </script>
</body>
</html>

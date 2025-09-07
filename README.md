<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CreativeKit Pro - All-in-One Creative Suite</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --primary: #6c5ce7;
            --secondary: #a29bfe;
            --accent: #00cec9;
            --text: #f5f6fa;
            --dark-bg: #0f0f13;
            --card-bg: #1a1a24;
            --card-hover: #232332;
            --success: #00b894;
            --warning: #fdcb6e;
            --danger: #d63031;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background-color: var(--dark-bg);
            color: var(--text);
            line-height: 1.6;
        }
        
        .container {
            width: 100%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }
        
        /* Header Styles */
        header {
            background-color: rgba(15, 15, 19, 0.9);
            backdrop-filter: blur(10px);
            position: fixed;
            width: 100%;
            z-index: 1000;
            padding: 15px 0;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }
        
        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .logo {
            display: flex;
            align-items: center;
            gap: 10px;
            font-size: 24px;
            font-weight: 700;
            color: var(--text);
        }
        
        .logo i {
            color: var(--primary);
        }
        
        nav ul {
            display: flex;
            list-style: none;
            gap: 30px;
        }
        
        nav a {
            color: var(--text);
            text-decoration: none;
            font-weight: 500;
            transition: color 0.3s;
        }
        
        nav a:hover {
            color: var(--primary);
        }
        
        .auth-buttons {
            display: flex;
            gap: 15px;
        }
        
        .btn {
            padding: 10px 20px;
            border-radius: 30px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s;
            border: none;
        }
        
        .btn-outline {
            background: transparent;
            border: 2px solid var(--primary);
            color: var(--primary);
        }
        
        .btn-primary {
            background: var(--primary);
            color: white;
        }
        
        .btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(108, 92, 231, 0.4);
        }
        
        /* Hero Section */
        .hero {
            padding: 150px 0 100px;
            text-align: center;
            background: linear-gradient(180deg, var(--dark-bg) 0%, #070709 100%);
        }
        
        .hero h1 {
            font-size: 3.5rem;
            margin-bottom: 20px;
            background: linear-gradient(90deg, var(--primary), var(--accent));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        
        .hero p {
            font-size: 1.2rem;
            max-width: 700px;
            margin: 0 auto 40px;
            color: #b2b2b2;
        }
        
        /* Tools Section */
        .section-title {
            text-align: center;
            margin-bottom: 60px;
            font-size: 2.5rem;
        }
        
        .section-title span {
            color: var(--primary);
        }
        
        .tools {
            padding: 80px 0;
        }
        
        .tools-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
        }
        
        .tool-card {
            background: var(--card-bg);
            border-radius: 15px;
            padding: 30px;
            text-align: center;
            transition: transform 0.3s, background 0.3s;
            border: 1px solid rgba(255, 255, 255, 0.05);
        }
        
        .tool-card:hover {
            transform: translateY(-10px);
            background: var(--card-hover);
        }
        
        .tool-icon {
            width: 80px;
            height: 80px;
            background: linear-gradient(45deg, var(--primary), var(--secondary));
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto 20px;
            font-size: 30px;
        }
        
        .tool-card h3 {
            font-size: 1.5rem;
            margin-bottom: 15px;
        }
        
        .tool-card p {
            color: #b2b2b2;
            margin-bottom: 20px;
        }
        
        /* Pricing Section */
        .pricing {
            padding: 80px 0;
            background: linear-gradient(180deg, #070709 0%, var(--dark-bg) 100%);
        }
        
        .pricing-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
            margin-top: 50px;
        }
        
        .pricing-card {
            background: var(--card-bg);
            border-radius: 15px;
            padding: 40px 30px;
            text-align: center;
            transition: transform 0.3s;
            border: 1px solid rgba(255, 255, 255, 0.05);
            position: relative;
            overflow: hidden;
        }
        
        .pricing-card.popular {
            border-color: var(--primary);
            transform: scale(1.05);
        }
        
        .pricing-card.popular::before {
            content: 'MOST POPULAR';
            position: absolute;
            top: 0;
            right: 0;
            background: var(--primary);
            padding: 5px 15px;
            font-size: 12px;
            font-weight: 700;
        }
        
        .price {
            font-size: 3rem;
            font-weight: 700;
            margin: 20px 0;
            color: var(--text);
        }
        
        .price span {
            font-size: 1rem;
            color: #b2b2b2;
        }
        
        .pricing-features {
            list-style: none;
            margin: 20px 0;
            text-align: left;
        }
        
        .pricing-features li {
            padding: 10px 0;
            border-bottom: 1px solid rgba(255, 255, 255, 0.05);
        }
        
        .pricing-features li i {
            color: var(--success);
            margin-right: 10px;
        }
        
        /* Testimonials */
        .testimonials {
            padding: 80px 0;
        }
        
        .testimonial-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
        }
        
        .testimonial-card {
            background: var(--card-bg);
            border-radius: 15px;
            padding: 30px;
            border: 1px solid rgba(255, 255, 255, 0.05);
        }
        
        .testimonial-content {
            margin-bottom: 20px;
            font-style: italic;
        }
        
        .testimonial-author {
            display: flex;
            align-items: center;
            gap: 15px;
        }
        
        .author-avatar {
            width: 50px;
            height: 50px;
            border-radius: 50%;
            background: linear-gradient(45deg, var(--primary), var(--accent));
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
        }
        
        /* Footer */
        footer {
            background: #070709;
            padding: 60px 0 30px;
            border-top: 1px solid rgba(255, 255, 255, 0.05);
        }
        
        .footer-content {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 40px;
            margin-bottom: 40px;
        }
        
        .footer-column h3 {
            font-size: 1.2rem;
            margin-bottom: 20px;
            color: var(--primary);
        }
        
        .footer-column ul {
            list-style: none;
        }
        
        .footer-column ul li {
            margin-bottom: 10px;
        }
        
        .footer-column a {
            color: #b2b2b2;
            text-decoration: none;
            transition: color 0.3s;
        }
        
        .footer-column a:hover {
            color: var(--primary);
        }
        
        .copyright {
            text-align: center;
            padding-top: 30px;
            border-top: 1px solid rgba(255, 255, 255, 0.05);
            color: #b2b2b2;
        }
        
        /* Responsive Design */
        @media (max-width: 768px) {
            .header-content {
                flex-direction: column;
                gap: 20px;
            }
            
            nav ul {
                gap: 15px;
                flex-wrap: wrap;
                justify-content: center;
            }
            
            .hero h1 {
                font-size: 2.5rem;
            }
            
            .pricing-card.popular {
                transform: scale(1);
            }
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <div class="container header-content">
            <div class="logo">
                <i class="fas fa-palette"></i>
                <span>CreativeKit Pro</span>
            </div>
            <nav>
                <ul>
                    <li><a href="#">Home</a></li>
                    <li><a href="#">Tools</a></li>
                    <li><a href="#">Pricing</a></li>
                    <li><a href="#">Testimonials</a></li>
                    <li><a href="#">Contact</a></li>
                </ul>
            </nav>
            <div class="auth-buttons">
                <button class="btn btn-outline">Login</button>
                <button class="btn btn-primary">Sign Up</button>
            </div>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero">
        <div class="container">
            <h1>All-In-One Creative Suite for Professionals</h1>
            <p>Powerful image processing, generation, and SEO tools in one platform. Boost your productivity with our AI-powered solutions.</p>
            <button class="btn btn-primary">Get Started for Free</button>
        </div>
    </section>

    <!-- Tools Section -->
    <section class="tools">
        <div class="container">
            <h2 class="section-title">Our <span>Powerful Tools</span></h2>
            <div class="tools-grid">
                <div class="tool-card">
                    <div class="tool-icon">
                        <i class="fas fa-compress-arrows-alt"></i>
                    </div>
                    <h3>Image Compressor</h3>
                    <p>Reduce image size without losing quality. Optimize your website loading speed.</p>
                    <button class="btn btn-outline">Use Tool</button>
                </div>
                
                <div class="tool-card">
                    <div class="tool-icon">
                        <i class="fas fa-magic"></i>
                    </div>
                    <h3>Image Generator</h3>
                    <p>Create stunning images from text prompts using advanced AI technology.</p>
                    <button class="btn btn-outline">Use Tool</button>
                </div>
                
                <div class="tool-card">
                    <div class="tool-icon">
                        <i class="fas fa-cut"></i>
                    </div>
                    <h3>Background Remover</h3>
                    <p>Remove image backgrounds automatically with perfect precision.</p>
                    <button class="btn btn-outline">Use Tool</button>
                </div>
                
                <div class="tool-card">
                    <div class="tool-icon">
                        <i class="fab fa-youtube"></i>
                    </div>
                    <h3>YouTube SEO</h3>
                    <p>Generate SEO-friendly titles, descriptions, and tags for your YouTube videos.</p>
                    <button class="btn btn-outline">Use Tool</button>
                </div>
                
                <div class="tool-card">
                    <div class="tool-icon">
                        <i class="fas fa-search"></i>
                    </div>
                    <h3>SEO Analyzer</h3>
                    <p>Optimize your content for search engines with our advanced analysis tools.</p>
                    <button class="btn btn-outline">Use Tool</button>
                </div>
                
                <div class="tool-card">
                    <div class="tool-icon">
                        <i class="fas fa-brain"></i>
                    </div>
                    <h3>AI Assistant</h3>
                    <p>Powered by Gemini API for intelligent content generation and suggestions.</p>
                    <button class="btn btn-outline">Use Tool</button>
                </div>
            </div>
        </div>
    </section>

    <!-- Pricing Section -->
    <section class="pricing">
        <div class="container">
            <h2 class="section-title">Affordable <span>Pricing Plans</span></h2>
            <div class="pricing-grid">
                <div class="pricing-card">
                    <h3>Basic</h3>
                    <div class="price">₹29 <span>/month</span></div>
                    <p>Perfect for beginners and small projects</p>
                    <ul class="pricing-features">
                        <li><i class="fas fa-check"></i> 100 Image Compressions</li>
                        <li><i class="fas fa-check"></i> 50 AI Generations</li>
                        <li><i class="fas fa-check"></i> Basic Background Removal</li>
                        <li><i class="fas fa-check"></i> 10 YouTube SEO Analyses</li>
                        <li><i class="fas fa-times"></i> No Priority Support</li>
                    </ul>
                    <button class="btn btn-outline">Get Started</button>
                </div>
                
                <div class="pricing-card popular">
                    <h3>Premium</h3>
                    <div class="price">₹49 <span>/month</span></div>
                    <p>Ideal for content creators and marketers</p>
                    <ul class="pricing-features">
                        <li><i class="fas fa-check"></i> 500 Image Compressions</li>
                        <li><i class="fas fa-check"></i> 200 AI Generations</li>
                        <li><i class="fas fa-check"></i> Advanced Background Removal</li>
                        <li><i class="fas fa-check"></i> 50 YouTube SEO Analyses</li>
                        <li><i class="fas fa-check"></i> Priority Email Support</li>
                    </ul>
                    <button class="btn btn-primary">Get Started</button>
                </div>
                
                <div class="pricing-card">
                    <h3>Max</h3>
                    <div class="price">₹199 <span>/month</span></div>
                    <p>For agencies and high-volume users</p>
                    <ul class="pricing-features">
                        <li><i class="fas fa-check"></i> Unlimited Image Compressions</li>
                        <li><i class="fas fa-check"></i> Unlimited AI Generations</li>
                        <li><i class="fas fa-check"></i> Premium Background Removal</li>
                        <li><i class="fas fa-check"></i> Unlimited YouTube SEO Analyses</li>
                        <li><i class="fas fa-check"></i> 24/7 Priority Support</li>
                    </ul>
                    <button class="btn btn-outline">Get Started</button>
                </div>
            </div>
        </div>
    </section>

    <!-- Testimonials Section -->
    <section class="testimonials">
        <div class="container">
            <h2 class="section-title">What Our <span>Users Say</span></h2>
            <div class="testimonial-grid">
                <div class="testimonial-card">
                    <div class="testimonial-content">
                        "This platform has transformed my content creation workflow. The image tools are incredible and the YouTube SEO has doubled my views!"
                    </div>
                    <div class="testimonial-author">
                        <div class="author-avatar">RP</div>
                        <div>
                            <h4>Raj Patel</h4>
                            <p>Content Creator</p>
                        </div>
                    </div>
                </div>
                
                <div class="testimonial-card">
                    <div class="testimonial-content">
                        "The value for money is exceptional. I've tried several tools, but none compare to CreativeKit Pro. The background removal is magical!"
                    </div>
                    <div class="testimonial-author">
                        <div class="author-avatar">SM</div>
                        <div>
                            <h4>Priya Sharma</h4>
                            <p>Graphic Designer</p>
                        </div>
                    </div>
                </div>
                
                <div class="testimonial-card">
                    <div class="testimonial-content">
                        "As a digital marketing agency, we rely on CreativeKit Pro for all our image and SEO needs. The Gemini AI integration is a game-changer!"
                    </div>
                    <div class="testimonial-author">
                        <div class="author-avatar">AK</div>
                        <div>
                            <h4>Amit Kumar</h4>
                            <p>Marketing Director</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="footer-column">
                    <h3>CreativeKit Pro</h3>
                    <p>All-in-one creative suite for professionals. Powered by AI technology.</p>
                </div>
                
                <div class="footer-column">
                    <h3>Tools</h3>
                    <ul>
                        <li><a href="#">Image Compressor</a></li>
                        <li><a href="#">Image Generator</a></li>
                        <li><a href="#">Background Remover</a></li>
                        <li><a href="#">YouTube SEO</a></li>
                    </ul>
                </div>
                
                <div class="footer-column">
                    <h3>Company</h3>
                    <ul>
                        <li><a href="#">About Us</a></li>
                        <li><a href="#">Contact</a></li>
                        <li><a href="#">Privacy Policy</a></li>
                        <li><a href="#">Terms of Service</a></li>
                    </ul>
                </div>
                
                <div class="footer-column">
                    <h3>Connect With Us</h3>
                    <ul>
                        <li><a href="#"><i class="fab fa-twitter"></i> Twitter</a></li>
                        <li><a href="#"><i class="fab fa-facebook"></i> Facebook</a></li>
                        <li><a href="#"><i class="fab fa-instagram"></i> Instagram</a></li>
                        <li><a href="#"><i class="fab fa-youtube"></i> YouTube</a></li>
                    </ul>
                </div>
            </div>
            
            <div class="copyright">
                <p>&copy; 2023 CreativeKit Pro. All rights reserved.</p>
            </div>
        </div>
    </footer>

    <script>
        // Simple animation for page elements
        document.addEventListener('DOMContentLoaded', function() {
            const animatedElements = document.querySelectorAll('.tool-card, .pricing-card, .testimonial-card');
            
            animatedElements.forEach(element => {
                element.style.opacity = '0';
                element.style.transform = 'translateY(20px)';
                element.style.transition = 'opacity 0.5s ease, transform 0.5s ease';
            });
            
            setTimeout(() => {
                animatedElements.forEach((element, index) => {
                    setTimeout(() => {
                        element.style.opacity = '1';
                        element.style.transform = 'translateY(0)';
                    }, 100 * index);
                });
            }, 500);
            
            // Button hover effects
            const buttons = document.querySelectorAll('.btn');
            buttons.forEach(button => {
                button.addEventListener('mouseenter', function() {
                    this.style.transform = 'translateY(-3px)';
                });
                
                button.addEventListener('mouseleave', function() {
                    this.style.transform = 'translateY(0)';
                });
            });
        });
    </script>
</body>
</html>

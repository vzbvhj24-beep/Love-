# Love-
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Modern Dual Layout Website</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background: linear-gradient(135deg, #1a2a6c, #b21f1f, #1a2a6c);
            color: #fff;
            min-height: 100vh;
            padding: 20px;
        }

        .container {
            display: flex;
            flex-direction: column;
            gap: 30px;
            max-width: 1400px;
            margin: 0 auto;
        }

        header {
            text-align: center;
            padding: 30px;
            background: rgba(0, 0, 0, 0.4);
            border-radius: 15px;
            backdrop-filter: blur(10px);
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
        }

        h1 {
            font-size: 3.5rem;
            margin-bottom: 10px;
            text-shadow: 0 2px 10px rgba(0, 0, 0, 0.5);
            background: linear-gradient(to right, #ff7e5f, #feb47b);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .subtitle {
            font-size: 1.2rem;
            opacity: 0.9;
            max-width: 600px;
            margin: 0 auto;
        }

        .dual-layout {
            display: flex;
            gap: 30px;
            flex-wrap: wrap;
        }

        .panel {
            flex: 1;
            min-width: 300px;
            height: 500px;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 15px;
            padding: 25px;
            backdrop-filter: blur(10px);
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
            display: flex;
            flex-direction: column;
            overflow: hidden;
            position: relative;
        }

        .panel-title {
            font-size: 1.8rem;
            margin-bottom: 20px;
            padding-bottom: 15px;
            border-bottom: 2px solid rgba(255, 255, 255, 0.2);
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .content {
            flex: 1;
            overflow-y: auto;
            padding-right: 10px;
        }

        .content::-webkit-scrollbar {
            width: 8px;
        }

        .content::-webkit-scrollbar-track {
            background: rgba(255, 255, 255, 0.1);
            border-radius: 10px;
        }

        .content::-webkit-scrollbar-thumb {
            background: rgba(255, 255, 255, 0.3);
            border-radius: 10px;
        }

        .card {
            background: rgba(255, 255, 255, 0.15);
            border-radius: 10px;
            padding: 15px;
            margin-bottom: 15px;
            transition: transform 0.3s ease, background 0.3s ease;
            border: 1px solid rgba(255, 255, 255, 0.1);
        }

        .card:hover {
            transform: translateY(-5px);
            background: rgba(255, 255, 255, 0.25);
        }

        .card h3 {
            color: #ffb347;
            margin-bottom: 8px;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .features {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
            gap: 15px;
            margin-top: 20px;
        }

        .feature {
            background: rgba(255, 255, 255, 0.1);
            padding: 15px;
            border-radius: 10px;
            text-align: center;
            transition: all 0.3s ease;
        }

        .feature:hover {
            background: rgba(255, 255, 255, 0.2);
            transform: scale(1.05);
        }

        .stats {
            display: flex;
            justify-content: space-around;
            margin-top: 20px;
            flex-wrap: wrap;
            gap: 15px;
        }

        .stat {
            text-align: center;
            background: rgba(0, 0, 0, 0.3);
            padding: 15px;
            border-radius: 10px;
            min-width: 100px;
        }

        .stat-value {
            font-size: 2rem;
            font-weight: bold;
            color: #7bff00;
        }

        .stat-label {
            font-size: 0.9rem;
            opacity: 0.8;
        }

        footer {
            text-align: center;
            padding: 20px;
            background: rgba(0, 0, 0, 0.4);
            border-radius: 15px;
            margin-top: 20px;
            backdrop-filter: blur(10px);
        }

        .floating {
            position: absolute;
            border-radius: 50%;
            background: rgba(255, 255, 255, 0.1);
            animation: float 8s infinite ease-in-out;
        }

        @keyframes float {
            0%, 100% { transform: translateY(0) rotate(0deg); }
            50% { transform: translateY(-20px) rotate(180deg); }
        }

        @media (max-width: 768px) {
            .dual-layout {
                flex-direction: column;
            }
            
            h1 {
                font-size: 2.5rem;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>Dual Layout Experience</h1>
            <p class="subtitle">A modern website with two synchronized panels offering different perspectives on the same content</p>
        </header>

        <div class="dual-layout">
            <div class="panel">
                <h2 class="panel-title">📊 Data Panel</h2>
                <div class="content">
                    <div class="card">
                        <h3>📈 Performance Metrics</h3>
                        <p>Real-time analytics dashboard showing key performance indicators and trends</p>
                    </div>
                    <div class="card">
                        <h3>🔍 Data Insights</h3>
                        <p>Deep analysis of user behavior patterns and engagement metrics</p>
                    </div>
                    <div class="card">
                        <h3>⚙️ System Health</h3>
                        <p>Monitoring system resources, uptime, and operational efficiency</p>
                    </div>
                    <div class="card">
                        <h3>🌐 Global Reach</h3>
                        <p>Geographic distribution of users and market penetration data</p>
                    </div>
                    
                    <div class="stats">
                        <div class="stat">
                            <div class="stat-value">98%</div>
                            <div class="stat-label">Uptime</div>
                        </div>
                        <div class="stat">
                            <div class="stat-value">2.4s</div>
                            <div class="stat-label">Response</div>
                        </div>
                        <div class="stat">
                            <div class="stat-value">1.2M</div>
                            <div class="stat-label">Users</div>
                        </div>
                    </div>
                </div>
            </div>

            <div class="panel">
                <h2 class="panel-title">🎨 Design Panel</h2>
                <div class="content">
                    <div class="card">
                        <h3>🎨 Visual Concepts</h3>
                        <p>Creative design mockups and visual prototypes for new features</p>
                    </div>
                    <div class="card">
                        <h3>📱 UI/UX Design</h3>
                        <p>User interface improvements and experience optimization</p>
                    </div>
                    <div class="card">
                        <h3>🌈 Color Theory</h3>
                        <p>Harmonious color palettes and visual accessibility considerations</p>
                    </div>
                    <div class="card">
                        <h3>📐 Layout Principles</h3>
                        <p>Grid systems and responsive design frameworks</p>
                    </div>
                    
                    <div class="features">
                        <div class="feature">Responsive</div>
                        <div class="feature">Accessible</div>
                        <div class="feature">Modern</div>
                        <div class="feature">Interactive</div>
                    </div>
                </div>
            </div>
        </div>

        <footer>
            <p>Dual Layout Website | Created with Modern Web Technologies | © 2025</p>
        </footer>
    </div>

    <script>
        // Create floating elements for visual effect
        document.addEventListener('DOMContentLoaded', function() {
            const panels = document.querySelectorAll('.panel');
            
            panels.forEach(panel => {
                for (let i = 0; i < 5; i++) {
                    const floating = document.createElement('div');
                    floating.classList.add('floating');
                    
                    // Random properties for each floating element
                    const size = Math.random() * 60 + 20;
                    const posX = Math.random() * 80 + 10;
                    const posY = Math.random() * 80 + 10;
                    const delay = Math.random() * 5;
                    
                    floating.style.width = `${size}px`;
                    floating.style.height = `${size}px`;
                    floating.style.left = `${posX}%`;
                    floating.style.top = `${posY}%`;
                    floating.style.animationDelay = `${delay}s`;
                    
                    panel.appendChild(floating);
                }
            });
            
            // Synchronize scrolling between panels
            const panel1 = document.querySelector('.panel:nth-child(1) .content');
            const panel2 = document.querySelector('.panel:nth-child(2) .content');
            
            panel1.addEventListener('scroll', function() {
                panel2.scrollTop = panel1.scrollTop;
            });
            
            panel2.addEventListener('scroll', function() {
                panel1.scrollTop = panel2.scrollTop;
            });
        });
    </script>
</body>
</html>



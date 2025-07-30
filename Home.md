Welcome to the Complete-Multi-Role-Alcohol-Delivery-Ecosystem wiki!
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>LiquorLink Pro - Complete Alcohol Delivery Platform</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --primary-color: #4f46e5;
            --secondary-color: #7c3aed;
            --success-color: #10b981;
            --warning-color: #f59e0b;
            --danger-color: #ef4444;
            --dark-color: #1e293b;
            --light-color: #f8fafc;
            --border-color: #e2e8f0;
            --text-muted: #64748b;
            --shadow: 0 10px 25px rgba(0,0,0,0.1);
            --shadow-lg: 0 20px 40px rgba(0,0,0,0.15);
        }

        body {
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 50%, #f093fb 100%);
            min-height: 100vh;
            color: var(--dark-color);
            line-height: 1.6;
        }

        .container {
            max-width: 1400px;
            margin: 0 auto;
            padding: 20px;
        }

        .header {
            text-align: center;
            color: white;
            margin-bottom: 40px;
            position: relative;
        }

        .header::before {
            content: '';
            position: absolute;
            top: -20px;
            left: 50%;
            transform: translateX(-50%);
            width: 100px;
            height: 4px;
            background: linear-gradient(90deg, #fff, transparent);
            border-radius: 2px;
        }

        .header h1 {
            font-size: 3rem;
            margin-bottom: 15px;
            text-shadow: 2px 2px 8px rgba(0,0,0,0.3);
            font-weight: 800;
            letter-spacing: -1px;
        }

        .header p {
            font-size: 1.2rem;
            opacity: 0.95;
            font-weight: 300;
        }

        .header .subtitle {
            font-size: 0.9rem;
            opacity: 0.8;
            margin-top: 5px;
        }

        .role-selector {
            display: flex;
            justify-content: center;
            gap: 20px;
            margin-bottom: 40px;
            flex-wrap: wrap;
        }

        .role-btn {
            background: rgba(255,255,255,0.15);
            color: white;
            border: 2px solid rgba(255,255,255,0.25);
            padding: 15px 30px;
            border-radius: 30px;
            cursor: pointer;
            transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
            font-weight: 600;
            font-size: 1rem;
            backdrop-filter: blur(20px);
            position: relative;
            overflow: hidden;
        }

        .role-btn::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255,255,255,0.2), transparent);
            transition: left 0.5s;
        }

        .role-btn:hover::before {
            left: 100%;
        }

        .role-btn:hover, .role-btn.active {
            background: rgba(255,255,255,0.25);
            border-color: rgba(255,255,255,0.5);
            transform: translateY(-3px);
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
        }

        .app-interface {
            background: white;
            border-radius: 25px;
            box-shadow: var(--shadow-lg);
            overflow: hidden;
            min-height: 700px;
            position: relative;
        }

        .app-interface::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 4px;
            background: linear-gradient(90deg, var(--primary-color), var(--secondary-color));
        }

        .app-header {
            background: linear-gradient(135deg, var(--primary-color), var(--secondary-color));
            color: white;
            padding: 25px 30px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: relative;
        }

        .app-header::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            height: 1px;
            background: linear-gradient(90deg, transparent, rgba(255,255,255,0.3), transparent);
        }

        .app-title {
            font-size: 1.8rem;
            font-weight: 700;
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .app-title .icon {
            font-size: 2rem;
        }

        .status-indicator {
            display: flex;
            align-items: center;
            gap: 10px;
            background: rgba(255,255,255,0.2);
            padding: 10px 20px;
            border-radius: 25px;
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255,255,255,0.1);
        }

        .status-dot {
            width: 10px;
            height: 10px;
            background: var(--success-color);
            border-radius: 50%;
            animation: pulse 2s infinite;
            box-shadow: 0 0 10px var(--success-color);
        }

        @keyframes pulse {
            0%, 100% { opacity: 1; transform: scale(1); }
            50% { opacity: 0.7; transform: scale(1.1); }
        }

        .app-content {
            padding: 40px;
        }

        .feature-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
            gap: 25px;
            margin-bottom: 40px;
        }

        .feature-card {
            background: var(--light-color);
            border: 2px solid var(--border-color);
            border-radius: 20px;
            padding: 25px;
            transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
            cursor: pointer;
            position: relative;
            overflow: hidden;
        }

        .feature-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 4px;
            background: linear-gradient(90deg, var(--primary-color), var(--secondary-color));
            transform: scaleX(0);
            transition: transform 0.3s ease;
        }

        .feature-card:hover::before {
            transform: scaleX(1);
        }

        .feature-card:hover {
            transform: translateY(-8px);
            box-shadow: var(--shadow-lg);
            border-color: var(--primary-color);
            background: white;
        }

        .feature-icon {
            width: 60px;
            height: 60px;
            background: linear-gradient(135deg, var(--primary-color), var(--secondary-color));
            border-radius: 16px;
            display: flex;
            align-items: center;
            justify-content: center;
            margin-bottom: 20px;
            font-size: 1.8rem;
            box-shadow: 0 8px 20px rgba(79, 70, 229, 0.3);
            transition: transform 0.3s ease;
        }

        .feature-card:hover .feature-icon {
            transform: scale(1.1) rotate(5deg);
        }

        .feature-title {
            font-size: 1.3rem;
            font-weight: 700;
            margin-bottom: 10px;
            color: var(--dark-color);
        }

        .feature-desc {
            color: var(--text-muted);
            line-height: 1.6;
            margin-bottom: 15px;
        }

        .feature-tags {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
            margin-top: 15px;
        }

        .feature-tag {
            background: rgba(79, 70, 229, 0.1);
            color: var(--primary-color);
            padding: 4px 12px;
            border-radius: 15px;
            font-size: 0.8rem;
            font-weight: 500;
        }

        .compliance-badge {
            display: inline-flex;
            align-items: center;
            gap: 6px;
            background: var(--success-color);
            color: white;
            padding: 6px 15px;
            border-radius: 20px;
            font-size: 0.85rem;
            font-weight: 600;
            margin-top: 10px;
        }

        .demo-section {
            background: linear-gradient(135deg, #f8fafc, #e2e8f0);
            border-radius: 20px;
            padding: 35px;
            margin-top: 30px;
            border: 1px solid var(--border-color);
        }

        .demo-title {
            font-size: 1.5rem;
            font-weight: 700;
            margin-bottom: 25px;
            color: var(--dark-color);
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .demo-content {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 20px;
        }

        .demo-item {
            background: white;
            padding: 20px;
            border-radius: 15px;
            border-left: 5px solid var(--primary-color);
            box-shadow: 0 4px 15px rgba(0,0,0,0.05);
            transition: transform 0.3s ease;
        }

        .demo-item:hover {
            transform: translateY(-2px);
        }

        .demo-item h4 {
            color: var(--primary-color);
            margin-bottom: 8px;
            font-weight: 600;
        }

        .demo-item p {
            color: var(--text-muted);
            font-size: 0.9rem;
        }

        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
            margin-bottom: 30px;
        }

        .stat-card {
            background: white;
            padding: 20px;
            border-radius: 15px;
            text-align: center;
            box-shadow: var(--shadow);
            border: 1px solid var(--border-color);
        }

        .stat-number {
            font-size: 2rem;
            font-weight: 800;
            color: var(--primary-color);
            margin-bottom: 5px;
        }

        .stat-label {
            color: var(--text-muted);
            font-size: 0.9rem;
        }

        .tech-stack {
            display: flex;
            flex-wrap: wrap;
            gap: 12px;
            margin-top: 20px;
        }

        .tech-badge {
            background: linear-gradient(135deg, #e0e7ff, #c7d2fe);
            color: var(--primary-color);
            padding: 8px 16px;
            border-radius: 25px;
            font-size: 0.85rem;
            font-weight: 600;
            border: 1px solid rgba(79, 70, 229, 0.2);
            transition: all 0.3s ease;
        }

        .tech-badge:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(79, 70, 229, 0.2);
        }

        .warning-banner {
            background: linear-gradient(135deg, #fef3c7, #fde68a);
            border: 2px solid var(--warning-color);
            border-radius: 15px;
            padding: 20px;
            margin-bottom: 30px;
            display: flex;
            align-items: flex-start;
            gap: 15px;
        }

        .warning-icon {
            color: var(--warning-color);
            font-size: 1.5rem;
            margin-top: 2px;
        }

        .warning-content {
            flex: 1;
        }

        .warning-content strong {
            color: #92400e;
        }

        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.7);
            z-index: 1000;
            backdrop-filter: blur(5px);
        }

        .modal-content {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            background: white;
            padding: 30px;
            border-radius: 20px;
            max-width: 500px;
            width: 90%;
            max-height: 80vh;
            overflow-y: auto;
        }

        .modal-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
            padding-bottom: 15px;
            border-bottom: 2px solid var(--border-color);
        }

        .modal-title {
            font-size: 1.4rem;
            font-weight: 700;
            color: var(--dark-color);
        }

        .close-btn {
            background: none;
            border: none;
            font-size: 1.5rem;
            cursor: pointer;
            color: var(--text-muted);
            padding: 5px;
            border-radius: 50%;
            transition: all 0.3s ease;
        }

        .close-btn:hover {
            background: var(--light-color);
            color: var(--danger-color);
        }

        .workflow-steps {
            display: flex;
            flex-direction: column;
            gap: 15px;
        }

        .workflow-step {
            display: flex;
            align-items: center;
            gap: 15px;
            padding: 15px;
            background: var(--light-color);
            border-radius: 10px;
            border-left: 4px solid var(--primary-color);
        }

        .step-number {
            background: var(--primary-color);
            color: white;
            width: 30px;
            height: 30px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 600;
            font-size: 0.9rem;
        }

        .step-content h5 {
            margin-bottom: 5px;
            color: var(--dark-color);
        }

        .step-content p {
            color: var(--text-muted);
            font-size: 0.9rem;
        }

        .hidden {
            display: none;
        }

        .notification {
            position: fixed;
            top: 20px;
            right: 20px;
            background: var(--success-color);
            color: white;
            padding: 15px 20px;
            border-radius: 10px;
            box-shadow: var(--shadow);
            z-index: 1001;
            transform: translateX(400px);
            transition: transform 0.3s ease;
        }

        .notification.show {
            transform: translateX(0);
        }

        @media (max-width: 768px) {
            .container {
                padding: 15px;
            }
            
            .header h1 {
                font-size: 2.2rem;
            }
            
            .role-selector {
                gap: 12px;
            }
            
            .role-btn {
                padding: 12px 20px;
                font-size: 0.9rem;
            }
            
            .app-content {
                padding: 25px;
            }
            
            .feature-grid {
                grid-template-columns: 1fr;
                gap: 20px;
            }

            .demo-content {
                grid-template-columns: 1fr;
            }

            .stats-grid {
                grid-template-columns: repeat(2, 1fr);
            }
        }

        @media (max-width: 480px) {
            .stats-grid {
                grid-template-columns: 1fr;
            }
            
            .modal-content {
                padding: 20px;
                margin: 20px;
                width: calc(100% - 40px);
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>🍷 LiquorLink Pro</h1>
            <p>Complete Multi-Role Alcohol Delivery Ecosystem</p>
            <div class="subtitle">Legally Compliant • Real-time Tracking • Multi-platform Support</div>
        </div>

        <div class="role-selector">
            <button class="role-btn active" onclick="switchRole('customer')">👤 Customer App</button>
            <button class="role-btn" onclick="switchRole('store')">🏪 Store Dashboard</button>
            <button class="role-btn" onclick="switchRole('delivery')">🚚 Delivery Agent</button>
            <button class="role-btn" onclick="switchRole('admin')">⚙️ Super Admin</button>
        </div>

        <div class="app-interface">
            <!-- Customer Interface -->
            <div id="customer-interface" class="role-interface">
                <div class="app-header">
                    <div class="app-title">
                        <span class="icon">👤</span>
                        Customer Mobile App
                    </div>
                    <div class="status-indicator">
                        <div class="status-dot"></div>
                        <span>Age Verified • Active</span>
                    </div>
                </div>
                <div class="app-content">
                    <div class="warning-banner">
                        <span class="warning-icon">⚠️</span>
                        <div class="warning-content">
                            <strong>Legal Demo Notice:</strong> This is a comprehensive prototype interface. Real alcohol delivery requires proper licensing, age verification systems, and strict compliance with local and federal regulations.
                        </div>
                    </div>

                    <div class="stats-grid">
                        <div class="stat-card">
                            <div class="stat-number">2.5K+</div>
                            <div class="stat-label">Products Available</div>
                        </div>
                        <div class="stat-card">
                            <div class="stat-number">15min</div>
                            <div class="stat-label">Avg Delivery Time</div>
                        </div>
                        <div class="stat-card">
                            <div class="stat-number">4.8★</div>
                            <div class="stat-label">Customer Rating</div>
                        </div>
                        <div class="stat-card">
                            <div class="stat-number">24/7</div>
                            <div class="stat-label">Support Available</div>
                        </div>
                    </div>

                    <div class="feature-grid">
                        <div class="feature-card" onclick="showDemo('id-verification')">
                            <div class="feature-icon">🆔</div>
                            <div class="feature-title">Advanced ID Verification</div>
                            <div class="feature-desc">Multi-layer identity verification with government ID upload, OCR scanning, facial recognition, and real-time age validation</div>
                            <div class="feature-tags">
                                <span class="feature-tag">OCR Technology</span>
                                <span class="feature-tag">Facial Recognition</span>
                                <span class="feature-tag">Live Verification</span>
                            </div>
                            <div class="compliance-badge">✓ Legal Compliant</div>
                        </div>

                        <div class="feature-card" onclick="showDemo('smart-catalog')">
                            <div class="feature-icon">🍾</div>
                            <div class="feature-title">Smart Product Catalog</div>
                            <div class="feature-desc">AI-powered product discovery with advanced filters, personalized recommendations, price comparison, and detailed product information</div>
                            <div class="feature-tags">
                                <span class="feature-tag">AI Recommendations</span>
                                <span class="feature-tag">Price Comparison</span>
                                <span class="feature-tag">Reviews & Ratings</span>
                            </div>
                        </div>

                        <div class="feature-card" onclick="showDemo('intelligent-cart')">
                            <div class="feature-icon">🛒</div>
                            <div class="feature-title">Intelligent Shopping Cart</div>
                            <div class="feature-desc">Smart cart with quantity limits, age restrictions, bulk discounts, scheduled delivery, and group ordering capabilities</div>
                            <div class="feature-tags">
                                <span class="feature-tag">Bulk Discounts</span>
                                <span class="feature-tag">Scheduled Delivery</span>
                                <span class="feature-tag">Group Orders</span>
                            </div>
                        </div>

                        <div class="feature-card" onclick="showDemo('realtime-tracking')">
                            <div class="feature-icon">📍</div>
                            <div class="feature-title">Real-time Order Tracking</div>
                            <div class="feature-desc">Live GPS tracking with delivery agent details, ETA updates, route optimization, and delivery notifications</div>
                            <div class="feature-tags">
                                <span class="feature-tag">Live GPS</span>
                                <span class="feature-tag">ETA Updates</span>
                                <span class="feature-tag">Push Notifications</span>
                            </div>
                        </div>

                        <div class="feature-card" onclick="showDemo('secure-payments')">
                            <div class="feature-icon">💳</div>
                            <div class="feature-title">Secure Payment Gateway</div>
                            <div class="feature-desc">Multiple payment options including UPI, cards, wallets, BNPL, with fraud detection and secure processing</div>
                            <div class="feature-tags">
                                <span class="feature-tag">Multiple Options</span>
                                <span class="feature-tag">Fraud Detection</span>
                                <span class="feature-tag">BNPL Support</span>
                            </div>
                        </div>

                        <div class="feature-card" onclick="showDemo('social-features')">
                            <div class="feature-icon">👥</div>
                            <div class="feature-title">Social & Community</div>
                            <div class="feature-desc">Social sharing, group orders, referral programs, loyalty points, and community reviews with moderation</div>
                            <div class="feature-tags">
                                <span class="feature-tag">Referral Program</span>
                                <span class="feature-tag">Loyalty Points</span>
                                <span class="feature-tag">Social Sharing</span>
                            </div>
                        </div>

                        <div class="feature-card" onclick="showDemo('multilingual')">
                            <div class="feature-icon">🌐</div>
                            <div class="feature-title">Multilingual Support</div>
                            <div class="feature-desc">Complete localization in English, Telugu, Hindi with voice commands, regional preferences, and cultural customization</div>
                            <div class="feature-tags">
                                <span class="feature-tag">Voice Commands</span>
                                <span class="feature-tag">Regional Preferences</span>
                                <span class="feature-tag">Cultural Customization</span>
                            </div>
                        </div>

                        <div class="feature-card" onclick="showDemo('subscription')">
                            <div class="feature-icon">🔄</div>
                            <div class="feature-title">Subscription & Auto-Delivery</div>
                            <div class="feature-desc">Recurring orders, subscription management, auto-delivery scheduling, and personalized consumption analytics</div>
                            <div class="feature-tags">
                                <span class="feature-tag">Auto-Delivery</span>
                                <span class="feature-tag">Consumption Analytics</span>
                                <span class="feature-tag">Flexible Plans</span>
                            </div>
                        </div>
                    </div>

                    <div class="demo-section">
                        <div class="demo-title">
                            <span>🔒</span>
                            Legal Compliance & Security Framework
                        </div>
                        <div class="demo-content">
                            <div class="demo-item">
                                <h4>Multi-Layer Age Verification</h4>
                                <p>Government ID upload, OCR scanning, facial recognition, and live verification with fraud detection</p>
                            </div>
                            <div class="demo-item">
                                <h4>Geofencing & Zone Management</h4>
                                <p>Real-time location validation, dry area detection, and automatic delivery restrictions</p>
                            </div>
                            <div class="demo-item">
                                <h4>Time-Based Delivery Controls</h4>
                                <p>Automated scheduling within legal hours (10 AM - 10 PM) with holiday restrictions</p>
                            </div>
                            <div class="demo-item">
                                <h4>Quantity & Purchase Limits</h4>
                                <p>Daily purchase limits, quantity restrictions, and consumption pattern monitoring</p>
                            </div>
                            <div class="demo-item">
                                <h4>Audit Trail & Compliance Logging</h4>
                                <p>Complete transaction logging, regulatory reporting, and compliance audit trails</p>
                            </div>
                            <div class="demo-item">
                                <h4>Data Privacy & Security</h4>
                                <p>End-to-end encryption, GDPR compliance, and secure data handling protocols</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Store Owner Interface -->
            <div id="store-interface" class="role-interface hidden">
                <div class="app-header">
                    <div class="app-title">
                        <span class="icon">🏪</span>
                        Store Owner Dashboard
                    </div>
                    <div class="status-indicator">
                        <div class="status-dot"></div>
                        <span>License Active • Online</span>
                    </div>
                </div>
                <div class="app-content">
                    <div class="warning-banner">
                        <span class="warning-icon">⚠️</span>
                        <div class="warning-content">
                            <strong>Business Demo Notice:</strong> This demonstrates comprehensive store management features. Real implementation requires proper alcohol retail licensing, inventory management systems, and regulatory compliance.
                        </div>
                    </div>

                    <div class="stats-grid">
                        <div class="stat-card">
                            <div class="stat-number">₹2.4L</div>
                            <div class="stat-label">Monthly Revenue</div>
                        </div>
                        <div class="stat-card">
                            <div class="stat-number">156</div>
                            <div class="stat-label">Orders Today</div>
                        </div>
                        <div class="stat-card">
                            <div class="stat-number">89%</div>
                            <div class="stat-label">Fulfillment Rate</div>
                        </div>
                        <div class="stat-card">
                            <div class="stat-number">4.7★</div>
                            <div class="stat-label">Store Rating</div>
                        </div>
                    </div>

                    <div class="feature-grid">
                        <div class="feature-card" onclick="showDemo('advanced-inventory')">
                            <div class="feature-icon">📦</div>
                            <div class="feature-title">Advanced Inventory Management</div>
                            <div class="feature-desc">AI-powered inventory tracking with predictive analytics, automated reordering, expiry management, and supplier integration</div>
                            <div class="feature-tags">
                                <span class="feature-tag">Predictive Analytics</span>
                                <span class="feature-tag">Auto-Reordering</span>
                                <span class="feature-tag">Expiry Tracking</span>
                            </div>
                        </div>

                        <div class="feature-card" onclick="showDemo('order-orchestration')">
                            <div class="feature-icon">📋</div>
                            <div class="feature-title">Order Orchestration System</div>
                            <div class="feature-desc">Intelligent order management with priority queuing, batch processing, delivery optimization, and customer communication</div>
                            <div class="feature-tags">
                                <span class="feature-tag">Priority Queuing</span>
                                <span class="feature-tag">Batch Processing</span>
                                <span class="feature-tag">Auto-Communication</span>
                            </div>
                        </div>

                        <div class="feature-card" onclick="showDemo('business-analytics')">
                            <div class="feature-icon">📊</div>
                            <div class="feature-title">Business Intelligence Dashboard</div>
                            <div class="feature-desc">Comprehensive analytics with sales forecasting, customer insights, profit optimization, and market trend analysis</div>
                            <div class="feature-tags">
                                <span class="feature-tag">Sales Forecasting</span>
                                <span class="feature-tag">Customer Insights</span>
                                <span class="feature-tag">Market Trends</span>
                            </div>
                        </div>

                        <div class="feature-card" onclick="showDemo('marketing-tools')">
                            <div class="feature-icon">📢</div>
                            <div class="feature-title">Marketing & Promotion Tools</div>
                            <div class="feature-desc">Campaign management, targeted promotions, loyalty programs, and customer segmentation with ROI tracking</div>
                            <div class="feature-tags">
                                <span class="feature-tag">Campaign Management</span>
                                <span class="feature-tag">Customer Segmentation</span>
                                <span class="feature-tag">ROI Tracking</span>
                            </div>
                        </div>

                        <div class="feature-card" onclick="showDemo('supplier-network')">
                            <div class="feature-icon">🤝</div>
                            <div class="feature-title">Supplier Network Integration</div>
                            <div class="feature-desc">Direct supplier connections, automated procurement, price negotiations, and supply chain optimization</div>
                            <div class="feature-tags">
                                <span class="feature-tag">Direct Integration</span>
                                <span class="feature-tag">Auto-Procurement</span>
                                <span class="feature-tag">Price Optimization</span>
                            </div>
                        </div>

                        <div class="feature-card" onclick="showDemo('compliance-management')">
                            <div class="feature-icon">📋</div>
                            <div class="feature-title">Compliance Management</div>
                            <div class="feature-desc">License tracking, regulatory reporting, tax management, and automated compliance checks with audit support</div>
                            <div class="feature-tags">
                                <span class="feature-tag">License Tracking</span>
                                <span class="feature-tag">Tax Management</span>
                                <span class="feature-tag">Audit Support</span>
                            </div>
                        </div>
                    </div>

                    <div class="demo-section">
                        <div class="demo-title">
                            <span>📈</span>
                            Advanced Business Management Features
                        </div>
                        <div class="demo-content">
                            <div class="demo-item">
                                <h4>Multi-Location Management</h4>
                                <p>Manage multiple store locations with centralized inventory and unified reporting</p>
                            </div>
                            <div class="demo-item">
                                <h4>Staff Management System</h4>
                                <p>Employee scheduling, performance tracking, and role-based access controls</p>
                            </div>
                            <div class="demo-item">
                                <h4>Financial Management</h4>
                                <p>Integrated accounting, profit/loss tracking, and automated tax calculations</p>
                            </div>
                            <div class="demo-item">
                                <h4>Customer Relationship Management</h4>
                                <p>Customer profiles, purchase history, and personalized marketing campaigns</p>
                            </div>
                            <div class="demo-item">
                                <h4>Quality Control System</h4>
                                <p>Product quality tracking, customer feedback management, and return processing</p>
                            </div>
                            <div class="demo-item">
                                <h4>Integration Ecosystem</h4>
                                <p>POS integration, accounting software connectivity, and third-party app support</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Delivery Agent Interface -->
            <div id="delivery-interface" class="role-interface hidden">
                <div class="app-header">
                    <div class="app-title">
                        <span class="icon">🚚</span>
                        Delivery Agent Mobile App
                    </div>
                    <div class="status-indicator">
                        <div class="status-dot"></div>
                        <span>On Duty • GPS Active</span>
                    </div>
                </div>
                <div class="app-content">
                    <div class="warning-banner">
                        <span class="warning-icon">⚠️</span>
                        <div class="warning-content">
                            <strong>Delivery Demo Notice:</strong> This shows comprehensive delivery agent features. Real implementation requires proper delivery licensing, ID verification protocols, and GPS tracking systems.
                        </div>
                    </div>

                    <div class="stats-grid">
                        <div class="stat-card">
                            <div class="stat-number">23</div>
                            <div class="stat-label">Deliveries Today</div>
                        </div>
                        <div class="stat-card">
                            <div class="stat-number">₹1,840</div>
                            <div class="stat-label">Earnings Today</div>
                        </div>
                        <div class="stat-card">
                            <div class="stat-number">4.9★</div>
                            <div class="stat-label">Rating</div>
                        </div>
                        <div class="stat-card">
                            <div class="stat-number">98%</div>
                            <div class="stat-label">Success Rate</div>
                        </div>
                    </div>

                    <div class="feature-grid">
                        <div class="feature-card" onclick="showDemo('intelligent-dispatch')">
                            <div class="feature-icon">📱</div>
                            <div class="feature-title">Intelligent Task Dispatch</div>
                            <div class="feature-desc">AI-powered task assignment based on location, capacity, ratings, and real-time availability with smart routing</div>
                            <div class="feature-tags">
                                <span class="feature-tag">AI Assignment</span>
                                <span class="feature-tag">Smart Routing</span>
                                <span class="feature-tag">Load Balancing</span>
                            </div>
                        </div>

                        <div class="feature-card" onclick="showDemo('advanced-navigation')">
                            <div class="feature-icon">🗺️</div>
                            <div class="feature-title">Advanced GPS Navigation</div>
                            <div class="feature-desc">Multi-stop optimization, real-time traffic updates, alternative routes, and delivery time prediction with offline maps</div>
                            <div class="feature-tags">
                                <span class="feature-tag">Multi-Stop Optimization</span>
                                <span class="feature-tag">Traffic Updates</span>
                                <span class="feature-tag">Offline Maps</span>
                            </div>
                        </div>

                        <div class="feature-card" onclick="showDemo('verification-system')">
                            <div class="feature-icon">📷</div>
                            <div class="feature-title">Advanced Verification System</div>
                            <div class="feature-desc">Multi-modal ID scanning with OCR, facial recognition, age verification, and fraud detection capabilities</div>
                            <div class="feature-tags">
                                <span class="feature-tag">OCR Scanning</span>
                                <span class="feature-tag">Facial Recognition</span>
                                <span class="feature-tag">Fraud Detection</span>
                            </div>
                        </div>

                        <div class="feature-card" onclick="showDemo('delivery-management')">
                            <div class="feature-icon">📦</div>
                            <div class="feature-title">Delivery Management Suite</div>
                            <div class="feature-desc">Package tracking, proof of delivery, digital signatures, photo documentation, and customer communication</div>
                            <div class="feature-tags">
                                <span class="feature-tag">Proof of Delivery</span>
                                <span class="feature-tag">Digital Signatures</span>
                                <span class="feature-tag">Photo Documentation</span>
                            </div>
                        </div>

                        <div class="feature-card" onclick="showDemo('earnings-analytics')">
                            <div class="feature-icon">💰</div>
                            <div class="feature-title">Earnings & Analytics</div>
                            <div class="feature-desc">Real-time earnings tracking, performance analytics, bonus calculations, and financial insights with payout management</div>
                            <div class="feature-tags">
                                <span class="feature-tag">Real-time Tracking</span>
                                <span class="feature-tag">Performance Analytics</span>
                                <span class="feature-tag">Bonus Calculations</span>
                            </div>
                        </div>

                        <div class="feature-card" onclick="showDemo('safety-features')">
                            <div class="feature-icon">🛡️</div>
                            <div class="feature-title">Safety & Security Features</div>
                            <div class="feature-desc">Emergency alerts, panic button, route sharing, incident reporting, and 24/7 support with insurance coverage</div>
                            <div class="feature-tags">
                                <span class="feature-tag">Emergency Alerts</span>
                                <span class="feature-tag">Panic Button</span>
                                <span class="feature-tag">24/7 Support</span>
                            </div>
                        </div>
                    </div>

                    <div class="demo-section">
                        <div class="demo-title">
                            <span>🚚</span>
                            Advanced Delivery Workflow
                        </div>
                        <div class="demo-content">
                            <div class="demo-item">
                                <h4>Smart Order Batching</h4>
                                <p>AI-powered grouping of orders for optimal delivery routes and time efficiency</p>
                            </div>
                            <div class="demo-item">
                                <h4>Dynamic Route Optimization</h4>
                                <p>Real-time route adjustments based on traffic, weather, and delivery priorities</p>
                            </div>
                            <div class="demo-item">
                                <h4>Customer Communication Hub</h4>
                                <p>Automated updates, chat support, and delivery coordination with customers</p>
                            </div>
                            <div class="demo-item">
                                <h4>Performance Gamification</h4>
                                <p>Achievement badges, leaderboards, and incentive programs for delivery agents</p>
                            </div>
                            <div class="demo-item">
                                <h4>Vehicle Management</h4>
                                <p>Vehicle tracking, maintenance alerts, and fuel efficiency monitoring</p>
                            </div>
                            <div class="demo-item">
                                <h4>Compliance Monitoring</h4>
                                <p>Automated compliance checks, delivery time tracking, and regulatory reporting</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Admin Interface -->
            <div id="admin-interface" class="role-interface hidden">
                <div class="app-header">
                    <div class="app-title">
                        <span class="icon">⚙️</span>
                        Super Admin Control Panel
                    </div>
                    <div class="status-indicator">
                        <div class="status-dot"></div>
                        <span>System Operational • Monitoring Active</span>
                    </div>
                </div>
                <div class="app-content">
                    <div class="warning-banner">
                        <span class="warning-icon">⚠️</span>
                        <div class="warning-content">
                            <strong>Admin Demo Notice:</strong> This demonstrates comprehensive platform administration capabilities. Real systems require extensive compliance monitoring, audit trails, and regulatory oversight.
                        </div>
                    </div>

                    <div class="stats-grid">
                        <div class="stat-card">
                            <div class="stat-number">12.5K</div>
                            <div class="stat-label">Active Users</div>
                        </div>
                        <div class="stat-card">
                            <div class="stat-number">₹45.2L</div>
                            <div class="stat-label">Monthly GMV</div>
                        </div>
                        <div class="stat-card">
                            <div class="stat-number">99.8%</div>
                            <div class="stat-label">System Uptime</div>
                        </div>
                        <div class="stat-card">
                            <div class="stat-number">847</div>
                            <div class="stat-label">Partner Stores</div>
                        </div>
                    </div>

                    <div class="feature-grid">
                        <div class="feature-card" onclick="showDemo('platform-analytics')">
                            <div class="feature-icon">📊</div>
                            <div class="feature-title">Platform Analytics & BI</div>
                            <div class="feature-desc">Comprehensive business intelligence with real-time dashboards, predictive analytics, and automated reporting</div>
                            <div class="feature-tags">
                                <span class="feature-tag">Real-time Dashboards</span>
                                <span class="feature-tag">Predictive Analytics</span>
                                <span class="feature-tag">Automated Reports</span>
                            </div>
                        </div>

                        <div class="feature-card" onclick="showDemo('user-lifecycle')">
                            <div class="feature-icon">👥</div>
                            <div class="feature-title">User Lifecycle Management</div>
                            <div class="feature-desc">Complete user journey management with onboarding, verification, engagement tracking, and retention analytics</div>
                            <div class="feature-tags">
                                <span class="feature-tag">Lifecycle Tracking</span>
                                <span class="feature-tag">Engagement Analytics</span>
                                <span class="feature-tag">Retention Insights</span>
                            </div>
                        </div>

                        <div class="feature-card" onclick="showDemo('compliance-center')">
                            <div class="feature-icon">📋</div>
                            <div class="feature-title">Compliance Control Center</div>
                            <div class="feature-desc">Centralized compliance monitoring with automated checks, regulatory reporting, and audit trail management</div>
                            <div class="feature-tags">
                                <span class="feature-tag">Automated Checks</span>
                                <span class="feature-tag">Regulatory Reports</span>
                                <span class="feature-tag">Audit Trails</span>
                            </div>
                        </div>

                        <div class="feature-card" onclick="showDemo('fraud-detection')">
                            <div class="feature-icon">🛡️</div>
                            <div class="feature-title">AI Fraud Detection</div>
                            <div class="feature-desc">Machine learning-powered fraud detection with behavioral analysis, risk scoring, and automated prevention</div>
                            <div class="feature-tags">
                                <span class="feature-tag">ML Detection</span>
                                <span class="feature-tag">Behavioral Analysis</span>
                                <span class="feature-tag">Risk Scoring</span>
                            </div>
                        </div>

                        <div class="feature-card" onclick="showDemo('operations-center')">
                            <div class="feature-icon">🎛️</div>
                            <div class="feature-title">Operations Command Center</div>
                            <div class="feature-desc">Real-time operations monitoring with incident management, performance optimization, and system health tracking</div>
                            <div class="feature-tags">
                                <span class="feature-tag">Real-time Monitoring</span>
                                <span class="feature-tag">Incident Management</span>
                                <span class="feature-tag">System Health</span>
                            </div>
                        </div>

                        <div class="feature-card" onclick="showDemo('revenue-optimization')">
                            <div class="feature-icon">💎</div>
                            <div class="feature-title">Revenue Optimization Suite</div>
                            <div class="feature-desc">Advanced revenue management with pricing optimization, commission tracking, and financial forecasting</div>
                            <div class="feature-tags">
                                <span class="feature-tag">Pricing Optimization</span>
                                <span class="feature-tag">Commission Tracking</span>
                                <span class="feature-tag">Financial Forecasting</span>
                            </div>
                        </div>
                    </div>

                    <div class="demo-section">
                        <div class="demo-title">
                            <span>⚙️</span>
                            Advanced System Administration
                        </div>
                        <div class="demo-content">
                            <div class="demo-item">
                                <h4>Multi-Tenant Architecture</h4>
                                <p>Scalable infrastructure supporting multiple regions with localized compliance</p>
                            </div>
                            <div class="demo-item">
                                <h4>API Management & Integration</h4>
                                <p>Comprehensive API gateway with third-party integrations and developer tools</p>
                            </div>
                            <div class="demo-item">
                                <h4>Data Privacy & Security</h4>
                                <p>GDPR compliance, data encryption, and privacy management with user consent tracking</p>
                            </div>
                            <div class="demo-item">
                                <h4>Automated Scaling & Performance</h4>
                                <p>Auto-scaling infrastructure with performance monitoring and optimization</p>
                            </div>
                            <div class="demo-item">
                                <h4>Business Intelligence & Reporting</h4>
                                <p>Advanced analytics with custom dashboards and automated business reports</p>
                            </div>
                            <div class="demo-item">
                                <h4>Disaster Recovery & Backup</h4>
                                <p>Comprehensive backup systems with disaster recovery and business continuity planning</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <div class="demo-section" style="margin-top: 40px; background: white; border-radius: 25px; padding: 40px;">
            <div class="demo-title">
                <span>🛠️</span>
                Enterprise Technology Stack & Architecture
            </div>
            <div class="tech-stack">
                <span class="tech-badge">React Native / Flutter</span>
                <span class="tech-badge">Node.js / Express.js</span>
                <span class="tech-badge">MongoDB / PostgreSQL</span>
                <span class="tech-badge">Redis Cache</span>
                <span class="tech-badge">Firebase / AWS SNS</span>
                <span class="tech-badge">Stripe / Razorpay</span>
                <span class="tech-badge">Google Maps API</span>
                <span class="tech-badge">OCR / Computer Vision</span>
                <span class="tech-badge">JWT / OAuth 2.0</span>
                <span class="tech-badge">Docker / Kubernetes</span>
                <span class="tech-badge">AWS / Google Cloud</span>
                <span class="tech-badge">Elasticsearch</span>
                <span class="tech-badge">Apache Kafka</span>
                <span class="tech-badge">TensorFlow / ML</span>
                <span class="tech-badge">GraphQL / REST API</span>
                <span class="tech-badge">WebSocket / Socket.io</span>
            </div>
        </div>
    </div>

    <!-- Modal for detailed demos -->
    <div id="demo-modal" class="modal">
        <div class="modal-content">
            <div class="modal-header">
                <h3 class="modal-title" id="modal-title">Feature Demo</h3>
                <button class="close-btn" onclick="closeModal()">&times;</button>
            </div>
            <div id="modal-body">
                <!-- Dynamic content will be inserted here -->
            </div>
        </div>
    </div>

    <!-- Notification -->
    <div id="notification" class="notification">
        Feature demo activated!
    </div>

    <script>
        function switchRole(role) {
            // Update active button
            document.querySelectorAll('.role-btn').forEach(btn => btn.classList.remove('active'));
            event.target.classList.add('active');

            // Hide all interfaces
            document.querySelectorAll('.role-interface').forEach(interface => {
                interface.classList.add('hidden');
            });

            // Show selected interface
            document.getElementById(role + '-interface').classList.remove('hidden');
        }

        function showDemo(feature) {
            const demoContent = {
                'id-verification': {
                    title: 'Advanced ID Verification System',
                    content: `
                        <div class="workflow-steps">
                            <div class="workflow-step">
                                <div class="step-number">1</div>
                                <div class="step-content">
                                    <h5>Document Upload</h5>
                                    <p>User uploads government-issued ID (Aadhaar, PAN, Driving License)</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">2</div>
                                <div class="step-content">
                                    <h5>OCR Processing</h5>
                                    <p>Advanced OCR extracts text data and validates document authenticity</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">3</div>
                                <div class="step-content">
                                    <h5>Facial Recognition</h5>
                                    <p>Live selfie capture and comparison with ID photo using AI</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">4</div>
                                <div class="step-content">
                                    <h5>Age Verification</h5>
                                    <p>Automatic age calculation and legal drinking age validation</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">5</div>
                                <div class="step-content">
                                    <h5>Account Activation</h5>
                                    <p>Successful verification enables full platform access</p>
                                </div>
                            </div>
                        </div>
                    `
                },
                'smart-catalog': {
                    title: 'Smart Product Catalog & Discovery',
                    content: `
                        <div class="workflow-steps">
                            <div class="workflow-step">
                                <div class="step-number">1</div>
                                <div class="step-content">
                                    <h5>AI-Powered Recommendations</h5>
                                    <p>Machine learning algorithms suggest products based on preferences and history</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">2</div>
                                <div class="step-content">
                                    <h5>Advanced Filtering</h5>
                                    <p>Filter by category, brand, price, alcohol content, ratings, and availability</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">3</div>
                                <div class="step-content">
                                    <h5>Price Comparison</h5>
                                    <p>Compare prices across different stores and find the best deals</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">4</div>
                                <div class="step-content">
                                    <h5>Detailed Product Info</h5>
                                    <p>Comprehensive details including tasting notes, reviews, and pairing suggestions</p>
                                </div>
                            </div>
                        </div>
                    `
                },
                'intelligent-cart': {
                    title: 'Intelligent Shopping Cart System',
                    content: `
                        <div class="workflow-steps">
                            <div class="workflow-step">
                                <div class="step-number">1</div>
                                <div class="step-content">
                                    <h5>Smart Quantity Limits</h5>
                                    <p>Automatic enforcement of legal quantity limits per transaction</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">2</div>
                                <div class="step-content">
                                    <h5>Bulk Discount Calculator</h5>
                                    <p>Real-time calculation of bulk discounts and promotional offers</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">3</div>
                                <div class="step-content">
                                    <h5>Scheduled Delivery</h5>
                                    <p>Choose delivery time slots within legal hours (10 AM - 10 PM)</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">4</div>
                                <div class="step-content">
                                    <h5>Group Ordering</h5>
                                    <p>Collaborate with friends for group orders and split payments</p>
                                </div>
                            </div>
                        </div>
                    `
                },
                'realtime-tracking': {
                    title: 'Real-time Order Tracking System',
                    content: `
                        <div class="workflow-steps">
                            <div class="workflow-step">
                                <div class="step-number">1</div>
                                <div class="step-content">
                                    <h5>Live GPS Tracking</h5>
                                    <p>Real-time location updates of delivery agent with map visualization</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">2</div>
                                <div class="step-content">
                                    <h5>ETA Calculation</h5>
                                    <p>Dynamic delivery time estimation based on traffic and route conditions</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">3</div>
                                <div class="step-content">
                                    <h5>Status Notifications</h5>
                                    <p>Push notifications for order confirmation, preparation, dispatch, and delivery</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">4</div>
                                <div class="step-content">
                                    <h5>Delivery Agent Details</h5>
                                    <p>Agent photo, name, contact info, and vehicle details for transparency</p>
                                </div>
                            </div>
                        </div>
                    `
                },
                'secure-payments': {
                    title: 'Secure Payment Gateway Integration',
                    content: `
                        <div class="workflow-steps">
                            <div class="workflow-step">
                                <div class="step-number">1</div>
                                <div class="step-content">
                                    <h5>Multiple Payment Options</h5>
                                    <p>UPI, Credit/Debit Cards, Digital Wallets, BNPL, and Cash on Delivery</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">2</div>
                                <div class="step-content">
                                    <h5>Fraud Detection</h5>
                                    <p>AI-powered fraud detection with risk scoring and transaction monitoring</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">3</div>
                                <div class="step-content">
                                    <h5>Secure Processing</h5>
                                    <p>PCI DSS compliant payment processing with end-to-end encryption</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">4</div>
                                <div class="step-content">
                                    <h5>Transaction Management</h5>
                                    <p>Instant receipts, refund processing, and transaction history tracking</p>
                                </div>
                            </div>
                        </div>
                    `
                },
                'social-features': {
                    title: 'Social & Community Features',
                    content: `
                        <div class="workflow-steps">
                            <div class="workflow-step">
                                <div class="step-number">1</div>
                                <div class="step-content">
                                    <h5>Social Sharing</h5>
                                    <p>Share favorite products and reviews with friends on social media</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">2</div>
                                <div class="step-content">
                                    <h5>Referral Program</h5>
                                    <p>Earn rewards for referring friends with tracking and bonus systems</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">3</div>
                                <div class="step-content">
                                    <h5>Loyalty Points</h5>
                                    <p>Accumulate points for purchases and redeem for discounts and rewards</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">4</div>
                                <div class="step-content">
                                    <h5>Community Reviews</h5>
                                    <p>Rate and review products with moderated community feedback system</p>
                                </div>
                            </div>
                        </div>
                    `
                },
                'multilingual': {
                    title: 'Multilingual Support System',
                    content: `
                        <div class="workflow-steps">
                            <div class="workflow-step">
                                <div class="step-number">1</div>
                                <div class="step-content">
                                    <h5>Language Selection</h5>
                                    <p>Choose from English, Telugu, Hindi with automatic detection</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">2</div>
                                <div class="step-content">
                                    <h5>Voice Commands</h5>
                                    <p>Voice-based navigation and search in preferred language</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">3</div>
                                <div class="step-content">
                                    <h5>Regional Preferences</h5>
                                    <p>Localized content, currency, and cultural customization</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">4</div>
                                <div class="step-content">
                                    <h5>Dynamic Translation</h5>
                                    <p>Real-time translation of product descriptions and reviews</p>
                                </div>
                            </div>
                        </div>
                    `
                },
                'subscription': {
                    title: 'Subscription & Auto-Delivery System',
                    content: `
                        <div class="workflow-steps">
                            <div class="workflow-step">
                                <div class="step-number">1</div>
                                <div class="step-content">
                                    <h5>Subscription Setup</h5>
                                    <p>Create recurring orders with flexible frequency and quantity options</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">2</div>
                                <div class="step-content">
                                    <h5>Consumption Analytics</h5>
                                    <p>Track consumption patterns and suggest optimal delivery schedules</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">3</div>
                                <div class="step-content">
                                    <h5>Auto-Delivery</h5>
                                    <p>Automated order placement and delivery based on consumption patterns</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">4</div>
                                <div class="step-content">
                                    <h5>Flexible Management</h5>
                                    <p>Pause, modify, or cancel subscriptions with easy management tools</p>
                                </div>
                            </div>
                        </div>
                    `
                },
                // Store Owner demos
                'advanced-inventory': {
                    title: 'Advanced Inventory Management System',
                    content: `
                        <div class="workflow-steps">
                            <div class="workflow-step">
                                <div class="step-number">1</div>
                                <div class="step-content">
                                    <h5>Predictive Analytics</h5>
                                    <p>AI-powered demand forecasting and inventory optimization</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">2</div>
                                <div class="step-content">
                                    <h5>Automated Reordering</h5>
                                    <p>Smart reorder points with supplier integration and automated purchasing</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">3</div>
                                <div class="step-content">
                                    <h5>Expiry Management</h5>
                                    <p>Track expiration dates with automated alerts and discount suggestions</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">4</div>
                                <div class="step-content">
                                    <h5>Multi-Location Sync</h5>
                                    <p>Synchronized inventory across multiple store locations</p>
                                </div>
                            </div>
                        </div>
                    `
                },
                'order-orchestration': {
                    title: 'Order Orchestration System',
                    content: `
                        <div class="workflow-steps">
                            <div class="workflow-step">
                                <div class="step-number">1</div>
                                <div class="step-content">
                                    <h5>Priority Queue Management</h5>
                                    <p>Intelligent order prioritization based on delivery time and customer tier</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">2</div>
                                <div class="step-content">
                                    <h5>Batch Processing</h5>
                                    <p>Optimize order fulfillment with smart batching and picking routes</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">3</div>
                                <div class="step-content">
                                    <h5>Delivery Optimization</h5>
                                    <p>Coordinate with delivery agents for optimal route planning</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">4</div>
                                <div class="step-content">
                                    <h5>Customer Communication</h5>
                                    <p>Automated updates and notifications throughout the order lifecycle</p>
                                </div>
                            </div>
                        </div>
                    `
                },
                'business-analytics': {
                    title: 'Business Intelligence Dashboard',
                    content: `
                        <div class="workflow-steps">
                            <div class="workflow-step">
                                <div class="step-number">1</div>
                                <div class="step-content">
                                    <h5>Sales Forecasting</h5>
                                    <p>Predictive analytics for sales trends and seasonal demand patterns</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">2</div>
                                <div class="step-content">
                                    <h5>Customer Insights</h5>
                                    <p>Detailed customer behavior analysis and segmentation</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">3</div>
                                <div class="step-content">
                                    <h5>Profit Optimization</h5>
                                    <p>Margin analysis and pricing optimization recommendations</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">4</div>
                                <div class="step-content">
                                    <h5>Market Trend Analysis</h5>
                                    <p>Industry benchmarking and competitive analysis insights</p>
                                </div>
                            </div>
                        </div>
                    `
                },
                'marketing-tools': {
                    title: 'Marketing & Promotion Tools',
                    content: `
                        <div class="workflow-steps">
                            <div class="workflow-step">
                                <div class="step-number">1</div>
                                <div class="step-content">
                                    <h5>Campaign Management</h5>
                                    <p>Create and manage promotional campaigns with A/B testing</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">2</div>
                                <div class="step-content">
                                    <h5>Customer Segmentation</h5>
                                    <p>Target specific customer groups with personalized offers</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">3</div>
                                <div class="step-content">
                                    <h5>ROI Tracking</h5>
                                    <p>Measure campaign effectiveness and return on marketing investment</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">4</div>
                                <div class="step-content">
                                    <h5>Loyalty Programs</h5>
                                    <p>Design and manage customer loyalty and reward programs</p>
                                </div>
                            </div>
                        </div>
                    `
                },
                'supplier-network': {
                    title: 'Supplier Network Integration',
                    content: `
                        <div class="workflow-steps">
                            <div class="workflow-step">
                                <div class="step-number">1</div>
                                <div class="step-content">
                                    <h5>Direct Integration</h5>
                                    <p>Connect directly with suppliers for real-time inventory and pricing</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">2</div>
                                <div class="step-content">
                                    <h5>Automated Procurement</h5>
                                    <p>Streamlined ordering process with automated purchase orders</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">3</div>
                                <div class="step-content">
                                    <h5>Price Negotiations</h5>
                                    <p>Dynamic pricing and bulk discount negotiations</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">4</div>
                                <div class="step-content">
                                    <h5>Supply Chain Optimization</h5>
                                    <p>Optimize delivery schedules and reduce procurement costs</p>
                                </div>
                            </div>
                        </div>
                    `
                },
                'compliance-management': {
                    title: 'Compliance Management System',
                    content: `
                        <div class="workflow-steps">
                            <div class="workflow-step">
                                <div class="step-number">1</div>
                                <div class="step-content">
                                    <h5>License Tracking</h5>
                                    <p>Monitor license expiration dates and renewal requirements</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">2</div>
                                <div class="step-content">
                                    <h5>Regulatory Reporting</h5>
                                    <p>Automated generation of compliance reports for authorities</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">3</div>
                                <div class="step-content">
                                    <h5>Tax Management</h5>
                                    <p>Automated tax calculations and filing assistance</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">4</div>
                                <div class="step-content">
                                    <h5>Audit Support</h5>
                                    <p>Comprehensive audit trails and documentation management</p>
                                </div>
                            </div>
                        </div>
                    `
                },
                // Delivery Agent demos
                'intelligent-dispatch': {
                    title: 'Intelligent Task Dispatch System',
                    content: `
                        <div class="workflow-steps">
                            <div class="workflow-step">
                                <div class="step-number">1</div>
                                <div class="step-content">
                                    <h5>AI-Powered Assignment</h5>
                                    <p>Machine learning algorithms assign tasks based on location, capacity, and performance</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">2</div>
                                <div class="step-content">
                                    <h5>Smart Routing</h5>
                                    <p>Optimize delivery routes for multiple orders with traffic consideration</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">3</div>
                                <div class="step-content">
                                    <h5>Load Balancing</h5>
                                    <p>Distribute workload evenly among available delivery agents</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">4</div>
                                <div class="step-content">
                                    <h5>Real-time Adjustments</h5>
                                    <p>Dynamic task reassignment based on changing conditions</p>
                                </div>
                            </div>
                        </div>
                    `
                },
                'advanced-navigation': {
                    title: 'Advanced GPS Navigation System',
                    content: `
                        <div class="workflow-steps">
                            <div class="workflow-step">
                                <div class="step-number">1</div>
                                <div class="step-content">
                                    <h5>Multi-Stop Optimization</h5>
                                    <p>Calculate optimal routes for multiple delivery stops</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">2</div>
                                <div class="step-content">
                                    <h5>Real-time Traffic Updates</h5>
                                    <p>Dynamic route adjustments based on current traffic conditions</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">3</div>
                                <div class="step-content">
                                    <h5>Alternative Routes</h5>
                                    <p>Suggest alternative paths to avoid delays and optimize delivery time</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">4</div>
                                <div class="step-content">
                                    <h5>Offline Maps</h5>
                                    <p>Cached maps for navigation in areas with poor connectivity</p>
                                </div>
                            </div>
                        </div>
                    `
                },
                'verification-system': {
                    title: 'Advanced Verification System',
                    content: `
                        <div class="workflow-steps">
                            <div class="workflow-step">
                                <div class="step-number">1</div>
                                <div class="step-content">
                                    <h5>OCR ID Scanning</h5>
                                    <p>Extract and validate information from customer ID documents</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">2</div>
                                <div class="step-content">
                                    <h5>Facial Recognition</h5>
                                    <p>Match customer face with ID photo for identity verification</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">3</div>
                                <div class="step-content">
                                    <h5>Age Verification</h5>
                                    <p>Automatic age calculation and legal drinking age validation</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">4</div>
                                <div class="step-content">
                                    <h5>Fraud Detection</h5>
                                    <p>AI-powered detection of fake or tampered documents</p>
                                </div>
                            </div>
                        </div>
                    `
                },
                'delivery-management': {
                    title: 'Delivery Management Suite',
                    content: `
                        <div class="workflow-steps">
                            <div class="workflow-step">
                                <div class="step-number">1</div>
                                <div class="step-content">
                                    <h5>Package Tracking</h5>
                                    <p>Real-time tracking of package status and location</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">2</div>
                                <div class="step-content">
                                    <h5>Proof of Delivery</h5>
                                    <p>Photo documentation and GPS coordinates for delivery confirmation</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">3</div>
                                <div class="step-content">
                                    <h5>Digital Signatures</h5>
                                    <p>Capture customer signatures for delivery acknowledgment</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">4</div>
                                <div class="step-content">
                                    <h5>Customer Communication</h5>
                                    <p>Direct communication channel with customers for delivery coordination</p>
                                </div>
                            </div>
                        </div>
                    `
                },
                'earnings-analytics': {
                    title: 'Earnings & Analytics Dashboard',
                    content: `
                        <div class="workflow-steps">
                            <div class="workflow-step">
                                <div class="step-number">1</div>
                                <div class="step-content">
                                    <h5>Real-time Earnings</h5>
                                    <p>Live tracking of earnings with detailed breakdown by delivery</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">2</div>
                                <div class="step-content">
                                    <h5>Performance Analytics</h5>
                                    <p>Detailed performance metrics including delivery time and customer ratings</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">3</div>
                                <div class="step-content">
                                    <h5>Bonus Calculations</h5>
                                    <p>Automatic calculation of performance bonuses and incentives</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">4</div>
                                <div class="step-content">
                                    <h5>Payout Management</h5>
                                    <p>Flexible payout options with instant and scheduled transfers</p>
                                </div>
                            </div>
                        </div>
                    `
                },
                'safety-features': {
                    title: 'Safety & Security Features',
                    content: `
                        <div class="workflow-steps">
                            <div class="workflow-step">
                                <div class="step-number">1</div>
                                <div class="step-content">
                                    <h5>Emergency Alerts</h5>
                                    <p>Instant emergency notifications to support team and authorities</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">2</div>
                                <div class="step-content">
                                    <h5>Panic Button</h5>
                                    <p>One-touch emergency button for immediate assistance</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">3</div>
                                <div class="step-content">
                                    <h5>Route Sharing</h5>
                                    <p>Share live location and route with family and support team</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">4</div>
                                <div class="step-content">
                                    <h5>24/7 Support</h5>
                                    <p>Round-the-clock support with insurance coverage for delivery agents</p>
                                </div>
                            </div>
                        </div>
                    `
                },
                // Admin demos
                'platform-analytics': {
                    title: 'Platform Analytics & Business Intelligence',
                    content: `
                        <div class="workflow-steps">
                            <div class="workflow-step">
                                <div class="step-number">1</div>
                                <div class="step-content">
                                    <h5>Real-time Dashboards</h5>
                                    <p>Live monitoring of platform metrics, user activity, and system performance</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">2</div>
                                <div class="step-content">
                                    <h5>Predictive Analytics</h5>
                                    <p>Machine learning models for demand forecasting and trend prediction</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">3</div>
                                <div class="step-content">
                                    <h5>Automated Reports</h5>
                                    <p>Scheduled generation of business reports and regulatory filings</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">4</div>
                                <div class="step-content">
                                    <h5>Custom Dashboards</h5>
                                    <p>Configurable dashboards for different stakeholders and use cases</p>
                                </div>
                            </div>
                        </div>
                    `
                },
                'user-lifecycle': {
                    title: 'User Lifecycle Management',
                    content: `
                        <div class="workflow-steps">
                            <div class="workflow-step">
                                <div class="step-number">1</div>
                                <div class="step-content">
                                    <h5>Onboarding Management</h5>
                                    <p>Streamlined user onboarding with verification and compliance checks</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">2</div>
                                <div class="step-content">
                                    <h5>Engagement Tracking</h5>
                                    <p>Monitor user engagement patterns and identify at-risk users</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">3</div>
                                <div class="step-content">
                                    <h5>Retention Analytics</h5>
                                    <p>Analyze user retention and implement targeted retention strategies</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">4</div>
                                <div class="step-content">
                                    <h5>Lifecycle Optimization</h5>
                                    <p>Optimize user journey and improve conversion at each stage</p>
                                </div>
                            </div>
                        </div>
                    `
                },
                'compliance-center': {
                    title: 'Compliance Control Center',
                    content: `
                        <div class="workflow-steps">
                            <div class="workflow-step">
                                <div class="step-number">1</div>
                                <div class="step-content">
                                    <h5>Automated Compliance Checks</h5>
                                    <p>Continuous monitoring of regulatory compliance across all operations</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">2</div>
                                <div class="step-content">
                                    <h5>Regulatory Reporting</h5>
                                    <p>Automated generation and submission of regulatory reports</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">3</div>
                                <div class="step-content">
                                    <h5>Audit Trail Management</h5>
                                    <p>Comprehensive logging and documentation for audit purposes</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">4</div>
                                <div class="step-content">
                                    <h5>Violation Alerts</h5>
                                    <p>Real-time alerts for potential compliance violations with corrective actions</p>
                                </div>
                            </div>
                        </div>
                    `
                },
                'fraud-detection': {
                    title: 'AI Fraud Detection System',
                    content: `
                        <div class="workflow-steps">
                            <div class="workflow-step">
                                <div class="step-number">1</div>
                                <div class="step-content">
                                    <h5>Machine Learning Detection</h5>
                                    <p>Advanced ML algorithms to identify fraudulent patterns and behaviors</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">2</div>
                                <div class="step-content">
                                    <h5>Behavioral Analysis</h5>
                                    <p>Analyze user behavior patterns to detect anomalies and suspicious activities</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">3</div>
                                <div class="step-content">
                                    <h5>Risk Scoring</h5>
                                    <p>Dynamic risk scoring for transactions and user activities</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">4</div>
                                <div class="step-content">
                                    <h5>Automated Prevention</h5>
                                    <p>Automatic blocking of high-risk transactions with manual review options</p>
                                </div>
                            </div>
                        </div>
                    `
                },
                'operations-center': {
                    title: 'Operations Command Center',
                    content: `
                        <div class="workflow-steps">
                            <div class="workflow-step">
                                <div class="step-number">1</div>
                                <div class="step-content">
                                    <h5>Real-time Monitoring</h5>
                                    <p>24/7 monitoring of platform operations, performance, and user activities</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">2</div>
                                <div class="step-content">
                                    <h5>Incident Management</h5>
                                    <p>Automated incident detection and response with escalation procedures</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">3</div>
                                <div class="step-content">
                                    <h5>Performance Optimization</h5>
                                    <p>Continuous optimization of system performance and resource utilization</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">4</div>
                                <div class="step-content">
                                    <h5>System Health Tracking</h5>
                                    <p>Comprehensive health monitoring with predictive maintenance alerts</p>
                                </div>
                            </div>
                        </div>
                    `
                },
                'revenue-optimization': {
                    title: 'Revenue Optimization Suite',
                    content: `
                        <div class="workflow-steps">
                            <div class="workflow-step">
                                <div class="step-number">1</div>
                                <div class="step-content">
                                    <h5>Pricing Optimization</h5>
                                    <p>Dynamic pricing strategies based on demand, competition, and market conditions</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">2</div>
                                <div class="step-content">
                                    <h5>Commission Tracking</h5>
                                    <p>Automated calculation and tracking of commissions across all stakeholders</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">3</div>
                                <div class="step-content">
                                    <h5>Financial Forecasting</h5>
                                    <p>Predictive financial modeling and revenue forecasting</p>
                                </div>
                            </div>
                            <div class="workflow-step">
                                <div class="step-number">4</div>
                                <div class="step-content">
                                    <h5>Profit Maximization</h5>
                                    <p>AI-driven recommendations for profit optimization and cost reduction</p>
                                </div>
                            </div>
                        </div>
                    `
                }
            };

            const demo = demoContent[feature];
            if (demo) {
                document.getElementById('modal-title').textContent = demo.title;
                document.getElementById('modal-body').innerHTML = demo.content;
                document.getElementById('demo-modal').style.display = 'block';
                showNotification('Feature demo activated!');
            }
        }

        function closeModal() {
            document.getElementById('demo-modal').style.display = 'none';
        }

        function showNotification(message) {
            const notification = document.getElementById('notification');
            notification.textContent = message;
            notification.classList.add('show');
            setTimeout(() => {
                notification.classList.remove('show');
            }, 3000);
        }

        // Close modal when clicking outside
        window.onclick = function(event) {
            const modal = document.getElementById('demo-modal');
            if (event.target === modal) {
                closeModal();
            }
        }

        // Initialize with customer interface
        document.addEventListener('DOMContentLoaded', function() {
            // Add some loading animation or initialization logic here
            console.log('LiquorLink Pro initialized successfully');
        });
    </script>
<script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'967651aab1f8182b',t:'MTc1Mzg5Mzg0OS4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>

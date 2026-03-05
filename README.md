[limitless_youth_fc_app (1).html](https://github.com/user-attachments/files/25779574/limitless_youth_fc_app.1.html)
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Limitless Youth FC - Team Management</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #1a1a2e 0%, #16213e 50%, #0f3460 100%);
            min-height: 100vh;
            color: #fff;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
        }

        .logo {
            text-align: center;
            padding: 30px 0;
            animation: fadeInDown 1s ease;
        }

        .logo h1 {
            font-size: 3em;
            background: linear-gradient(45deg, #e94560, #ff6b6b, #feca57);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            text-transform: uppercase;
            letter-spacing: 3px;
            text-shadow: 0 0 30px rgba(233, 69, 96, 0.5);
        }

        .logo p {
            color: #a0a0a0;
            margin-top: 10px;
            font-size: 1.2em;
        }

        /* Login/Register Selection */
        .auth-selection {
            display: flex;
            justify-content: center;
            gap: 30px;
            margin: 40px 0;
            flex-wrap: wrap;
        }

        .auth-card {
            background: rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 20px;
            padding: 40px;
            width: 300px;
            text-align: center;
            cursor: pointer;
            transition: all 0.3s ease;
            animation: fadeInUp 0.8s ease;
        }

        .auth-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 20px 40px rgba(233, 69, 96, 0.3);
            border-color: #e94560;
        }

        .auth-card i {
            font-size: 3em;
            margin-bottom: 20px;
            color: #e94560;
        }

        .auth-card h3 {
            font-size: 1.5em;
            margin-bottom: 10px;
        }

        /* Forms */
        .form-container {
            background: rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(10px);
            border-radius: 20px;
            padding: 40px;
            max-width: 500px;
            margin: 0 auto;
            border: 1px solid rgba(255, 255, 255, 0.1);
            animation: fadeIn 0.5s ease;
        }

        .form-group {
            margin-bottom: 25px;
        }

        .form-group label {
            display: block;
            margin-bottom: 8px;
            color: #a0a0a0;
            font-weight: 500;
        }

        .form-group input,
        .form-group select {
            width: 100%;
            padding: 15px;
            border: 2px solid rgba(255, 255, 255, 0.1);
            border-radius: 10px;
            background: rgba(0, 0, 0, 0.3);
            color: #fff;
            font-size: 1em;
            transition: all 0.3s ease;
        }

        .form-group input:focus,
        .form-group select:focus {
            outline: none;
            border-color: #e94560;
            box-shadow: 0 0 10px rgba(233, 69, 96, 0.3);
        }

        .btn {
            width: 100%;
            padding: 15px;
            border: none;
            border-radius: 10px;
            background: linear-gradient(45deg, #e94560, #ff6b6b);
            color: #fff;
            font-size: 1.1em;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s ease;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 10px 20px rgba(233, 69, 96, 0.4);
        }

        .btn-secondary {
            background: transparent;
            border: 2px solid #e94560;
            margin-top: 10px;
        }

        .btn-secondary:hover {
            background: #e94560;
        }

        .btn-link {
            background: transparent;
            border: none;
            color: #e94560;
            text-decoration: underline;
            cursor: pointer;
            font-size: 0.9em;
            margin-top: 15px;
        }

        /* Dashboard */
        .dashboard {
            display: none;
            animation: fadeIn 0.5s ease;
        }

        .dashboard-header {
            background: rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(10px);
            border-radius: 15px;
            padding: 20px;
            margin-bottom: 30px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 20px;
        }

        .user-info {
            display: flex;
            align-items: center;
            gap: 15px;
        }

        .user-avatar {
            width: 60px;
            height: 60px;
            border-radius: 50%;
            background: linear-gradient(45deg, #e94560, #ff6b6b);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.5em;
            font-weight: bold;
            cursor: pointer;
            position: relative;
            overflow: hidden;
        }

        .user-avatar img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .user-details h3 {
            color: #fff;
            margin-bottom: 5px;
        }

        .user-details p {
            color: #a0a0a0;
            font-size: 0.9em;
        }

        .nav-tabs {
            display: flex;
            gap: 10px;
            flex-wrap: wrap;
        }

        .nav-tab {
            padding: 10px 20px;
            background: rgba(255, 255, 255, 0.1);
            border: none;
            border-radius: 25px;
            color: #fff;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .nav-tab.active,
        .nav-tab:hover {
            background: #e94560;
        }

        /* Cards */
        .card {
            background: rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(10px);
            border-radius: 15px;
            padding: 25px;
            margin-bottom: 20px;
            border: 1px solid rgba(255, 255, 255, 0.1);
            transition: all 0.3s ease;
        }

        .card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
        }

        .card-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 15px;
        }

        .card-title {
            font-size: 1.3em;
            color: #fff;
        }

        .badge {
            padding: 5px 15px;
            border-radius: 20px;
            font-size: 0.8em;
            font-weight: bold;
        }

        .badge-upcoming {
            background: #feca57;
            color: #000;
        }

        .badge-completed {
            background: #48dbfb;
            color: #000;
        }

        .badge-pending {
            background: #ff9ff3;
            color: #000;
        }

        /* Match Card */
        .match-card {
            display: grid;
            grid-template-columns: 1fr auto 1fr;
            gap: 20px;
            align-items: center;
            text-align: center;
        }

        .team {
            display: flex;
            flex-direction: column;
            align-items: center;
        }

        .team-logo {
            width: 80px;
            height: 80px;
            border-radius: 50%;
            background: rgba(255, 255, 255, 0.1);
            display: flex;
            align-items: center;
            justify-content: center;
            margin-bottom: 10px;
            font-size: 2em;
            overflow: hidden;
        }

        .team-logo img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .vs {
            font-size: 1.5em;
            font-weight: bold;
            color: #e94560;
        }

        .match-details {
            grid-column: 1 / -1;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
            gap: 15px;
            margin-top: 20px;
            padding-top: 20px;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
        }

        .match-detail {
            text-align: center;
        }

        .match-detail i {
            color: #e94560;
            margin-bottom: 5px;
            display: block;
            font-size: 1.2em;
        }

        .match-detail-label {
            font-size: 0.8em;
            color: #a0a0a0;
        }

        .match-detail-value {
            font-weight: bold;
            color: #fff;
        }

        /* Match Poster */
        .match-poster {
            width: 100%;
            max-width: 300px;
            height: 400px;
            border-radius: 10px;
            overflow: hidden;
            margin: 20px auto;
            position: relative;
            cursor: pointer;
            border: 2px dashed rgba(255, 255, 255, 0.3);
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            background: rgba(0, 0, 0, 0.2);
        }

        .match-poster.has-image {
            border: none;
        }

        .match-poster img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .poster-upload-text {
            text-align: center;
            color: #a0a0a0;
        }

        .poster-upload-text i {
            font-size: 3em;
            margin-bottom: 10px;
            display: block;
        }

        /* Stats Form */
        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
            margin-top: 20px;
        }

        .stat-input {
            text-align: center;
        }

        .stat-input label {
            display: block;
            margin-bottom: 10px;
            color: #a0a0a0;
        }

        .stat-number {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 15px;
        }

        .stat-btn {
            width: 40px;
            height: 40px;
            border-radius: 50%;
            border: none;
            background: #e94560;
            color: #fff;
            font-size: 1.2em;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .stat-btn:hover {
            transform: scale(1.1);
        }

        .stat-value {
            font-size: 2em;
            font-weight: bold;
            min-width: 50px;
        }

        /* Notifications */
        .notification-panel {
            position: fixed;
            top: 20px;
            right: 20px;
            max-width: 350px;
            z-index: 1000;
        }

        .notification {
            background: rgba(233, 69, 96, 0.95);
            color: #fff;
            padding: 15px 20px;
            border-radius: 10px;
            margin-bottom: 10px;
            animation: slideInRight 0.5s ease;
            box-shadow: 0 5px 20px rgba(0, 0, 0, 0.3);
            cursor: pointer;
        }

        .notification:hover {
            transform: translateX(-5px);
        }

        /* Profile Customization */
        .profile-section {
            display: grid;
            grid-template-columns: 1fr 2fr;
            gap: 30px;
            margin-top: 20px;
        }

        .profile-image-section {
            text-align: center;
        }

        .profile-image {
            width: 150px;
            height: 150px;
            border-radius: 50%;
            background: linear-gradient(45deg, #e94560, #ff6b6b);
            margin: 0 auto 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 3em;
            cursor: pointer;
            position: relative;
            overflow: hidden;
            border: 4px solid rgba(255, 255, 255, 0.2);
        }

        .profile-image img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .profile-image:hover::after {
            content: "📷";
            position: absolute;
            background: rgba(0, 0, 0, 0.7);
            width: 100%;
            height: 100%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 0.5em;
        }

        /* Player List */
        .player-list {
            display: grid;
            gap: 15px;
        }

        .player-item {
            background: rgba(255, 255, 255, 0.05);
            border-radius: 10px;
            padding: 15px;
            display: flex;
            align-items: center;
            gap: 15px;
            transition: all 0.3s ease;
        }

        .player-item:hover {
            background: rgba(255, 255, 255, 0.1);
            transform: translateX(5px);
        }

        .player-avatar-small {
            width: 50px;
            height: 50px;
            border-radius: 50%;
            background: linear-gradient(45deg, #e94560, #ff6b6b);
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
            overflow: hidden;
        }

        .player-avatar-small img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .player-info {
            flex: 1;
        }

        .player-name {
            font-weight: bold;
            margin-bottom: 3px;
        }

        .player-team {
            font-size: 0.9em;
            color: #a0a0a0;
        }

        .player-status {
            padding: 5px 10px;
            border-radius: 15px;
            font-size: 0.8em;
        }

        .status-pending {
            background: #feca57;
            color: #000;
        }

        .status-approved {
            background: #1dd1a1;
            color: #000;
        }

        /* Hidden File Input */
        input[type="file"] {
            display: none;
        }

        /* Animations */
        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }

        @keyframes fadeInDown {
            from {
                opacity: 0;
                transform: translateY(-30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes slideInRight {
            from {
                opacity: 0;
                transform: translateX(100px);
            }
            to {
                opacity: 1;
                transform: translateX(0);
            }
        }

        /* Responsive */
        @media (max-width: 768px) {
            .match-card {
                grid-template-columns: 1fr;
            }

            .vs {
                transform: rotate(90deg);
                margin: 10px 0;
            }

            .profile-section {
                grid-template-columns: 1fr;
            }

            .dashboard-header {
                flex-direction: column;
                text-align: center;
            }
        }

        /* Loading Screen */
        .loading-screen {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: #1a1a2e;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            z-index: 9999;
            transition: opacity 0.5s ease;
        }

        .loader {
            width: 60px;
            height: 60px;
            border: 4px solid rgba(233, 69, 96, 0.3);
            border-top-color: #e94560;
            border-radius: 50%;
            animation: spin 1s linear infinite;
        }

        @keyframes spin {
            to { transform: rotate(360deg); }
        }

        .hidden {
            display: none !important;
        }

        /* Success Message */
        .success-message {
            background: #1dd1a1;
            color: #000;
            padding: 15px;
            border-radius: 10px;
            text-align: center;
            margin: 20px 0;
            animation: fadeIn 0.5s ease;
        }

        /* Admin Panel Specific */
        .admin-actions {
            display: flex;
            gap: 10px;
            margin-top: 10px;
        }

        .btn-small {
            padding: 8px 15px;
            font-size: 0.9em;
            flex: 1;
        }

        .btn-approve {
            background: #1dd1a1;
        }

        .btn-reject {
            background: #ff6b6b;
        }

        /* Toggle links */
        .toggle-form {
            text-align: center;
            margin-top: 20px;
            color: #a0a0a0;
        }

        .toggle-form a {
            color: #e94560;
            cursor: pointer;
            text-decoration: underline;
        }
    </style>
</head>
<body>
    <!-- Loading Screen -->
    <div class="loading-screen" id="loadingScreen">
        <div class="loader"></div>
        <p style="margin-top: 20px; color: #e94560;">Loading Limitless Youth FC...</p>
    </div>

    <!-- Notification Panel -->
    <div class="notification-panel" id="notificationPanel"></div>

    <!-- Main Container -->
    <div class="container">
        <!-- Logo -->
        <div class="logo">
            <h1>⚽ Limitless Youth FC</h1>
            <p>Limitless Youth Football Club</p>
        </div>

        <!-- Auth Selection -->
        <div id="authSelection" class="auth-selection">
            <div class="auth-card" onclick="showPlayerOptions()">
                <div style="font-size: 3em; margin-bottom: 15px;">👤</div>
                <h3>Player</h3>
                <p>Login or Register</p>
            </div>
            <div class="auth-card" onclick="showCoachLogin()">
                <div style="font-size: 3em; margin-bottom: 15px;">👔</div>
                <h3>Coach/Admin</h3>
                <p>Manage team & matches</p>
            </div>
        </div>

        <!-- Player Options (Login or Register) -->
        <div id="playerOptions" class="form-container hidden">
            <h2 style="text-align: center; margin-bottom: 30px; color: #e94560;">Player Access</h2>
            <button class="btn" onclick="showPlayerLogin()" style="margin-bottom: 15px;">Login (Existing Player)</button>
            <button class="btn btn-secondary" onclick="showPlayerRegister()">Register (New Player)</button>
            <button type="button" class="btn btn-secondary" onclick="showAuthSelection()" style="margin-top: 10px;">Back</button>
        </div>

        <!-- Player Login Form -->
        <div id="playerLoginForm" class="form-container hidden">
            <h2 style="text-align: center; margin-bottom: 30px; color: #e94560;">Player Login</h2>
            <form onsubmit="handlePlayerLogin(event)">
                <div class="form-group">
                    <label>Email</label>
                    <input type="email" id="playerLoginEmail" required placeholder="your@email.com">
                </div>
                <div class="form-group">
                    <label>Password</label>
                    <input type="password" id="playerLoginPassword" required placeholder="Enter password">
                </div>
                <button type="submit" class="btn">Login</button>
                <div class="toggle-form">
                    <p>Don't have an account? <a onclick="showPlayerRegister()">Register here</a></p>
                </div>
                <button type="button" class="btn btn-secondary" onclick="showPlayerOptions()">Back</button>
            </form>
        </div>

        <!-- Player Registration Form -->
        <div id="playerRegisterForm" class="form-container hidden">
            <h2 style="text-align: center; margin-bottom: 30px; color: #e94560;">Player Registration</h2>
            <form onsubmit="handlePlayerRegister(event)">
                <div class="form-group">
                    <label>Full Name</label>
                    <input type="text" id="playerName" required placeholder="Enter your full name">
                </div>
                <div class="form-group">
                    <label>Age Group</label>
                    <select id="ageGroup" required>
                        <option value="">Select Age Group</option>
                        <option value="Under 8">Under 8</option>
                        <option value="Under 9">Under 9</option>
                        <option value="Under 10">Under 10</option>
                        <option value="Under 11">Under 11</option>
                        <option value="Under 12">Under 12</option>
                        <option value="Under 13">Under 13</option>
                        <option value="Under 14">Under 14</option>
                    </select>
                </div>
                <div class="form-group">
                    <label>Email</label>
                    <input type="email" id="playerEmail" required placeholder="your@email.com">
                </div>
                <div class="form-group">
                    <label>Password</label>
                    <input type="password" id="playerPassword" required placeholder="Create password">
                </div>
                <button type="submit" class="btn">Continue</button>
                <div class="toggle-form">
                    <p>Already registered? <a onclick="showPlayerLogin()">Login here</a></p>
                </div>
                <button type="button" class="btn btn-secondary" onclick="showPlayerOptions()">Back</button>
            </form>
        </div>

        <!-- Waiting Approval Screen -->
        <div id="waitingApproval" class="form-container hidden">
            <div style="text-align: center; padding: 40px;">
                <div style="font-size: 4em; margin-bottom: 20px;">⏳</div>
                <h2 style="color: #e94560; margin-bottom: 15px;">Waiting for Approval</h2>
                <p style="color: #a0a0a0; margin-bottom: 30px;">Your registration has been sent to the admin. Please wait for approval.</p>
                <button class="btn" onclick="showAuthSelection()">Back to Home</button>
            </div>
        </div>

        <!-- Approval Success Screen -->
        <div id="approvalSuccess" class="form-container hidden">
            <div style="text-align: center; padding: 40px;">
                <div style="font-size: 4em; margin-bottom: 20px;">✅</div>
                <h2 style="color: #1dd1a1; margin-bottom: 15px;">Registration Approved!</h2>
                <p style="color: #a0a0a0; margin-bottom: 30px;">Your account has been approved. You can now login to access your dashboard.</p>
                <button class="btn" onclick="showPlayerLogin()">Login Now</button>
            </div>
        </div>

        <!-- Coach Login -->
        <div id="coachLoginForm" class="form-container hidden">
            <h2 style="text-align: center; margin-bottom: 30px; color: #e94560;">Coach Login</h2>
            <form onsubmit="handleCoachLogin(event)">
                <div class="form-group">
                    <label>Email</label>
                    <input type="email" id="coachEmail" required placeholder="coach@limitlessyouthfc.com">
                </div>
                <div class="form-group">
                    <label>Password</label>
                    <input type="password" id="coachPassword" required placeholder="Enter password">
                </div>
                <button type="submit" class="btn">Login</button>
                <button type="button" class="btn btn-secondary" onclick="showAuthSelection()">Back</button>
            </form>
        </div>

        <!-- Coach Dashboard -->
        <div id="coachDashboard" class="dashboard">
            <div class="dashboard-header">
                <div class="user-info">
                    <div class="user-avatar" onclick="document.getElementById('coachAvatarInput').click()">
                        <span id="coachAvatarInitial">C</span>
                        <img id="coachAvatarImg" class="hidden">
                    </div>
                    <input type="file" id="coachAvatarInput" accept="image/*" onchange="updateAvatar(this, 'coach')">
                    <div class="user-details">
                        <h3 id="coachNameDisplay">Coach</h3>
                        <p>Admin • Limitless Youth FC</p>
                    </div>
                </div>
                <div class="nav-tabs">
                    <button class="nav-tab active" onclick="showCoachTab('matches')">Matches</button>
                    <button class="nav-tab" onclick="showCoachTab('players')">Players</button>
                    <button class="nav-tab" onclick="showCoachTab('create')">Create Match</button>
                    <button class="nav-tab" onclick="logout()">Logout</button>
                </div>
            </div>

            <!-- Matches Tab -->
            <div id="coachMatchesTab">
                <h2 style="margin-bottom: 20px;">Upcoming Matches</h2>
                <div id="coachMatchesList"></div>
            </div>

            <!-- Players Tab -->
            <div id="coachPlayersTab" class="hidden">
                <h2 style="margin-bottom: 20px;">Player Management</h2>
                <div class="card">
                    <h3 style="margin-bottom: 15px; color: #e94560;">Pending Approvals</h3>
                    <div id="pendingPlayersList" class="player-list"></div>
                </div>
                <div class="card" style="margin-top: 20px;">
                    <h3 style="margin-bottom: 15px; color: #1dd1a1;">Approved Players</h3>
                    <div id="approvedPlayersList" class="player-list"></div>
                </div>
            </div>

            <!-- Create Match Tab -->
            <div id="coachCreateTab" class="hidden">
                <div class="card">
                    <h2 style="margin-bottom: 20px; color: #e94560;">Create New Match</h2>
                    <form onsubmit="handleCreateMatch(event)">
                        <div class="form-group">
                            <label>Opponent Team</label>
                            <input type="text" id="opponentTeam" required placeholder="Enter opponent team name">
                        </div>
                        <div class="form-group">
                            <label>Match Date</label>
                            <input type="date" id="matchDate" required>
                        </div>
                        <div class="form-group">
                            <label>Match Time</label>
                            <input type="time" id="matchTime" required>
                        </div>
                        <div class="form-group">
                            <label>Venue</label>
                            <input type="text" id="matchVenue" required placeholder="Enter venue">
                        </div>
                        <div class="form-group">
                            <label>Age Group</label>
                            <select id="matchAgeGroup" required>
                                <option value="">Select Age Group</option>
                                <option value="Under 8">Under 8</option>
                                <option value="Under 9">Under 9</option>
                                <option value="Under 10">Under 10</option>
                                <option value="Under 11">Under 11</option>
                                <option value="Under 12">Under 12</option>
                                <option value="Under 13">Under 13</option>
                                <option value="Under 14">Under 14</option>
                            </select>
                        </div>
                        <div class="form-group">
                            <label>Match Poster</label>
                            <div class="match-poster" id="matchPosterUpload" onclick="document.getElementById('matchPosterInput').click()">
                                <div class="poster-upload-text">
                                    <span style="font-size: 3em;">📸</span>
                                    <p>Click to upload match poster</p>
                                </div>
                                <img id="matchPosterPreview" class="hidden">
                            </div>
                            <input type="file" id="matchPosterInput" accept="image/*" onchange="previewMatchPoster(this)">
                        </div>
                        <button type="submit" class="btn">Create Match</button>
                    </form>
                </div>
            </div>
        </div>

        <!-- Player Dashboard -->
        <div id="playerDashboard" class="dashboard">
            <div class="dashboard-header">
                <div class="user-info">
                    <div class="user-avatar" onclick="document.getElementById('playerAvatarInput').click()">
                        <span id="playerAvatarInitial">P</span>
                        <img id="playerAvatarImg" class="hidden">
                    </div>
                    <input type="file" id="playerAvatarInput" accept="image/*" onchange="updateAvatar(this, 'player')">
                    <div class="user-details">
                        <h3 id="playerNameDisplay">Player</h3>
                        <p id="playerTeamDisplay">Team • Limitless Youth FC</p>
                    </div>
                </div>
                <div class="nav-tabs">
                    <button class="nav-tab active" onclick="showPlayerTab('matches')">Matches</button>
                    <button class="nav-tab" onclick="showPlayerTab('stats')">My Stats</button>
                    <button class="nav-tab" onclick="showPlayerTab('profile')">Profile</button>
                    <button class="nav-tab" onclick="logout()">Logout</button>
                </div>
            </div>

            <!-- Player Matches Tab -->
            <div id="playerMatchesTab">
                <h2 style="margin-bottom: 20px;">My Matches</h2>
                <div id="playerMatchesList"></div>
            </div>

            <!-- Player Stats Tab -->
            <div id="playerStatsTab" class="hidden">
                <div class="card">
                    <h2 style="margin-bottom: 20px; color: #e94560;">My Statistics</h2>
                    <div class="stats-grid">
                        <div class="stat-input">
                            <label>Total Goals</label>
                            <div class="stat-number">
                                <button class="stat-btn" onclick="updateStat('goals', -1)">-</button>
                                <span class="stat-value" id="totalGoals">0</span>
                                <button class="stat-btn" onclick="updateStat('goals', 1)">+</button>
                            </div>
                        </div>
                        <div class="stat-input">
                            <label>Total Assists</label>
                            <div class="stat-number">
                                <button class="stat-btn" onclick="updateStat('assists', -1)">-</button>
                                <span class="stat-value" id="totalAssists">0</span>
                                <button class="stat-btn" onclick="updateStat('assists', 1)">+</button>
                            </div>
                        </div>
                        <div class="stat-input">
                            <label>Matches Played</label>
                            <div class="stat-number">
                                <button class="stat-btn" onclick="updateStat('matches', -1)">-</button>
                                <span class="stat-value" id="totalMatches">0</span>
                                <button class="stat-btn" onclick="updateStat('matches', 1)">+</button>
                            </div>
                        </div>
                    </div>
                    <button class="btn" style="margin-top: 20px;" onclick="saveStats()">Save Statistics</button>
                </div>

                <div class="card" style="margin-top: 20px;">
                    <h3 style="margin-bottom: 15px; color: #e94560;">Post-Match Stats</h3>
                    <p style="color: #a0a0a0; margin-bottom: 15px;">Select a completed match to add your stats:</p>
                    <div id="completedMatchesForStats"></div>
                </div>
            </div>

            <!-- Player Profile Tab -->
            <div id="playerProfileTab" class="hidden">
                <div class="card">
                    <h2 style="margin-bottom: 20px; color: #e94560;">Customize Profile</h2>
                    <div class="profile-section">
                        <div class="profile-image-section">
                            <div class="profile-image" onclick="document.getElementById('profileImageInput').click()">
                                <span id="profileImageInitial" style="font-size: 2em;">P</span>
                                <img id="profileImageImg" class="hidden">
                            </div>
                            <input type="file" id="profileImageInput" accept="image/*" onchange="updateProfileImage(this)">
                            <p style="color: #a0a0a0; font-size: 0.9em;">Click to change photo</p>
                        </div>
                        <div>
                            <div class="form-group">
                                <label>Display Name</label>
                                <input type="text" id="profileDisplayName" placeholder="How you want to be called">
                            </div>
                            <div class="form-group">
                                <label>Favorite Position</label>
                                <select id="profilePosition">
                                    <option value="">Select Position</option>
                                    <option value="Goalkeeper">Goalkeeper</option>
                                    <option value="Defender">Defender</option>
                                    <option value="Midfielder">Midfielder</option>
                                    <option value="Forward">Forward</option>
                                </select>
                            </div>
                            <div class="form-group">
                                <label>Bio</label>
                                <input type="text" id="profileBio" placeholder="Tell us about yourself">
                            </div>
                            <button class="btn" onclick="saveProfile()">Save Profile</button>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <script>
        // Data Storage
        let currentUser = null;
        let users = JSON.parse(localStorage.getItem('limitlessUsers')) || [];
        let matches = JSON.parse(localStorage.getItem('limitlessMatches')) || [];
        let notifications = JSON.parse(localStorage.getItem('limitlessNotifications')) || [];
        let stats = JSON.parse(localStorage.getItem('limitlessStats')) || {};
        let profiles = JSON.parse(localStorage.getItem('limitlessProfiles')) || {};

        // Initialize
        window.onload = function() {
            setTimeout(() => {
                document.getElementById('loadingScreen').style.opacity = '0';
                setTimeout(() => {
                    document.getElementById('loadingScreen').classList.add('hidden');
                }, 500);
            }, 1500);

            // Check for existing session
            const savedUser = localStorage.getItem('currentUser');
            if (savedUser) {
                currentUser = JSON.parse(savedUser);
                if (currentUser.role === 'coach') {
                    showCoachDashboard();
                } else if (currentUser.status === 'approved') {
                    showPlayerDashboard();
                } else {
                    // If pending, show waiting screen
                    showWaitingApproval();
                }
            }
        };

        // Navigation Functions
        function showAuthSelection() {
            hideAllScreens();
            document.getElementById('authSelection').classList.remove('hidden');
        }

        function showPlayerOptions() {
            hideAllScreens();
            document.getElementById('playerOptions').classList.remove('hidden');
        }

        function showPlayerLogin() {
            hideAllScreens();
            document.getElementById('playerLoginForm').classList.remove('hidden');
        }

        function showPlayerRegister() {
            hideAllScreens();
            document.getElementById('playerRegisterForm').classList.remove('hidden');
        }

        function showWaitingApproval() {
            hideAllScreens();
            document.getElementById('waitingApproval').classList.remove('hidden');
        }

        function showCoachLogin() {
            hideAllScreens();
            document.getElementById('coachLoginForm').classList.remove('hidden');
        }

        function hideAllScreens() {
            document.getElementById('authSelection').classList.add('hidden');
            document.getElementById('playerOptions').classList.add('hidden');
            document.getElementById('playerLoginForm').classList.add('hidden');
            document.getElementById('playerRegisterForm').classList.add('hidden');
            document.getElementById('waitingApproval').classList.add('hidden');
            document.getElementById('approvalSuccess').classList.add('hidden');
            document.getElementById('coachLoginForm').classList.add('hidden');
            document.getElementById('coachDashboard').style.display = 'none';
            document.getElementById('playerDashboard').style.display = 'none';
        }

        // Player Login
        function handlePlayerLogin(e) {
            e.preventDefault();
            const email = document.getElementById('playerLoginEmail').value;
            const password = document.getElementById('playerLoginPassword').value;

            const player = users.find(u => u.email === email && u.password === password && u.role === 'player');

            if (player) {
                if (player.status === 'approved') {
                    currentUser = player;
                    localStorage.setItem('currentUser', JSON.stringify(currentUser));
                    showPlayerDashboard();
                    showNotification(`Welcome back, ${player.name}!`);
                } else {
                    showWaitingApproval();
                }
            } else {
                showNotification('Invalid email or password!', 'error');
            }
        }

        // Player Registration
        function handlePlayerRegister(e) {
            e.preventDefault();
            const name = document.getElementById('playerName').value;
            const ageGroup = document.getElementById('ageGroup').value;
            const email = document.getElementById('playerEmail').value;
            const password = document.getElementById('playerPassword').value;

            // Check if email already exists
            if (users.find(u => u.email === email)) {
                showNotification('Email already registered! Please login.', 'error');
                return;
            }

            const newPlayer = {
                id: Date.now(),
                name: name,
                ageGroup: ageGroup,
                email: email,
                password: password,
                role: 'player',
                status: 'pending',
                joinDate: new Date().toISOString()
            };

            users.push(newPlayer);
            localStorage.setItem('limitlessUsers', JSON.stringify(users));

            // Create notification for coach
            const notification = {
                id: Date.now(),
                type: 'new_player',
                message: `New player registration: ${name} (${ageGroup})`,
                playerId: newPlayer.id,
                read: false,
                timestamp: new Date().toISOString()
            };
            notifications.push(notification);
            localStorage.setItem('limitlessNotifications', JSON.stringify(notifications));

            // Show waiting screen
            hideAllScreens();
            document.getElementById('waitingApproval').classList.remove('hidden');

            showNotification('Registration submitted! Waiting for admin approval.');
        }

        // Coach Login
        function handleCoachLogin(e) {
            e.preventDefault();
            const email = document.getElementById('coachEmail').value;
            const password = document.getElementById('coachPassword').value;

            // Default coach credentials for demo
            if (email === 'coach@limitlessyouthfc.com' && password === 'admin123') {
                currentUser = {
                    id: 'coach1',
                    name: 'Head Coach',
                    email: email,
                    role: 'coach'
                };
                localStorage.setItem('currentUser', JSON.stringify(currentUser));
                showCoachDashboard();
                showNotification('Welcome back, Coach!');
            } else {
                showNotification('Invalid credentials!', 'error');
            }
        }

        // Show Dashboards
        function showCoachDashboard() {
            hideAllScreens();
            document.getElementById('coachDashboard').style.display = 'block';
            document.getElementById('coachNameDisplay').textContent = currentUser.name;
            loadCoachMatches();
            loadPendingPlayers();
            checkNotifications();
        }

        function showPlayerDashboard() {
            hideAllScreens();
            document.getElementById('playerDashboard').style.display = 'block';
            document.getElementById('playerNameDisplay').textContent = currentUser.name;
            document.getElementById('playerTeamDisplay').textContent = `${currentUser.ageGroup} • Limitless Youth FC`;
            document.getElementById('playerAvatarInitial').textContent = currentUser.name.charAt(0);
            loadPlayerMatches();
            loadPlayerStats();
            loadPlayerProfile();
        }

        // Coach Tabs
        function showCoachTab(tab) {
            document.querySelectorAll('#coachDashboard .nav-tab').forEach(t => t.classList.remove('active'));
            event.target.classList.add('active');

            document.getElementById('coachMatchesTab').classList.add('hidden');
            document.getElementById('coachPlayersTab').classList.add('hidden');
            document.getElementById('coachCreateTab').classList.add('hidden');

            if (tab === 'matches') {
                document.getElementById('coachMatchesTab').classList.remove('hidden');
                loadCoachMatches();
            } else if (tab === 'players') {
                document.getElementById('coachPlayersTab').classList.remove('hidden');
                loadPendingPlayers();
            } else if (tab === 'create') {
                document.getElementById('coachCreateTab').classList.remove('hidden');
            }
        }

        // Player Tabs
        function showPlayerTab(tab) {
            document.querySelectorAll('#playerDashboard .nav-tab').forEach(t => t.classList.remove('active'));
            event.target.classList.add('active');

            document.getElementById('playerMatchesTab').classList.add('hidden');
            document.getElementById('playerStatsTab').classList.add('hidden');
            document.getElementById('playerProfileTab').classList.add('hidden');

            if (tab === 'matches') {
                document.getElementById('playerMatchesTab').classList.remove('hidden');
            } else if (tab === 'stats') {
                document.getElementById('playerStatsTab').classList.remove('hidden');
                loadCompletedMatchesForStats();
            } else if (tab === 'profile') {
                document.getElementById('playerProfileTab').classList.remove('hidden');
            }
        }

        // Create Match
        function previewMatchPoster(input) {
            if (input.files && input.files[0]) {
                const reader = new FileReader();
                reader.onload = function(e) {
                    const preview = document.getElementById('matchPosterPreview');
                    const upload = document.getElementById('matchPosterUpload');
                    preview.src = e.target.result;
                    preview.classList.remove('hidden');
                    upload.classList.add('has-image');
                    upload.querySelector('.poster-upload-text').classList.add('hidden');
                };
                reader.readAsDataURL(input.files[0]);
            }
        }

        function handleCreateMatch(e) {
            e.preventDefault();
            const opponent = document.getElementById('opponentTeam').value;
            const date = document.getElementById('matchDate').value;
            const time = document.getElementById('matchTime').value;
            const venue = document.getElementById('matchVenue').value;
            const ageGroup = document.getElementById('matchAgeGroup').value;
            const posterPreview = document.getElementById('matchPosterPreview');

            const newMatch = {
                id: Date.now(),
                opponent: opponent,
                date: date,
                time: time,
                venue: venue,
                ageGroup: ageGroup,
                poster: posterPreview.src && !posterPreview.classList.contains('hidden') ? posterPreview.src : null,
                status: 'upcoming',
                createdBy: currentUser.id,
                createdAt: new Date().toISOString()
            };

            matches.push(newMatch);
            localStorage.setItem('limitlessMatches', JSON.stringify(matches));

            // Reset form
            e.target.reset();
            document.getElementById('matchPosterPreview').classList.add('hidden');
            document.getElementById('matchPosterPreview').src = '';
            document.getElementById('matchPosterUpload').classList.remove('has-image');
            document.querySelector('.poster-upload-text').classList.remove('hidden');

            showNotification('Match created successfully!');
            showCoachTab('matches');
        }

        // Load Matches
        function loadCoachMatches() {
            const container = document.getElementById('coachMatchesList');
            container.innerHTML = '';

            const sortedMatches = matches.sort((a, b) => new Date(b.date) - new Date(a.date));

            sortedMatches.forEach(match => {
                const matchCard = createMatchCard(match, true);
                container.appendChild(matchCard);
            });

            if (matches.length === 0) {
                container.innerHTML = '<p style="text-align: center; color: #a0a0a0; padding: 40px;">No matches created yet.</p>';
            }
        }

        function loadPlayerMatches() {
            const container = document.getElementById('playerMatchesList');
            container.innerHTML = '';

            const playerMatches = matches.filter(m => m.ageGroup === currentUser.ageGroup);
            const sortedMatches = playerMatches.sort((a, b) => new Date(b.date) - new Date(a.date));

            sortedMatches.forEach(match => {
                const matchCard = createMatchCard(match, false);
                container.appendChild(matchCard);
            });

            if (playerMatches.length === 0) {
                container.innerHTML = '<p style="text-align: center; color: #a0a0a0; padding: 40px;">No matches available for your age group.</p>';
            }
        }

        function createMatchCard(match, isCoach) {
            const card = document.createElement('div');
            card.className = 'card';

            const dateObj = new Date(match.date);
            const formattedDate = dateObj.toLocaleDateString('en-US', { weekday: 'long', year: 'numeric', month: 'long', day: 'numeric' });

            let posterHtml = '';
            if (match.poster) {
                posterHtml = `<div style="text-align: center; margin: 15px 0;"><img src="${match.poster}" style="max-width: 200px; border-radius: 10px; cursor: pointer;" onclick="window.open('${match.poster}', '_blank')"></div>`;
            }

            card.innerHTML = `
                <div class="card-header">
                    <span class="card-title">${match.ageGroup} Match</span>
                    <span class="badge badge-${match.status}">${match.status.toUpperCase()}</span>
                </div>
                <div class="match-card">
                    <div class="team">
                        <div class="team-logo">⚽</div>
                        <div style="font-weight: bold;">Limitless Youth FC</div>
                    </div>
                    <div class="vs">VS</div>
                    <div class="team">
                        <div class="team-logo">🏆</div>
                        <div style="font-weight: bold;">${match.opponent}</div>
                    </div>
                </div>
                ${posterHtml}
                <div class="match-details">
                    <div class="match-detail">
                        <span style="font-size: 1.2em;">📅</span>
                        <div class="match-detail-label">Date</div>
                        <div class="match-detail-value">${formattedDate}</div>
                    </div>
                    <div class="match-detail">
                        <span style="font-size: 1.2em;">🕐</span>
                        <div class="match-detail-label">Time</div>
                        <div class="match-detail-value">${match.time}</div>
                    </div>
                    <div class="match-detail">
                        <span style="font-size: 1.2em;">📍</span>
                        <div class="match-detail-label">Venue</div>
                        <div class="match-detail-value">${match.venue}</div>
                    </div>
                </div>
                ${isCoach ? `
                    <div class="admin-actions">
                        ${match.status === 'upcoming' ? `
                            <button class="btn btn-small btn-approve" onclick="markMatchComplete(${match.id})">Mark Complete</button>
                        ` : ''}
                        <button class="btn btn-small btn-reject" onclick="deleteMatch(${match.id})">Delete</button>
                    </div>
                ` : ''}
                ${!isCoach && match.status === 'completed' ? `
                    <button class="btn" style="margin-top: 15px;" onclick="openMatchStats(${match.id})">Add My Stats</button>
                ` : ''}
            `;

            return card;
        }

        // Player Management
        function loadPendingPlayers() {
            const pendingContainer = document.getElementById('pendingPlayersList');
            const approvedContainer = document.getElementById('approvedPlayersList');

            pendingContainer.innerHTML = '';
            approvedContainer.innerHTML = '';

            const pendingPlayers = users.filter(u => u.role === 'player' && u.status === 'pending');
            const approvedPlayers = users.filter(u => u.role === 'player' && u.status === 'approved');

            pendingPlayers.forEach(player => {
                const item = createPlayerItem(player, true);
                pendingContainer.appendChild(item);
            });

            approvedPlayers.forEach(player => {
                const item = createPlayerItem(player, false);
                approvedContainer.appendChild(item);
            });

            if (pendingPlayers.length === 0) {
                pendingContainer.innerHTML = '<p style="color: #a0a0a0; text-align: center;">No pending registrations</p>';
            }
            if (approvedPlayers.length === 0) {
                approvedContainer.innerHTML = '<p style="color: #a0a0a0; text-align: center;">No approved players yet</p>';
            }
        }

        function createPlayerItem(player, isPending) {
            const item = document.createElement('div');
            item.className = 'player-item';

            const profile = profiles[player.id] || {};
            const avatarUrl = profile.image;

            item.innerHTML = `
                <div class="player-avatar-small">
                    ${avatarUrl ? `<img src="${avatarUrl}">` : player.name.charAt(0)}
                </div>
                <div class="player-info">
                    <div class="player-name">${player.name}</div>
                    <div class="player-team">${player.ageGroup} • ${player.email}</div>
                </div>
                <span class="player-status ${isPending ? 'status-pending' : 'status-approved'}">
                    ${isPending ? 'Pending' : 'Approved'}
                </span>
                ${isPending ? `
                    <div class="admin-actions" style="margin-left: 10px;">
                        <button class="btn btn-small btn-approve" onclick="approvePlayer(${player.id})">Approve</button>
                        <button class="btn btn-small btn-reject" onclick="rejectPlayer(${player.id})">Reject</button>
                    </div>
                ` : ''}
            `;

            return item;
        }

        function approvePlayer(playerId) {
            const player = users.find(u => u.id === playerId);
            if (player) {
                player.status = 'approved';
                localStorage.setItem('limitlessUsers', JSON.stringify(users));

                showNotification(`Approved ${player.name}! They can now login.`);
                loadPendingPlayers();
            }
        }

        function rejectPlayer(playerId) {
            users = users.filter(u => u.id !== playerId);
            localStorage.setItem('limitlessUsers', JSON.stringify(users));
            loadPendingPlayers();
            showNotification('Player registration rejected');
        }

        // Match Actions
        function markMatchComplete(matchId) {
            const match = matches.find(m => m.id === matchId);
            if (match) {
                match.status = 'completed';
                localStorage.setItem('limitlessMatches', JSON.stringify(matches));
                loadCoachMatches();
                showNotification('Match marked as completed');
            }
        }

        function deleteMatch(matchId) {
            if (confirm('Are you sure you want to delete this match?')) {
                matches = matches.filter(m => m.id !== matchId);
                localStorage.setItem('limitlessMatches', JSON.stringify(matches));
                loadCoachMatches();
                showNotification('Match deleted');
            }
        }

        // Stats Management
        function loadPlayerStats() {
            const playerStats = stats[currentUser.id] || { goals: 0, assists: 0, matches: 0 };
            document.getElementById('totalGoals').textContent = playerStats.goals;
            document.getElementById('totalAssists').textContent = playerStats.assists;
            document.getElementById('totalMatches').textContent = playerStats.matches;
        }

        function updateStat(type, change) {
            const element = document.getElementById(`total${type.charAt(0).toUpperCase() + type.slice(1)}`);
            let value = parseInt(element.textContent) + change;
            if (value < 0) value = 0;
            element.textContent = value;
        }

        function saveStats() {
            const goals = parseInt(document.getElementById('totalGoals').textContent);
            const assists = parseInt(document.getElementById('totalAssists').textContent);
            const matches = parseInt(document.getElementById('totalMatches').textContent);

            stats[currentUser.id] = { goals, assists, matches };
            localStorage.setItem('limitlessStats', JSON.stringify(stats));
            showNotification('Statistics saved!');
        }

        function loadCompletedMatchesForStats() {
            const container = document.getElementById('completedMatchesForStats');
            container.innerHTML = '';

            const completedMatches = matches.filter(m => m.status === 'completed' && m.ageGroup === currentUser.ageGroup);

            completedMatches.forEach(match => {
                const div = document.createElement('div');
                div.className = 'card';
                div.style.marginBottom = '15px';
                div.innerHTML = `
                    <div style="display: flex; justify-content: space-between; align-items: center;">
                        <div>
                            <strong>vs ${match.opponent}</strong>
                            <div style="color: #a0a0a0; font-size: 0.9em;">${match.date}</div>
                        </div>
                        <button class="btn btn-small" onclick="openMatchStats(${match.id})">Add Stats</button>
                    </div>
                `;
                container.appendChild(div);
            });

            if (completedMatches.length === 0) {
                container.innerHTML = '<p style="color: #a0a0a0;">No completed matches yet.</p>';
            }
        }

        function openMatchStats(matchId) {
            const match = matches.find(m => m.id === matchId);
            if (!match) return;

            const goals = prompt(`How many goals did you score against ${match.opponent}?`, '0');
            const assists = prompt(`How many assists did you make against ${match.opponent}?`, '0');

            if (goals !== null && assists !== null) {
                // Save match-specific stats
                if (!stats[currentUser.id]) stats[currentUser.id] = { goals: 0, assists: 0, matches: 0, matchStats: {} };
                if (!stats[currentUser.id].matchStats) stats[currentUser.id].matchStats = {};

                stats[currentUser.id].matchStats[matchId] = {
                    goals: parseInt(goals) || 0,
                    assists: parseInt(assists) || 0,
                    date: new Date().toISOString()
                };

                // Update totals
                stats[currentUser.id].goals += parseInt(goals) || 0;
                stats[currentUser.id].assists += parseInt(assists) || 0;

                localStorage.setItem('limitlessStats', JSON.stringify(stats));
                loadPlayerStats();
                showNotification('Match stats saved!');
            }
        }

        // Profile Management
        function loadPlayerProfile() {
            const profile = profiles[currentUser.id] || {};
            document.getElementById('profileDisplayName').value = profile.displayName || '';
            document.getElementById('profilePosition').value = profile.position || '';
            document.getElementById('profileBio').value = profile.bio || '';

            if (profile.image) {
                document.getElementById('profileImageImg').src = profile.image;
                document.getElementById('profileImageImg').classList.remove('hidden');
                document.getElementById('profileImageInitial').classList.add('hidden');
            }
        }

        function updateProfileImage(input) {
            if (input.files && input.files[0]) {
                const reader = new FileReader();
                reader.onload = function(e) {
                    document.getElementById('profileImageImg').src = e.target.result;
                    document.getElementById('profileImageImg').classList.remove('hidden');
                    document.getElementById('profileImageInitial').classList.add('hidden');
                };
                reader.readAsDataURL(input.files[0]);
            }
        }

        function saveProfile() {
            profiles[currentUser.id] = {
                displayName: document.getElementById('profileDisplayName').value,
                position: document.getElementById('profilePosition').value,
                bio: document.getElementById('profileBio').value,
                image: document.getElementById('profileImageImg').classList.contains('hidden') ? null : document.getElementById('profileImageImg').src
            };
            localStorage.setItem('limitlessProfiles', JSON.stringify(profiles));
            showNotification('Profile saved!');
        }

        // Avatar Updates
        function updateAvatar(input, type) {
            if (input.files && input.files[0]) {
                const reader = new FileReader();
                reader.onload = function(e) {
                    const img = document.getElementById(`${type}AvatarImg`);
                    const initial = document.getElementById(`${type}AvatarInitial`);
                    img.src = e.target.result;
                    img.classList.remove('hidden');
                    initial.classList.add('hidden');
                };
                reader.readAsDataURL(input.files[0]);
            }
        }

        // Notifications
        function showNotification(message, type = 'success') {
            const panel = document.getElementById('notificationPanel');
            const notif = document.createElement('div');
            notif.className = 'notification';
            notif.textContent = message;
            notif.style.background = type === 'error' ? '#ff6b6b' : '#e94560';

            panel.appendChild(notif);

            setTimeout(() => {
                notif.style.opacity = '0';
                setTimeout(() => notif.remove(), 500);
            }, 3000);
        }

        function checkNotifications() {
            const unreadNotifications = notifications.filter(n => !n.read && n.type === 'new_player');
            unreadNotifications.forEach(n => {
                showNotification(n.message);
                n.read = true;
            });
            localStorage.setItem('limitlessNotifications', JSON.stringify(notifications));
        }

        // Logout
        function logout() {
            currentUser = null;
            localStorage.removeItem('currentUser');
            showAuthSelection();
            showNotification('Logged out successfully');
        }
    </script>
</body>
</html>

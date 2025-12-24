// Firebase Configuration
const firebaseConfig = {
    apiKey: "AIzaSyBbUPpvOMzjRYZus7lVHkdI02O7T47f57Y",
    authDomain: "vidzspot-app.firebaseapp.com",
    databaseURL: "https://vidzspot-app-default-rtdb.firebaseio.com",
    projectId: "vidzspot-app",
    storageBucket: "vidzspot-app.firebasestorage.app",
    messagingSenderId: "752015487247",
    appId: "1:752015487247:web:f53c4ade2c244528a9ce7a",
    measurementId: "G-C41Z9Y35GF"
};

// Initialize Firebase
const app = firebase.initializeApp(firebaseConfig);
const database = firebase.database();
const storage = firebase.storage();

// Admin Credentials
const ADMIN_CREDENTIALS = {
    username: "admin",
    password: "ConnecQAdmin2024"
};

// Global Variables
let currentUser = null;
let allUsers = {};
let allVideos = {};
let allComments = {};
let bannedUsers = {};
let charts = {};
let currentPage = {
    users: 1,
    videos: 1
};
const itemsPerPage = 10;
let currentVideoPlayer = null;
let currentVideoId = null;
let currentUserId = null;

// Custom Modal Variables
let currentConfirmResolve = null;
let currentConfirmReject = null;
let currentPromptResolve = null;
let currentPromptReject = null;
let currentBanUserId = null;

// Video thumbnail cache
let videoThumbnailCache = {};

// DOM Elements
const loadingScreen = document.getElementById('loadingScreen');
const loginScreen = document.getElementById('loginScreen');
const adminPanel = document.getElementById('adminPanel');
const loadingStatus = document.getElementById('loadingStatus');
const usernameInput = document.getElementById('username');
const passwordInput = document.getElementById('password');
const loginBtn = document.getElementById('loginBtn');
const loginError = document.getElementById('loginError');
const logoutBtn = document.getElementById('logoutBtn');
const refreshAllBtn = document.getElementById('refreshAll');
const currentTime = document.getElementById('currentTime');
const currentDate = document.getElementById('currentDate');

// Custom Modal Elements
const confirmModal = document.getElementById('confirmModal');
const confirmMessage = document.getElementById('confirmMessage');
const confirmCancel = document.getElementById('confirmCancel');
const confirmProceed = document.getElementById('confirmProceed');

const promptModal = document.getElementById('promptModal');
const promptMessage = document.getElementById('promptMessage');
const promptLabel = document.getElementById('promptLabel');
const promptInput = document.getElementById('promptInput');
const promptError = document.getElementById('promptError');
const promptCancel = document.getElementById('promptCancel');
const promptSubmit = document.getElementById('promptSubmit');

const banModal = document.getElementById('banModal');
const banUserName = document.getElementById('banUserName');
const customBanDuration = document.getElementById('customBanDuration');
const customBanReasonSelect = document.getElementById('customBanReasonSelect');
const customBanReasonText = document.getElementById('customBanReasonText');
const banCancel = document.getElementById('banCancel');
const banExecute = document.getElementById('banExecute');

const videoDetailsModal = document.getElementById('videoDetailsModal');
const videoDetailsContent = document.getElementById('videoDetailsContent');

const userDetailsModal = document.getElementById('userDetailsModal');
const userDetailsContent = document.getElementById('userDetailsContent');

// Initialize the application
document.addEventListener('DOMContentLoaded', () => {
    console.log('DOM Content Loaded - Initializing Application');
    
    // Initialize with loading screen visible
    showLoadingScreen();
    
    // Start the loading sequence
    setTimeout(() => {
        loadingStatus.textContent = "Loading styles...";
        setTimeout(() => {
            loadingStatus.textContent = "Initializing components...";
            setTimeout(() => {
                loadingStatus.textContent = "Connecting to database...";
                setTimeout(() => {
                    hideLoadingScreen();
                    showLoginScreen();
                    
                    // Start date/time updates
                    updateDateTime();
                    setInterval(updateDateTime, 1000);
                    
                    // Initialize event listeners
                    initializeEventListeners();
                    
                    console.log('Application initialized successfully');
                }, 1000);
            }, 1000);
        }, 1000);
    }, 500);
});

// Loading Screen Functions
function showLoadingScreen() {
    loadingScreen.style.display = 'flex';
    loadingScreen.style.opacity = '1';
    loginScreen.style.display = 'none';
    adminPanel.style.display = 'none';
}

function hideLoadingScreen() {
    loadingScreen.style.opacity = '0';
    setTimeout(() => {
        loadingScreen.style.display = 'none';
    }, 500);
}

function showLoginScreen() {
    loginScreen.style.display = 'flex';
    setTimeout(() => {
        loginScreen.style.opacity = '1';
    }, 10);
}

function hideLoginScreen() {
    loginScreen.style.opacity = '0';
    setTimeout(() => {
        loginScreen.style.display = 'none';
    }, 500);
}

function showAdminPanel() {
    adminPanel.style.display = 'block';
    setTimeout(() => {
        adminPanel.style.opacity = '1';
    }, 10);
}

function hideAdminPanel() {
    adminPanel.style.opacity = '0';
    setTimeout(() => {
        adminPanel.style.display = 'none';
    }, 500);
}

// Custom Modal Functions
function showModal(modal) {
    modal.style.display = 'flex';
    setTimeout(() => {
        modal.classList.add('active');
    }, 10);
    document.body.style.overflow = 'hidden';
}

function hideModal(modal) {
    modal.classList.remove('active');
    setTimeout(() => {
        modal.style.display = 'none';
    }, 300);
    document.body.style.overflow = 'auto';
    
    // Stop video when modal closes
    if (modal.id === 'videoDetailsModal' && currentVideoPlayer) {
        stopCurrentVideo();
    }
}

// Stop current video player
function stopCurrentVideo() {
    if (currentVideoPlayer) {
        currentVideoPlayer.pause();
        currentVideoPlayer.currentTime = 0;
        currentVideoPlayer = null;
        currentVideoId = null;
    }
}

function closeAllModals() {
    document.querySelectorAll('.custom-modal').forEach(modal => {
        hideModal(modal);
    });
    stopCurrentVideo();
}

// Custom Confirmation Dialog
function showConfirm(message) {
    return new Promise((resolve, reject) => {
        currentConfirmResolve = resolve;
        currentConfirmReject = reject;
        
        confirmMessage.textContent = message;
        showModal(confirmModal);
    });
}

// Custom Prompt Dialog
function showPrompt(message, label = 'Input:', defaultValue = '') {
    return new Promise((resolve, reject) => {
        currentPromptResolve = resolve;
        currentPromptReject = reject;
        
        promptMessage.textContent = message;
        promptLabel.textContent = label;
        promptInput.value = defaultValue;
        promptError.textContent = '';
        promptInput.focus();
        
        showModal(promptModal);
    });
}

// Custom Ban Dialog
async function showBanDialog(userId) {
    return new Promise((resolve, reject) => {
        currentBanUserId = userId;
        const user = allUsers[userId];
        banUserName.textContent = user?.username || userId;
        
        // Reset form
        customBanDuration.value = '1';
        customBanReasonSelect.value = '';
        customBanReasonText.value = '';
        
        // Hide custom reason field initially
        const customReasonGroup = document.querySelector('.ban-form .form-group:last-child');
        if (customReasonGroup) {
            customReasonGroup.style.display = 'none';
        }
        
        showModal(banModal);
        
        // Setup event listeners for this instance
        const handleBanExecute = () => {
            const duration = customBanDuration.value;
            let reason = customBanReasonSelect.value;
            
            if (reason === 'Other') {
                reason = customBanReasonText.value.trim();
                if (!reason) {
                    showError('Please enter a custom reason');
                    return;
                }
            }
            
            if (!reason) {
                showError('Please select a ban reason');
                return;
            }
            
            hideModal(banModal);
            resolve({ duration, reason });
        };
        
        const handleBanCancel = () => {
            hideModal(banModal);
            reject(new Error('Ban cancelled'));
        };
        
        // Clear previous listeners and add new ones
        const newBanExecute = banExecute.cloneNode(true);
        const newBanCancel = banCancel.cloneNode(true);
        
        banExecute.parentNode.replaceChild(newBanExecute, banExecute);
        banCancel.parentNode.replaceChild(newBanCancel, banCancel);
        
        // Get new elements
        const updatedBanExecute = document.getElementById('banExecute');
        const updatedBanCancel = document.getElementById('banCancel');
        
        updatedBanExecute.addEventListener('click', handleBanExecute);
        updatedBanCancel.addEventListener('click', handleBanCancel);
        
        // Handle custom reason field visibility
        customBanReasonSelect.addEventListener('change', (e) => {
            if (e.target.value === 'Other') {
                customReasonGroup.style.display = 'block';
                customBanReasonText.focus();
            } else {
                customReasonGroup.style.display = 'none';
            }
        });
    });
}

// Initialize Event Listeners
function initializeEventListeners() {
    console.log('Initializing event listeners...');
    
    // Login
    if (loginBtn) {
        loginBtn.addEventListener('click', handleLogin);
    }
    
    if (usernameInput) {
        usernameInput.addEventListener('keypress', (e) => {
            if (e.key === 'Enter') handleLogin();
        });
    }
    
    if (passwordInput) {
        passwordInput.addEventListener('keypress', (e) => {
            if (e.key === 'Enter') handleLogin();
        });
    }
    
    // Logout
    if (logoutBtn) {
        logoutBtn.addEventListener('click', handleLogout);
    }
    
    // Refresh all data
    if (refreshAllBtn) {
        refreshAllBtn.addEventListener('click', loadAllData);
    }
    
    // Menu navigation
    document.querySelectorAll('.menu-item').forEach(item => {
        item.addEventListener('click', (e) => {
            e.preventDefault();
            const section = item.getAttribute('data-section');
            switchSection(section);
        });
    });
    
    // User search and filter
    const userSearch = document.getElementById('userSearch');
    const userFilter = document.getElementById('userFilter');
    if (userSearch) userSearch.addEventListener('input', () => renderUsersTable());
    if (userFilter) userFilter.addEventListener('change', () => renderUsersTable());
    
    // Video search and filter
    const videoSearch = document.getElementById('videoSearch');
    const videoFilter = document.getElementById('videoFilter');
    if (videoSearch) videoSearch.addEventListener('input', () => renderVideosGrid());
    if (videoFilter) videoFilter.addEventListener('change', () => renderVideosGrid());
    
    // Moderation actions
    const executeBanBtn = document.getElementById('executeBan');
    const executeRemoveBtn = document.getElementById('executeRemove');
    const executeCommentActionBtn = document.getElementById('executeCommentAction');
    
    if (executeBanBtn) executeBanBtn.addEventListener('click', executeBan);
    if (executeRemoveBtn) executeRemoveBtn.addEventListener('click', executeVideoRemove);
    if (executeCommentActionBtn) executeCommentActionBtn.addEventListener('click', executeCommentAction);
    
    // Theme switching
    document.querySelectorAll('.theme-option').forEach(option => {
        option.addEventListener('click', () => {
            document.querySelectorAll('.theme-option').forEach(opt => opt.classList.remove('active'));
            option.classList.add('active');
            const theme = option.getAttribute('data-theme');
            document.body.setAttribute('data-theme', theme);
        });
    });
    
    // Close modals on close button click
    document.querySelectorAll('.custom-close-modal').forEach(btn => {
        btn.addEventListener('click', () => {
            const modal = btn.closest('.custom-modal');
            hideModal(modal);
            
            // Reject any pending promises
            if (modal.id === 'confirmModal' && currentConfirmReject) {
                currentConfirmReject(new Error('Cancelled'));
                currentConfirmResolve = null;
                currentConfirmReject = null;
            }
            
            if (modal.id === 'promptModal' && currentPromptReject) {
                currentPromptReject(new Error('Cancelled'));
                currentPromptResolve = null;
                currentPromptReject = null;
            }
        });
    });
    
    // Close modal on outside click
    document.querySelectorAll('.custom-modal').forEach(modal => {
        modal.addEventListener('click', (e) => {
            if (e.target === modal) {
                hideModal(modal);
                
                // Reject any pending promises
                if (modal.id === 'confirmModal' && currentConfirmReject) {
                    currentConfirmReject(new Error('Cancelled'));
                    currentConfirmResolve = null;
                    currentConfirmReject = null;
                }
                
                if (modal.id === 'promptModal' && currentPromptReject) {
                    currentPromptReject(new Error('Cancelled'));
                    currentPromptResolve = null;
                    currentPromptReject = null;
                }
            }
        });
    });
    
    // Confirmation modal buttons
    confirmCancel.addEventListener('click', () => {
        hideModal(confirmModal);
        if (currentConfirmReject) {
            currentConfirmReject(new Error('Cancelled'));
            currentConfirmResolve = null;
            currentConfirmReject = null;
        }
    });
    
    confirmProceed.addEventListener('click', () => {
        hideModal(confirmModal);
        if (currentConfirmResolve) {
            currentConfirmResolve(true);
            currentConfirmResolve = null;
            currentConfirmReject = null;
        }
    });
    
    // Prompt modal buttons
    promptCancel.addEventListener('click', () => {
        hideModal(promptModal);
        if (currentPromptReject) {
            currentPromptReject(new Error('Cancelled'));
            currentPromptResolve = null;
            currentPromptReject = null;
        }
    });
    
    promptSubmit.addEventListener('click', () => {
        const value = promptInput.value.trim();
        if (!value) {
            promptError.textContent = 'Please enter a value';
            return;
        }
        
        hideModal(promptModal);
        if (currentPromptResolve) {
            currentPromptResolve(value);
            currentPromptResolve = null;
            currentPromptReject = null;
        }
    });
    
    promptInput.addEventListener('keypress', (e) => {
        if (e.key === 'Enter') {
            promptSubmit.click();
        }
    });
    
    console.log('Event listeners initialized');
}

// Login Handler
async function handleLogin() {
    console.log('Login attempt...');
    
    const username = usernameInput.value.trim();
    const password = passwordInput.value;
    
    loginError.textContent = '';
    
    if (!username || !password) {
        showError('Please enter both username and password');
        return;
    }
    
    if (username === ADMIN_CREDENTIALS.username && password === ADMIN_CREDENTIALS.password) {
        console.log('Login successful');
        
        // Show loading state
        loginBtn.innerHTML = '<i class="fas fa-spinner fa-spin"></i> Authenticating...';
        loginBtn.disabled = true;
        
        // Successful login
        setTimeout(() => {
            showSuccess('Login successful! Loading dashboard...');
            
            // Hide login screen
            hideLoginScreen();
            
            // Show admin panel
            setTimeout(() => {
                showAdminPanel();
                currentUser = { username: 'admin' };
                
                // Initialize admin panel
                initializeAdminPanel();
                
                // Reset login button
                loginBtn.innerHTML = '<span class="btn-text">Authenticate</span><span class="btn-icon"><i class="fas fa-arrow-right"></i></span>';
                loginBtn.disabled = false;
                
                // Clear inputs
                usernameInput.value = '';
                passwordInput.value = '';
            }, 500);
        }, 1000);
    } else {
        console.log('Login failed');
        showError('Invalid credentials. Please try again.');
        
        // Shake animation for wrong credentials
        loginScreen.classList.add('shake');
        setTimeout(() => loginScreen.classList.remove('shake'), 500);
    }
}

// Logout Handler
async function handleLogout() {
    try {
        const confirmed = await showConfirm('Are you sure you want to logout?');
        if (confirmed) {
            showSuccess('Logging out...');
            
            setTimeout(() => {
                hideAdminPanel();
                
                setTimeout(() => {
                    showLoginScreen();
                    
                    // Reset data
                    allUsers = {};
                    allVideos = {};
                    allComments = {};
                    bannedUsers = {};
                    currentUser = null;
                    videoThumbnailCache = {};
                    
                    // Reset UI
                    if (document.getElementById('usersTableBody')) {
                        document.getElementById('usersTableBody').innerHTML = '';
                    }
                    if (document.getElementById('videosGrid')) {
                        document.getElementById('videosGrid').innerHTML = '';
                    }
                    
                    // Clear charts
                    Object.values(charts).forEach(chart => {
                        if (chart) chart.destroy();
                    });
                    charts = {};
                    
                    // Reset section
                    switchSection('dashboard');
                    
                    showSuccess('Logged out successfully');
                }, 500);
            }, 500);
        }
    } catch (error) {
        console.log('Logout cancelled');
    }
}

// Update Date and Time
function updateDateTime() {
    const now = new Date();
    
    // Update time
    const timeString = now.toLocaleTimeString('en-US', {
        hour12: false,
        hour: '2-digit',
        minute: '2-digit',
        second: '2-digit'
    });
    if (currentTime) currentTime.textContent = timeString;
    
    // Update date
    const dateString = now.toLocaleDateString('en-US', {
        weekday: 'long',
        year: 'numeric',
        month: 'long',
        day: 'numeric'
    });
    if (currentDate) currentDate.textContent = dateString;
}

// Switch between sections
function switchSection(sectionId) {
    // Update active menu item
    document.querySelectorAll('.menu-item').forEach(item => {
        item.classList.remove('active');
        if (item.getAttribute('data-section') === sectionId) {
            item.classList.add('active');
        }
    });
    
    // Show selected section
    document.querySelectorAll('.content-section').forEach(section => {
        section.classList.remove('active');
        if (section.id === sectionId) {
            section.classList.add('active');
            
            // Load section-specific data
            switch(sectionId) {
                case 'users':
                    loadUsersData();
                    break;
                case 'videos':
                    loadVideosData();
                    break;
                case 'analytics':
                    loadAnalyticsData();
                    break;
                case 'moderation':
                    loadModerationData();
                    break;
            }
        }
    });
}

// Initialize Admin Panel
function initializeAdminPanel() {
    console.log('Initializing admin panel...');
    
    // Load all data from Firebase
    loadAllData();
    
    // Initialize charts
    initializeCharts();
    
    // Show welcome toast
    setTimeout(() => {
        showSuccess('Welcome to ConnecQ Admin Panel!');
    }, 1000);
}

// Load all data from Firebase
function loadAllData() {
    showLoading('Loading data from Firebase...');
    
    // Load users
    const usersRef = database.ref('ConnecQUsers');
    usersRef.on('value', (snapshot) => {
        allUsers = snapshot.val() || {};
        updateUserStats();
        if (document.getElementById('users').classList.contains('active')) {
            renderUsersTable();
        }
    });
    
    // Load videos
    const videosRef = database.ref('ConnecQVideos');
    videosRef.on('value', (snapshot) => {
        allVideos = snapshot.val() || {};
        updateVideoStats();
        if (document.getElementById('videos').classList.contains('active')) {
            renderVideosGrid();
        }
    });
    
    // Load comments
    const commentsRef = database.ref('Comments');
    commentsRef.on('value', (snapshot) => {
        allComments = snapshot.val() || {};
        updateCommentStats();
    });
    
    // Load banned users
    const bannedRef = database.ref('BannedUsers');
    bannedRef.on('value', (snapshot) => {
        bannedUsers = snapshot.val() || {};
        updateBanStats();
    });
    
    hideLoading();
}

// Update user statistics
function updateUserStats() {
    const totalUsers = Object.keys(allUsers).length;
    const today = new Date().toDateString();
    const todayUsers = Object.values(allUsers).filter(user => {
        return true; // Simplified for now
    }).length;
    
    if (document.getElementById('totalUsers')) {
        document.getElementById('totalUsers').textContent = totalUsers;
    }
    if (document.getElementById('liveUsers')) {
        document.getElementById('liveUsers').textContent = todayUsers;
    }
}

// Update video statistics
function updateVideoStats() {
    const totalVideos = Object.keys(allVideos).length;
    const today = new Date().toDateString();
    const todayVideos = Object.values(allVideos).filter(video => {
        if (video.timestamp) {
            const videoDate = new Date(video.timestamp).toDateString();
            return videoDate === today;
        }
        return false;
    }).length;
    
    if (document.getElementById('totalVideos')) {
        document.getElementById('totalVideos').textContent = totalVideos;
    }
    if (document.getElementById('todayVideos')) {
        document.getElementById('todayVideos').textContent = todayVideos;
    }
}

// Update comment statistics
function updateCommentStats() {
    let totalComments = 0;
    Object.values(allComments).forEach(videoComments => {
        totalComments += Object.keys(videoComments || {}).length;
    });
    
    const today = new Date().toDateString();
    const todayComments = Object.values(allComments).reduce((count, videoComments) => {
        return count + Object.values(videoComments || {}).filter(comment => {
            if (comment.timestamp) {
                const commentDate = new Date(comment.timestamp).toDateString();
                return commentDate === today;
            }
            return false;
        }).length;
    }, 0);
    
    if (document.getElementById('totalComments')) {
        document.getElementById('totalComments').textContent = totalComments;
    }
    if (document.getElementById('todayComments')) {
        document.getElementById('todayComments').textContent = todayComments;
    }
}

// Update ban statistics
function updateBanStats() {
    const totalBanned = Object.keys(bannedUsers).length;
    if (document.getElementById('totalBanned')) {
        document.getElementById('totalBanned').textContent = totalBanned;
    }
}

// Load users data
function loadUsersData() {
    if (Object.keys(allUsers).length === 0) {
        showLoading('Loading users...');
        setTimeout(() => {
            renderUsersTable();
            hideLoading();
        }, 500);
    } else {
        renderUsersTable();
    }
}

// Render users table - FIXED WITH WORKING BAN BUTTON
function renderUsersTable() {
    const searchTerm = document.getElementById('userSearch')?.value.toLowerCase() || '';
    const filter = document.getElementById('userFilter')?.value || 'all';
    const tbody = document.getElementById('usersTableBody');
    
    if (!tbody) return;
    
    let usersArray = Object.entries(allUsers).map(([userId, userData]) => ({
        id: userId,
        ...userData
    }));
    
    // Apply search filter
    if (searchTerm) {
        usersArray = usersArray.filter(user => 
            (user.username && user.username.toLowerCase().includes(searchTerm)) ||
            (user.email && user.email.toLowerCase().includes(searchTerm)) ||
            user.id.toLowerCase().includes(searchTerm)
        );
    }
    
    // Apply status filter
    switch(filter) {
        case 'active':
            usersArray = usersArray.filter(user => !bannedUsers[user.id]);
            break;
        case 'banned':
            usersArray = usersArray.filter(user => bannedUsers[user.id]);
            break;
        case 'recent':
            // Sort by timestamp if available, otherwise by ID
            usersArray.sort((a, b) => b.id.localeCompare(a.id));
            break;
    }
    
    // Pagination
    const totalPages = Math.ceil(usersArray.length / itemsPerPage);
    const startIndex = (currentPage.users - 1) * itemsPerPage;
    const paginatedUsers = usersArray.slice(startIndex, startIndex + itemsPerPage);
    
    tbody.innerHTML = '';
    
    if (paginatedUsers.length === 0) {
        tbody.innerHTML = `
            <tr>
                <td colspan="7" style="text-align: center; padding: 40px;">
                    <i class="fas fa-users-slash" style="font-size: 2rem; color: var(--text-gray); margin-bottom: 15px; display: block;"></i>
                    <div style="color: var(--text-gray);">No users found</div>
                </td>
            </tr>
        `;
        renderPagination('users', totalPages);
        return;
    }
    
    paginatedUsers.forEach(user => {
        const isBanned = bannedUsers[user.id];
        const banInfo = isBanned ? bannedUsers[user.id] : null;
        
        const row = document.createElement('tr');
        
        // Format ban till date
        let banTillText = '-';
        if (banInfo) {
            if (banInfo.permanent) {
                banTillText = '<span class="ban-time">Permanent</span>';
            } else if (banInfo.banTill) {
                const banDate = new Date(banInfo.banTill);
                banTillText = `<span class="ban-time">${banDate.toLocaleDateString()}</span>`;
            }
        }
        
        row.innerHTML = `
            <td>
                <div style="font-family: monospace; font-size: 0.8rem; color: var(--text-gray); cursor: pointer;" title="${user.id}" onclick="copyToClipboard('${user.id}')">${user.id.substring(0, 8)}...</div>
            </td>
            <td>
                <div style="display: flex; align-items: center; gap: 10px;">
                    <div style="width: 40px; height: 40px; border-radius: 50%; overflow: hidden; background: var(--gradient-red); display: flex; align-items: center; justify-content: center;">
                        ${user.profileImage ? 
                            `<img src="${user.profileImage}" alt="${user.username}" style="width: 100%; height: 100%; object-fit: cover;">` : 
                            `<i class="fas fa-user" style="color: white;"></i>`
                        }
                    </div>
                    <div>
                        <div style="font-weight: 500;">${user.username || 'No username'}</div>
                        <div style="font-size: 0.8rem; color: var(--text-gray);">${user.bio ? user.bio.substring(0, 30) + '...' : 'No bio'}</div>
                    </div>
                </div>
            </td>
            <td>${user.email || 'No email'}</td>
            <td>
                <div style="font-size: 0.85rem; color: var(--text-gray);">
                    ${user.contact || 'No contact'}
                </div>
            </td>
            <td>
                <span class="status-badge ${isBanned ? 'status-banned' : 'status-active'}">
                    ${isBanned ? 'Banned' : 'Active'}
                </span>
            </td>
            <td>${banTillText}</td>
            <td>
                <div class="action-buttons">
                    <button class="btn-sm btn-view" onclick="viewUserDetails('${user.id}')">
                        <i class="fas fa-eye"></i> View
                    </button>
                    ${isBanned ? 
                        `<button class="btn-sm btn-unban" onclick="unbanUser('${user.id}')">
                            <i class="fas fa-user-check"></i> Unban
                        </button>` :
                        `<button class="btn-sm btn-ban" onclick="handleBanClick('${user.id}')">
                            <i class="fas fa-ban"></i> Ban
                        </button>`
                    }
                    <button class="btn-sm btn-delete" onclick="deleteUser('${user.id}')">
                        <i class="fas fa-trash"></i>
                    </button>
                </div>
            </td>
        `;
        
        tbody.appendChild(row);
    });
    
    // Render pagination
    renderPagination('users', totalPages);
}

// Handle ban button click - FIXED
async function handleBanClick(userId) {
    try {
        console.log('Ban button clicked for user:', userId);
        const banData = await showBanDialog(userId);
        if (banData) {
            await banUser(userId, banData);
        }
    } catch (error) {
        console.log('Ban cancelled:', error.message);
    }
}

// Ban user from modal
async function banUserFromModal() {
    if (!currentUserId) return;
    
    try {
        const banData = await showBanDialog(currentUserId);
        if (banData) {
            await banUser(currentUserId, banData);
            // Don't hide user details modal - keep it open
        }
    } catch (error) {
        console.log('Ban cancelled:', error.message);
    }
}

// Load videos data
function loadVideosData() {
    if (Object.keys(allVideos).length === 0) {
        showLoading('Loading videos...');
        setTimeout(() => {
            renderVideosGrid();
            hideLoading();
        }, 500);
    } else {
        renderVideosGrid();
    }
}

// Render videos grid with video preview (not thumbnails)
async function renderVideosGrid() {
    const searchTerm = document.getElementById('videoSearch')?.value.toLowerCase() || '';
    const filter = document.getElementById('videoFilter')?.value || 'all';
    const videosGrid = document.getElementById('videosGrid');
    
    if (!videosGrid) return;
    
    let videosArray = Object.entries(allVideos).map(([videoId, videoData]) => ({
        id: videoId,
        ...videoData
    }));
    
    // Apply search filter
    if (searchTerm) {
        videosArray = videosArray.filter(video => 
            (video.caption && video.caption.toLowerCase().includes(searchTerm)) ||
            (video.soundName && video.soundName.toLowerCase().includes(searchTerm)) ||
            (video.userId && allUsers[video.userId]?.username?.toLowerCase().includes(searchTerm))
        );
    }
    
    // Apply filter
    switch(filter) {
        case 'recent':
            videosArray.sort((a, b) => {
                const dateA = a.timestamp ? new Date(a.timestamp) : new Date(0);
                const dateB = b.timestamp ? new Date(b.timestamp) : new Date(0);
                return dateB - dateA;
            });
            break;
        case 'popular':
            // Sort by likes if available
            videosArray.sort((a, b) => (b.likes || 0) - (a.likes || 0));
            break;
        case 'reported':
            // Filter reported videos (placeholder)
            videosArray = videosArray.filter(video => video.reported || false);
            break;
    }
    
    // Pagination
    const totalPages = Math.ceil(videosArray.length / itemsPerPage);
    const startIndex = (currentPage.videos - 1) * itemsPerPage;
    const paginatedVideos = videosArray.slice(startIndex, startIndex + itemsPerPage);
    
    videosGrid.innerHTML = '';
    
    if (paginatedVideos.length === 0) {
        videosGrid.innerHTML = `
            <div style="grid-column: 1 / -1; text-align: center; padding: 60px;">
                <i class="fas fa-video-slash" style="font-size: 3rem; color: var(--text-gray); margin-bottom: 20px; display: block;"></i>
                <div style="color: var(--text-gray); font-size: 1.2rem;">No videos found</div>
            </div>
        `;
        renderPagination('videos', totalPages);
        return;
    }
    
    // Process videos
    for (let video of paginatedVideos) {
        const user = allUsers[video.userId];
        const videoCard = document.createElement('div');
        videoCard.className = 'video-card';
        videoCard.id = `video-card-${video.id}`;
        
        videoCard.innerHTML = `
            <div class="video-preview" style="position: relative; width: 100%; height: 200px; background: linear-gradient(45deg, #1a1a1a, #2a2a2a); border-radius: 8px; overflow: hidden;">
                <video 
                    src="${video.videoUrl}" 
                    style="width: 100%; height: 100%; object-fit: cover;"
                    muted
                    playsinline
                    preload="metadata"
                    onmouseover="this.play()"
                    onmouseout="this.pause(); this.currentTime = 0;"
                ></video>
                <div class="video-overlay" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.3); display: flex; align-items: center; justify-content: center;">
                    <button class="play-btn" onclick="playVideo('${video.id}')" style="background: rgba(255, 0, 60, 0.8); border: none; width: 50px; height: 50px; border-radius: 50%; display: flex; align-items: center; justify-content: center; cursor: pointer;">
                        <i class="fas fa-play" style="color: white; font-size: 1.2rem;"></i>
                    </button>
                </div>
            </div>
            <div class="video-info">
                <div class="video-title">${video.caption || 'Untitled Video'}</div>
                <div class="video-meta">
                    <span><i class="fas fa-calendar"></i> ${formatDate(video.timestamp)}</span>
                    <span><i class="fas fa-music"></i> ${video.soundName || 'No sound'}</span>
                </div>
                <div class="video-user">
                    <i class="fas fa-user"></i>
                    <span>${user?.username || 'Unknown User'}</span>
                </div>
                <div class="video-actions">
                    <button class="btn-sm btn-view" onclick="showVideoDetails('${video.id}')">
                        <i class="fas fa-eye"></i> Details
                    </button>
                    <button class="btn-sm btn-ban" onclick="deleteVideo('${video.id}')">
                        <i class="fas fa-trash"></i> Delete
                    </button>
                </div>
            </div>
        `;
        
        videosGrid.appendChild(videoCard);
    }
    
    // Render pagination
    renderPagination('videos', totalPages);
}

// Load analytics data
function loadAnalyticsData() {
    if (Object.keys(allUsers).length === 0 || Object.keys(allVideos).length === 0) {
        showLoading('Loading analytics data...');
        setTimeout(() => {
            updateAnalytics();
            hideLoading();
        }, 500);
    } else {
        updateAnalytics();
    }
}

// Initialize charts
function initializeCharts() {
    const userGrowthCtx = document.getElementById('userGrowthChart');
    const videoUploadsCtx = document.getElementById('videoUploadsChart');
    const engagementCtx = document.getElementById('engagementChart');
    
    // User Growth Chart
    if (userGrowthCtx) {
        charts.userGrowth = new Chart(userGrowthCtx, {
            type: 'line',
            data: {
                labels: ['Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat', 'Sun'],
                datasets: [{
                    label: 'User Growth',
                    data: [120, 135, 150, 165, 180, 195, 210],
                    borderColor: '#ff003c',
                    backgroundColor: 'rgba(255, 0, 60, 0.1)',
                    borderWidth: 2,
                    fill: true,
                    tension: 0.4
                }]
            },
            options: {
                responsive: true,
                maintainAspectRatio: false,
                plugins: {
                    legend: {
                        labels: {
                            color: '#ffffff'
                        }
                    }
                },
                scales: {
                    x: {
                        grid: {
                            color: 'rgba(255, 255, 255, 0.1)'
                        },
                        ticks: {
                            color: '#b0b0b0'
                        }
                    },
                    y: {
                        grid: {
                            color: 'rgba(255, 255, 255, 0.1)'
                        },
                        ticks: {
                            color: '#b0b0b0'
                        }
                    }
                }
            }
        });
    }
    
    // Video Uploads Chart
    if (videoUploadsCtx) {
        charts.videoUploads = new Chart(videoUploadsCtx, {
            type: 'bar',
            data: {
                labels: ['Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat', 'Sun'],
                datasets: [{
                    label: 'Video Uploads',
                    data: [45, 52, 48, 60, 55, 65, 70],
                    backgroundColor: 'rgba(255, 0, 60, 0.8)',
                    borderColor: '#ff003c',
                    borderWidth: 1
                }]
            },
            options: {
                responsive: true,
                maintainAspectRatio: false,
                plugins: {
                    legend: {
                        labels: {
                            color: '#ffffff'
                        }
                    }
                },
                scales: {
                    x: {
                        grid: {
                            color: 'rgba(255, 255, 255, 0.1)'
                        },
                        ticks: {
                            color: '#b0b0b0'
                        }
                    },
                    y: {
                        grid: {
                            color: 'rgba(255, 255, 255, 0.1)'
                        },
                        ticks: {
                            color: '#b0b0b0'
                        }
                    }
                }
            }
        });
    }
    
    // Engagement Chart
    if (engagementCtx) {
        charts.engagement = new Chart(engagementCtx, {
            type: 'doughnut',
            data: {
                labels: ['Likes', 'Comments', 'Shares', 'Views'],
                datasets: [{
                    data: [1250, 350, 180, 5200],
                    backgroundColor: [
                        '#ff003c',
                        '#00ff88',
                        '#00a8ff',
                        '#ffcc00'
                    ],
                    borderWidth: 2,
                    borderColor: '#1a1a1a'
                }]
            },
            options: {
                responsive: true,
                maintainAspectRatio: false,
                plugins: {
                    legend: {
                        position: 'bottom',
                        labels: {
                            color: '#ffffff',
                            padding: 20
                        }
                    }
                }
            }
        });
    }
}

// Update analytics charts
function updateAnalytics() {
    const range = parseInt(document.getElementById('analyticsRange')?.value || '7');
    const now = new Date();
    
    // Update top users
    updateTopUsers();
}

// Update top users list
function updateTopUsers() {
    const topUsersList = document.getElementById('topUsers');
    if (!topUsersList) return;
    
    // Calculate user engagement scores
    const userScores = Object.entries(allUsers).map(([userId, user]) => {
        const videoCount = Object.values(allVideos).filter(v => v.userId === userId).length;
        const likesCount = user.likedVideos ? Object.keys(user.likedVideos).length : 0;
        const followersCount = user.followsMe ? Object.keys(user.followsMe).length : 0;
        
        return {
            id: userId,
            username: user.username || 'Unknown',
            score: videoCount * 3 + likesCount + followersCount * 2,
            videos: videoCount,
            followers: followersCount
        };
    });
    
    // Sort by score
    userScores.sort((a, b) => b.score - a.score);
    
    // Take top 5
    const top5 = userScores.slice(0, 5);
    
    topUsersList.innerHTML = top5.map((user, index) => `
        <div class="top-user-item">
            <div class="top-user-rank">${index + 1}</div>
            <div class="top-user-info">
                <div class="top-user-name">${user.username}</div>
                <div class="top-user-stats">${user.videos} videos • ${user.followers} followers</div>
            </div>
            <div style="color: var(--primary-red); font-weight: 600; font-size: 1.2rem;">${user.score}</div>
        </div>
    `).join('');
}

// Load moderation data
function loadModerationData() {
    // Load reports (if available)
    updateReportsList();
}

// Update reports list
function updateReportsList() {
    const reportsList = document.getElementById('reportsList');
    if (!reportsList) return;
    
    reportsList.innerHTML = `
        <div class="report-item">
            <div class="report-header">
                <span class="report-type">Inappropriate Content</span>
                <span class="report-time">2 hours ago</span>
            </div>
            <div class="report-content">
                User reported video for containing inappropriate content. Requires review.
            </div>
            <div class="report-actions">
                <button class="btn-sm btn-view" onclick="reviewReport('report1')">
                    <i class="fas fa-eye"></i> Review
                </button>
                <button class="btn-sm btn-ban" onclick="dismissReport('report1')">
                    <i class="fas fa-times"></i> Dismiss
                </button>
            </div>
        </div>
    `;
}

// Pagination functions
function renderPagination(type, totalPages) {
    const paginationEl = document.getElementById(`${type}Pagination`);
    if (!paginationEl || totalPages <= 1) {
        paginationEl.innerHTML = '';
        return;
    }
    
    const current = currentPage[type];
    
    let html = `
        <button onclick="changePage('${type}', ${current - 1})" ${current === 1 ? 'disabled' : ''}>
            <i class="fas fa-chevron-left"></i>
        </button>
    `;
    
    for (let i = 1; i <= totalPages; i++) {
        if (i === 1 || i === totalPages || (i >= current - 2 && i <= current + 2)) {
            html += `
                <button onclick="changePage('${type}', ${i})" ${i === current ? 'style="background: rgba(255, 0, 60, 0.3);"' : ''}>
                    ${i}
                </button>
            `;
        } else if (i === current - 3 || i === current + 3) {
            html += `<span class="page-info">...</span>`;
        }
    }
    
    html += `
        <button onclick="changePage('${type}', ${current + 1})" ${current === totalPages ? 'disabled' : ''}>
            <i class="fas fa-chevron-right"></i>
        </button>
    `;
    
    paginationEl.innerHTML = html;
}

function changePage(type, page) {
    const totalItems = type === 'users' ? Object.keys(allUsers).length : Object.keys(allVideos).length;
    const totalPages = Math.ceil(totalItems / itemsPerPage);
    
    if (page < 1 || page > totalPages) return;
    
    currentPage[type] = page;
    
    if (type === 'users') {
        renderUsersTable();
    } else {
        renderVideosGrid();
    }
}

// User actions
async function viewUserDetails(userId) {
    const user = allUsers[userId];
    if (!user) {
        showError('User not found');
        return;
    }
    
    currentUserId = userId;
    const banInfo = bannedUsers[userId];
    
    userDetailsContent.innerHTML = `
        <div style="display: flex; align-items: center; gap: 20px; margin-bottom: 30px;">
            <div style="width: 100px; height: 100px; border-radius: 50%; overflow: hidden; background: var(--gradient-red); display: flex; align-items: center; justify-content: center;">
                ${user.profileImage ? 
                    `<img src="${user.profileImage}" alt="${user.username}" style="width: 100%; height: 100%; object-fit: cover;">` : 
                    `<i class="fas fa-user" style="font-size: 3rem; color: white;"></i>`
                }
            </div>
            <div>
                <h2 style="color: var(--text-light); margin-bottom: 5px;">${user.username || 'No username'}</h2>
                <div style="color: var(--text-gray); margin-bottom: 10px;">${user.email || 'No email'}</div>
                <span class="status-badge ${banInfo ? 'status-banned' : 'status-active'}">
                    ${banInfo ? 'BANNED' : 'ACTIVE'}
                </span>
            </div>
        </div>
        
        <div style="display: grid; grid-template-columns: repeat(2, 1fr); gap: 20px; margin-bottom: 30px;">
            <div class="info-card">
                <div class="info-label">User ID</div>
                <div class="info-value" style="font-family: monospace; font-size: 0.9rem;">${userId}</div>
            </div>
            <div class="info-card">
                <div class="info-label">Contact</div>
                <div class="info-value">${user.contact || 'Not provided'}</div>
            </div>
            <div class="info-card">
                <div class="info-label">Bio</div>
                <div class="info-value">${user.bio || 'No bio'}</div>
            </div>
            <div class="info-card">
                <div class="info-label">Interests</div>
                <div class="info-value">${user.interests ? user.interests.join(', ') : 'No interests'}</div>
            </div>
        </div>
        
        ${banInfo ? `
            <div style="background: rgba(255, 0, 60, 0.1); border-radius: var(--border-radius); padding: 20px; margin-bottom: 20px;">
                <h3 style="color: var(--danger); margin-bottom: 10px;"><i class="fas fa-ban"></i> Ban Information</h3>
                <div style="color: var(--text-light); margin-bottom: 5px;">
                    <strong>Reason:</strong> ${banInfo.reason || 'Not specified'}
                </div>
                <div style="color: var(--text-light); margin-bottom: 5px;">
                    <strong>Duration:</strong> ${banInfo.permanent ? 'Permanent' : 'Temporary'}
                </div>
                ${banInfo.banTill ? `
                    <div style="color: var(--text-light); margin-bottom: 5px;">
                        <strong>Ban Until:</strong> ${new Date(banInfo.banTill).toLocaleDateString()}
                    </div>
                ` : ''}
                ${banInfo.bannedBy ? `
                    <div style="color: var(--text-light);">
                        <strong>Banned By:</strong> ${banInfo.bannedBy}
                    </div>
                ` : ''}
            </div>
        ` : ''}
        
        <div class="modal-actions">
            <button class="btn btn-secondary" onclick="hideModal(userDetailsModal)">
                <i class="fas fa-times"></i> Close
            </button>
            ${banInfo ? 
                `<button class="btn btn-success" onclick="unbanUser('${userId}')">
                    <i class="fas fa-user-check"></i> Unban User
                </button>` : 
                `<button class="btn btn-danger" onclick="banUserFromModal()">
                    <i class="fas fa-ban"></i> Ban User
                </button>`
            }
            <button class="btn btn-warning" onclick="deleteUserFromModal()">
                <i class="fas fa-trash"></i> Delete User
            </button>
        </div>
    `;
    
    showModal(userDetailsModal);
}

// Delete user from modal
async function deleteUserFromModal() {
    if (!currentUserId) return;
    
    try {
        const confirmed = await showConfirm(`Are you sure you want to delete user ${allUsers[currentUserId]?.username || currentUserId}? This action cannot be undone.`);
        if (confirmed) {
            const userRef = database.ref(`ConnecQUsers/${currentUserId}`);
            await userRef.remove();
            
            showSuccess(`User ${allUsers[currentUserId]?.username || currentUserId} has been deleted`);
            
            // Update local data
            delete allUsers[currentUserId];
            updateUserStats();
            renderUsersTable();
            
            hideModal(userDetailsModal);
            currentUserId = null;
        }
    } catch (error) {
        console.log('User deletion cancelled');
    }
}

async function banUser(userId, banData) {
    try {
        let banTill = null;
        let permanent = false;
        
        if (banData.duration === 'permanent') {
            permanent = true;
        } else {
            const days = parseInt(banData.duration);
            if (isNaN(days) || days < 1) {
                showError('Invalid duration');
                return;
            }
            banTill = new Date();
            banTill.setDate(banTill.getDate() + days);
        }
        
        const banRef = database.ref(`BannedUsers/${userId}`);
        
        await banRef.set({
            permanent,
            banTill: banTill ? banTill.toISOString() : null,
            reason: banData.reason,
            bannedBy: 'admin',
            bannedAt: new Date().toISOString()
        });
        
        showSuccess(`User ${allUsers[userId]?.username || userId} has been banned`);
        // Update local data
        bannedUsers[userId] = {
            permanent,
            banTill: banTill ? banTill.toISOString() : null,
            reason: banData.reason,
            bannedBy: 'admin',
            bannedAt: new Date().toISOString()
        };
        updateBanStats();
        renderUsersTable();
    } catch (error) {
        showError(`Failed to ban user: ${error.message}`);
    }
}

async function unbanUser(userId) {
    try {
        const confirmed = await showConfirm(`Are you sure you want to unban this user?`);
        if (!confirmed) return;
        
        const bannedRef = database.ref(`BannedUsers/${userId}`);
        
        await bannedRef.remove();
        
        showSuccess(`User ${allUsers[userId]?.username || userId} has been unbanned`);
        // Update local data
        delete bannedUsers[userId];
        updateBanStats();
        renderUsersTable();
        
        // Close modal if open
        if (currentUserId === userId) {
            hideModal(userDetailsModal);
        }
    } catch (error) {
        showError(`Failed to unban user: ${error.message}`);
    }
}

async function deleteUser(userId) {
    try {
        const confirmed = await showConfirm(`Are you sure you want to delete this user? This action cannot be undone.`);
        if (!confirmed) return;
        
        const userRef = database.ref(`ConnecQUsers/${userId}`);
        
        await userRef.remove();
        
        showSuccess(`User ${allUsers[userId]?.username || userId} has been deleted`);
        // Update local data
        delete allUsers[userId];
        updateUserStats();
        renderUsersTable();
    } catch (error) {
        showError(`Failed to delete user: ${error.message}`);
    }
}

// Video actions
function showVideoDetails(videoId) {
    const video = allVideos[videoId];
    if (!video) {
        showError('Video not found');
        return;
    }
    
    currentVideoId = videoId;
    const user = allUsers[video.userId];
    
    videoDetailsContent.innerHTML = `
        <div class="video-details-container">
            <div class="video-preview-section">
                <div class="video-player-container">
                    <video id="modalVideoPlayer" class="video-player" controls preload="metadata" style="width: 100%; height: 300px; object-fit: contain; background: #000;">
                        <source src="${video.videoUrl}" type="video/mp4">
                        Your browser does not support the video tag.
                    </video>
                </div>
                
                <div class="video-player-info">
                    <div class="video-player-title">${video.caption || 'Untitled Video'}</div>
                    
                    <div class="video-player-details">
                        <div class="video-detail-item">
                            <div class="video-detail-label">Video ID</div>
                            <div class="video-detail-value">${videoId}</div>
                        </div>
                        <div class="video-detail-item">
                            <div class="video-detail-label">Upload Date</div>
                            <div class="video-detail-value">${formatDate(video.timestamp)}</div>
                        </div>
                        <div class="video-detail-item">
                            <div class="video-detail-label">Sound</div>
                            <div class="video-detail-value">${video.soundName || 'No sound'}</div>
                        </div>
                        <div class="video-detail-item">
                            <div class="video-detail-label">User</div>
                            <div class="video-detail-value">${user?.username || 'Unknown User'}</div>
                        </div>
                        <div class="video-detail-item">
                            <div class="video-detail-label">Video URL</div>
                            <div class="video-detail-value">
                                <a href="${video.videoUrl}" target="_blank" style="color: var(--primary-red); word-break: break-all;">
                                    ${video.videoUrl}
                                </a>
                            </div>
                        </div>
                        <div class="video-detail-item">
                            <div class="video-detail-label">Likes</div>
                            <div class="video-detail-value">${video.likes || 0}</div>
                        </div>
                    </div>
                </div>
            </div>
            
            <div class="modal-actions">
                <button class="btn btn-secondary" onclick="hideModal(videoDetailsModal)">
                    <i class="fas fa-times"></i> Close
                </button>
                <button class="btn btn-danger" onclick="deleteVideoFromModal()">
                    <i class="fas fa-trash"></i> Delete Video
                </button>
            </div>
        </div>
    `;
    
    showModal(videoDetailsModal);
    
    // Store video player reference
    setTimeout(() => {
        const videoElement = document.getElementById('modalVideoPlayer');
        if (videoElement) {
            currentVideoPlayer = videoElement;
        }
    }, 100);
}

// Delete video from modal
async function deleteVideoFromModal() {
    if (!currentVideoId) return;
    
    try {
        const confirmed = await showConfirm('Are you sure you want to delete this video? This action cannot be undone.');
        if (confirmed) {
            const videoRef = database.ref(`ConnecQVideos/${currentVideoId}`);
            
            await videoRef.remove();
            
            showSuccess('Video has been deleted');
            // Update local data
            delete allVideos[currentVideoId];
            delete videoThumbnailCache[currentVideoId];
            updateVideoStats();
            renderVideosGrid();
            
            hideModal(videoDetailsModal);
            currentVideoId = null;
        }
    } catch (error) {
        console.log('Video deletion cancelled');
    }
}

function playVideo(videoId) {
    const video = allVideos[videoId];
    if (video && video.videoUrl) {
        window.open(video.videoUrl, '_blank');
    } else {
        showError('Video URL not available');
    }
}

async function deleteVideo(videoId) {
    try {
        const confirmed = await showConfirm('Are you sure you want to delete this video? This action cannot be undone.');
        if (!confirmed) return;
        
        const videoRef = database.ref(`ConnecQVideos/${videoId}`);
        
        await videoRef.remove();
        
        showSuccess('Video has been deleted');
        // Update local data
        delete allVideos[videoId];
        delete videoThumbnailCache[videoId];
        updateVideoStats();
        renderVideosGrid();
    } catch (error) {
        showError(`Failed to delete video: ${error.message}`);
    }
}

// Moderation actions
async function executeBan() {
    const userId = document.getElementById('banUserId').value.trim();
    const duration = document.getElementById('banDuration').value;
    const reason = document.getElementById('banReason').value.trim();
    
    if (!userId) {
        showError('Please enter a User ID');
        return;
    }
    
    if (!allUsers[userId]) {
        showError('User not found');
        return;
    }
    
    if (!reason) {
        showError('Please enter a ban reason');
        return;
    }
    
    try {
        await banUser(userId, { duration, reason });
        
        // Clear form
        document.getElementById('banUserId').value = '';
        document.getElementById('banReason').value = '';
    } catch (error) {
        console.log('Ban cancelled');
    }
}

async function executeVideoRemove() {
    const videoId = document.getElementById('removeVideoId').value.trim();
    const reason = document.getElementById('removeReason').value.trim();
    
    if (!videoId) {
        showError('Please enter a Video ID');
        return;
    }
    
    if (!allVideos[videoId]) {
        showError('Video not found');
        return;
    }
    
    if (!reason) {
        showError('Please enter a removal reason');
        return;
    }
    
    try {
        await deleteVideo(videoId);
        
        // Clear form
        document.getElementById('removeVideoId').value = '';
        document.getElementById('removeReason').value = '';
    } catch (error) {
        console.log('Video removal cancelled');
    }
}

async function executeCommentAction() {
    const commentId = document.getElementById('commentId').value.trim();
    const action = document.getElementById('commentAction').value;
    
    if (!commentId) {
        showError('Please enter a Comment ID');
        return;
    }
    
    // Find the comment
    let foundComment = null;
    let videoId = null;
    let commentKey = null;
    
    for (const [vid, comments] of Object.entries(allComments)) {
        for (const [key, comment] of Object.entries(comments)) {
            if (key === commentId) {
                foundComment = comment;
                videoId = vid;
                commentKey = key;
                break;
            }
        }
        if (foundComment) break;
    }
    
    if (!foundComment) {
        showError('Comment not found');
        return;
    }
    
    if (action === 'delete') {
        try {
            const confirmed = await showConfirm('Are you sure you want to delete this comment?');
            if (!confirmed) return;
            
            const commentRef = database.ref(`Comments/${videoId}/${commentKey}`);
            
            await commentRef.remove();
            
            showSuccess('Comment has been deleted');
            // Update local data
            delete allComments[videoId][commentKey];
            updateCommentStats();
        } catch (error) {
            console.log('Comment deletion cancelled');
        }
    } else if (action === 'hide') {
        showSuccess('Comment has been hidden');
    } else if (action === 'warn') {
        showSuccess('Warning sent to user');
    }
    
    // Clear form
    document.getElementById('commentId').value = '';
}

// Utility functions
function formatDate(dateString) {
    if (!dateString) return 'Unknown date';
    
    try {
        const date = new Date(dateString);
        return date.toLocaleDateString('en-US', {
            year: 'numeric',
            month: 'short',
            day: 'numeric',
            hour: '2-digit',
            minute: '2-digit'
        });
    } catch (e) {
        return dateString;
    }
}

function copyToClipboard(text) {
    navigator.clipboard.writeText(text).then(() => {
        showSuccess('Copied to clipboard');
    }).catch(() => {
        // Fallback for older browsers
        const textArea = document.createElement('textarea');
        textArea.value = text;
        document.body.appendChild(textArea);
        textArea.select();
        document.execCommand('copy');
        document.body.removeChild(textArea);
        showSuccess('Copied to clipboard');
    });
}

function showLoading(message) {
    // Create loading toast
    showToast('info', 'Loading', message);
}

function hideLoading() {
    // Remove any loading toasts
    const toasts = document.querySelectorAll('#toastContainer .toast');
    toasts.forEach(toast => {
        if (toast.querySelector('.toast-title').textContent === 'Loading') {
            toast.remove();
        }
    });
}

function showSuccess(message) {
    showToast('success', 'Success', message);
}

function showError(message) {
    showToast('error', 'Error', message);
}

function showWarning(message) {
    showToast('warning', 'Warning', message);
}

function showToast(type, title, message) {
    const container = document.getElementById('toastContainer');
    if (!container) return;
    
    const toast = document.createElement('div');
    toast.className = `toast ${type}`;
    
    const icon = type === 'success' ? 'fa-check-circle' :
                 type === 'error' ? 'fa-exclamation-circle' :
                 type === 'warning' ? 'fa-exclamation-triangle' :
                 'fa-info-circle';
    
    toast.innerHTML = `
        <i class="fas ${icon}"></i>
        <div class="toast-content">
            <div class="toast-title">${title}</div>
            <div class="toast-message">${message}</div>
        </div>
        <button class="toast-close">&times;</button>
    `;
    
    container.appendChild(toast);
    
    // Auto remove after 5 seconds
    setTimeout(() => {
        toast.style.opacity = '0';
        toast.style.transform = 'translateX(100%)';
        setTimeout(() => toast.remove(), 300);
    }, 5000);
    
    // Close button
    toast.querySelector('.toast-close').addEventListener('click', () => {
        toast.style.opacity = '0';
        toast.style.transform = 'translateX(100%)';
        setTimeout(() => toast.remove(), 300);
    });
}

// Placeholder functions
function reviewReport(id) {
    showSuccess(`Reviewing report ${id}`);
}

function dismissReport(id) {
    showSuccess(`Report ${id} dismissed`);
}

// Make functions available globally
window.viewUserDetails = viewUserDetails;
window.handleBanClick = handleBanClick;
window.unbanUser = unbanUser;
window.deleteUser = deleteUser;
window.banUserFromModal = banUserFromModal;
window.deleteUserFromModal = deleteUserFromModal;
window.showVideoDetails = showVideoDetails;
window.playVideo = playVideo;
window.deleteVideo = deleteVideo;
window.deleteVideoFromModal = deleteVideoFromModal;
window.changePage = changePage;
window.reviewReport = reviewReport;
window.dismissReport = dismissReport;
window.copyToClipboard = copyToClipboard;
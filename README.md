# Beni
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Rwanda Digital Services | Secure Cloud</title>
    <style>
        :root {
            --rwanda-blue: #00A1DE;
            --rwanda-yellow: #FAD201;
            --rwanda-green: #20603D;
            --white: #ffffff;
            --bg: #f0f2f5;
        }

        body { font-family: 'Segoe UI', sans-serif; margin: 0; background: var(--bg); color: #333; }
        header { background: var(--rwanda-blue); color: white; padding: 2rem 1rem; text-align: center; border-bottom: 6px solid var(--rwanda-yellow); }
        .container { max-width: 1100px; margin: 30px auto; padding: 0 20px; }

        /* Admin Section - Hidden by default */
        #admin-section { 
            display: none; 
            background: var(--white); 
            padding: 20px; 
            border-radius: 12px; 
            margin-bottom: 30px; 
            border: 3px dashed var(--rwanda-blue);
            box-shadow: 0 4px 10px rgba(0,0,0,0.1);
        }

        input { padding: 10px; margin: 5px; border: 1px solid #ccc; border-radius: 5px; width: 200px; }

        .service-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(320px, 1fr)); gap: 25px; }
        .card { background: var(--white); border-radius: 15px; padding: 25px; box-shadow: 0 10px 20px rgba(0,0,0,0.05); border-left: 8px solid var(--rwanda-green); position: relative; }
        .price-tag { font-size: 1.2rem; color: var(--rwanda-blue); font-weight: bold; margin: 15px 0; }
        
        .momo-btn { width: 100%; background: var(--rwanda-yellow); color: #000; border: none; padding: 14px; border-radius: 8px; font-size: 1rem; cursor: pointer; font-weight: bold; }
        .admin-btn { background: var(--rwanda-blue); color: white; border: none; padding: 12px 20px; border-radius: 5px; cursor: pointer; }
        
        /* Secret button at the bottom */
        #secret-trigger { opacity: 0.05; cursor: default; text-align: center; margin-top: 50px; }
    </style>
</head>
<body>

<header>
    <h1>Rwanda Service Portal</h1>
    <p>Official Digital Hub</p>
</header>

<div class="container">
    <div id="admin-section">
        <h3>Owner Dashboard: Add New Service</h3>
        <input type="text" id="newTitle" placeholder="Service Name">
        <input type="text" id="newDesc" placeholder="Description">
        <input type="number" id="newCost" placeholder="Cost (RWF)">
        <button class="admin-btn" id="addBtn">Post to Cloud</button>
        <button onclick="document.getElementById('admin-section').style.display='none'" style="background:none; border:none; color:red; cursor:pointer;">Close</button>
    </div>

    <div id="serviceContainer" class="service-grid">
        <p>Connecting to secure database...</p>
    </div>
</div>

<div id="secret-trigger" onclick="unlockAdmin()">.</div>

<script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/10.8.0/firebase-app.js";
    import { getFirestore, collection, getDocs, addDoc } from "https://www.gstatic.com/firebasejs/10.8.0/firebase-firestore.js";

    // 1. REPLACE THESE with your Firebase Keys
    const firebaseConfig = {
        apiKey: "YOUR_SECRET_KEY",
        authDomain: "your-project.firebaseapp.com",
        projectId: "your-project-id",
        storageBucket: "your-project.appspot.com",
        messagingSenderId: "123456789",
        appId: "1:123456789:web:abcdefgh"
    };

    const app = initializeApp(firebaseConfig);
    const db = getFirestore(app);

    // 2. Secret Unlock Function
    window.unlockAdmin = () => {
        const pass = prompt("Enter Secret Owner Password:");
        if (pass === "Rwanda2026") { // You can change this password
            document.getElementById('admin-section').style.display = 'block';
            window.scrollTo(0,0);
        } else {
            alert("Access Denied");
        }
    };

    // 3. Render Services from Cloud
    async function loadServices() {
        const container = document.getElementById('serviceContainer');
        const querySnapshot = await getDocs(collection(db, "services"));
        container.innerHTML = '';

        querySnapshot.forEach((doc) => {
            const { title, desc, cost } = doc.data();
            container.innerHTML += `
                <div class="card">
                    <h3>${title}</h3>
                    <p>${desc}</p>
                    <div class="price-tag">${Number(cost).toLocaleString()} RWF</div>
                    <button class="momo-btn" onclick="alert('MoMo Payment Requested for ${title}')">Pay with MoMo</button>
                </div>`;
        });
    }

    // 4. Add New Service Logic
    document.getElementById('addBtn').addEventListener('click', async () => {
        const title = document.getElementById('newTitle').value;
        const desc = document.getElementById('newDesc').value;
        const cost = document.getElementById('newCost').value;

        if (title && desc && cost) {
            await addDoc(collection(db, "services"), { title, desc, cost: Number(cost) });
            alert("Success! Service is now live.");
            location.reload();
        }
    });

    loadServices();
</script>
</body>
</html>

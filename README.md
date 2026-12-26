<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:1f3a5f,100:2d7d9a&height=200&section=header&text=Machinify&fontColor=ffffff&fontSize=52&animation=fadeIn&desc=Predictive%20Maintenance%20Web%20Dashboard&descAlignY=58&descSize=18" alt="Machinify: predictive maintenance web dashboard" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white" alt="Express">
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Chart.js-FF6384?style=for-the-badge&logo=chartdotjs&logoColor=white" alt="Chart.js">
  <img src="https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=threedotjs&logoColor=white" alt="Three.js">
</p>

<p align="center">
  <a href="#-features">Features</a> · <a href="#-project-structure">Structure</a> · <a href="#-running-locally">Running locally</a> · <a href="#-author">Author</a>
</p>

---

A web interface for monitoring industrial machines, part of the **Machinify** predictive maintenance project. The goal is to help maintenance teams spot problems before a machine fails.

## ✨ Features

- 🔐 Sign up and sign in
- ⚙️ Dashboard to add, view and edit machines and their parameters
- 🌡️ Temperature and vibration monitoring views
- 📊 Overview of active, inactive and failed machines, with charts
- ℹ️ About page introducing the project

## 🛠️ Built with

| Layer | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript, Chart.js, Three.js |
| Backend | Node.js, Express |
| Database | MongoDB with Mongoose |

## 📁 Project structure

| File | Purpose |
|---|---|
| `index.js` | Express server entry point |
| `index.html` | Landing page |
| `login.html`, `signup.html` | Account pages |
| `Dashboard.html` | Machine management and monitoring |
| `failed-machines.html` | Machine status overview |
| `auth.js`, `users.js` | Frontend authentication and user helpers |

## 🚀 Running locally

> **Note:** `package.json`, `routes/` and `models/` are not in this repository yet, so the server cannot run from a fresh clone.

Once those files are added:

1. Clone the repository: `git clone https://github.com/HANAHNABILL/MachinifyWebsite.git`
2. Install dependencies: `npm install`
3. Create a `.env` file containing `MONGODB_URI=your_connection_string`
4. Start the server: `node index.js`
5. Open `http://localhost:3000`

## 👋 Author

**Hana Nabil Ahmed**: [GitHub](https://github.com/HANAHNABILL) · [LinkedIn](https://www.linkedin.com/in/hana-nabil-504871319)

# 🪙 Coin Collector Game

A 2D arcade-style game developed using **Unity 6 and C#**, where players control a catcher to collect falling coins while avoiding dangerous bombs. Test your reflexes, aim for the target score, and survive with your limited lives!

## 🎮 About the Game

**Coin Collector** is a simple yet engaging arcade game built with Unity. Coins and bombs spawn randomly and fall from the top of the screen. The player must move the catcher horizontally to collect coins, increase their score, and avoid bombs.

The objective is simple: **Collect 20 coins without losing all 3 lives!**

## ✨ Features

- **Player Movement:** Control the catcher using keyboard arrow keys.
- **Random Object Spawning:** Coins and bombs spawn at random horizontal positions.
- **Scoring System:** Earn 1 point for every coin collected.
- **Lives System:** Start with 3 lives. Each bomb collision reduces your lives by 1.
- **Victory Condition:** Collect 20 coins to win the game.
- **Game Over Condition:** Lose all 3 lives to end the game.
- **Game UI:** Displays the player's score and remaining lives.
- **Visual Feedback:** Dedicated victory and game-over screens with transition effects.
- **Collision Detection:** Uses Unity's 2D physics system and trigger colliders.

## 🕹️ Controls

| Key | Action |
|:---:|---|
| ⬅️ Left Arrow | Move the catcher left |
| ➡️ Right Arrow | Move the catcher right |

## 🛠️ Technologies & Tools

| Technology | Purpose |
|---|---|
| Unity 6 | 2D game development |
| C# | Game logic and scripting |
| Unity 2D Physics | Collision and trigger detection |
| TextMeshPro | In-game UI and text rendering |
| Git & GitHub | Version control and project hosting |

## 📂 Project Structure

```text
Coin_Collector_Game/
│
├── Assets/
│   ├── Prefabs/
│   │   ├── coin.prefab
│   │   └── bomb.prefab
│   │
│   ├── Scenes/
│   │   └── Main.unity
│   │
│   ├── Scripts/
│   │   ├── Catcher.cs
│   │   ├── FallingObject.cs
│   │   ├── GameManager.cs
│   │   └── ObjectSpawner.cs
│   │
│   ├── Sprites/
│   └── TextMesh Pro/
│
├── Packages/
├── ProjectSettings/
└── README.md
```

## 🚀 Getting Started

Follow these steps to run the project locally.

### Prerequisites

- Unity Hub
- Unity 6 Editor
- Git

### Installation & Setup

**1. Clone the repository**

```bash
git clone https://github.com/SAAMVED/Unity_workshop.git
```

**2. Open Unity Hub.**

**3. Add the project:**
- Click on **Add Project from Disk**.
- Navigate to the cloned repository.
- Select the `WorkShop2` folder.

**4. Open the project** using a compatible Unity 6 editor.

**5. Open the Main scene:**

```text
Assets/Scenes/Main.unity
```

**6. Press the Play button** in Unity Editor to start playing!

## 🎯 Game Rules

1. Use the left and right arrow keys to control the catcher.
2. Collect falling coins to increase your score.
3. Avoid falling bombs to protect your remaining lives.
4. Reach **20 points** to win the game.
5. Lose all **3 lives** and the game ends.

## 👨‍💻 Developer

**Ansh**

B.Tech – Computer Science and Engineering (AI & ML)

## 🔗 Repository

[GitHub – Unity Workshop](https://github.com/SAAMVED/Unity_workshop)

---

*Developed with ❤️ using Unity 6 and C#.*

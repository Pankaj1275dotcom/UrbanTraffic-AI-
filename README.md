# 🚦 Urban Traffic – AI  
**Owner:** Pankaj Kumar Saini  

> An AI-powered intelligent traffic management system that dynamically optimizes signal timings using real-time traffic density analysis.

---

## 📌 Overview
Urban Traffic – AI is a smart traffic control system designed to reduce congestion, waiting time, and fuel consumption at intersections.  

Unlike traditional fixed-timer systems, this solution uses **AI + real-time image processing** to dynamically allocate green signal time based on actual traffic conditions.

---

## 🎯 Problem Statement
Urban traffic systems suffer from inefficiencies due to static signal timings and poor adaptability.

### Key Issues:
- ⏱️ Fixed signal timing leads to unnecessary delays  
- 🚗 Vehicles stop at multiple consecutive signals  
- ⛽ Increased fuel consumption and pollution  
- 📈 Rising congestion in urban areas  

---

## ❌ Limitations of Existing Systems

### Manual Control
- Requires heavy manpower  
- Not scalable or efficient  

### Timer-Based Systems
- Fixed timing (no real-time adaptation)  
- Causes delays in low-traffic lanes  

### Sensor-Based Systems
- Expensive hardware installation  
- Limited accuracy and coverage  

---

## 💡 Proposed Solution

An **AI-driven dynamic traffic management system** that:
- Uses **CCTV video feeds**  
- Detects and counts vehicles using image recognition  
- Dynamically adjusts signal timing  

### Core Idea:
> More traffic → More green time  
> Less traffic → Less green time  

---

## ⚙️ System Workflow

1. Capture live traffic images (CCTV)
2. Detect vehicles using image processing
3. Calculate traffic density
4. Send data to AI model
5. AI determines optimal signal timing
6. Update traffic signals dynamically

---

## 🧠 AI Logic Considerations
- Traffic density per lane  
- Vehicle types and average speed  
- Number of lanes  
- Signal switching delay  
- Processing time  

---

## 🚀 Features
- ✅ Fully automated system  
- ✅ Real-time adaptive signal control  
- ✅ Reduced waiting time  
- ✅ Improved traffic flow  
- ✅ Cost-effective (uses existing CCTV infrastructure)  

---

## 🛠️ Tech Stack

| Technology | Purpose |
|----------|--------|
| Python | Core implementation |
| NEAT | AI optimization |
| OpenCV | Vehicle detection |
| Pygame | Simulation |
| Matplotlib | Visualization |

---

## 📦 Installation

### Clone Repository
```bash
git clone https://github.com/your-username/urban-traffic-ai.git
cd urban-traffic-ai
```

### Install Dependencies
```bash
pip install neat-python
pip install pygame
pip install matplotlib
```

### Setup NEAT Config
- Download config file:  
  https://techwithtim.net/wp-content/uploads/2019/08/config-feedforward.txt  
- Rename it to:
```
config.txt
```

---

## ▶️ Run the Project

```bash
python simulation.py
```

---

## 📊 Results

| System Type | Vehicles Passed (1 Hour) |
|------------|------------------------|
| Static System | 2356 |
| AI Dynamic System | 3193 |

### 📈 Performance Improvement:
- 🚀 **+837 vehicles/hour**
- 📊 **~35% improvement**
- ⏱️ Reduced waiting time per signal cycle  

---

## 🔬 Future Enhancements
- Integration with IoT systems  
- Real-time dashboard  
- Multi-intersection coordination  
- Emergency vehicle prioritization  

---

## 👤 Author

**Pankaj Kumar Saini**  
- 📧 sainipankaj9456@gmail.com  
- 🔗 https://www.linkedin.com/in/pankaj-kumar-saini-432837347  
- 💻 https://github.com/Pankaj1275dotcom  

---

## ⭐ Support
If you found this project useful, give it a ⭐ on GitHub!

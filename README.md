# 🫁 LungSimulation-AI (LS-AI)

## 🎯 Project Goal / Төслийн зорилго
**LungSimulation-AI** is not just a detector — it is a *future prediction system* for lung health.  
**LS-AI нь “өвчин байна / байхгүй” гэж хэлэх биш, уушги цаашид хэрхэн муудахыг урьдчилан симуляци хийж харуулдаг AI юм.**

❌ Normal AI: “Pneumonia detected.”  
✅ LS-AI: “If untreated, respiratory failure risk becomes critical within 30–60 days.”

---

## 🧠 Problem It Solves / Ямар асуудлыг шийдэж байна вэ?
Air pollution, infection and chronic lung diseases progress silently.  
Монголд утаа, архаг өвчин ихэнхдээ хэт оройтож илэрдэг.

LS-AI predicts:
- How fast lung function is degrading  
- When life-threatening stage will occur

---

## ⚙️ Core Features / Гол боломжууд

| Feature (EN) | Тайлбар (MN) |
|-------------|--------------|
| 🩻 CT Lung Analysis | DICOM CT зургаас уушгины бодит өөрчлөлтийг уншина |
| 📉 Degradation Curve | Уушги хэрхэн муудахыг хугацаагаар моделчилно |
| ⏳ Mortality Risk Simulation | Амь насанд аюултай байдалд хэдийд хүрэхийг тооцоолно |
| 🔁 Disease Progression Model | Ирээдүйн уушгины байдлыг виртуалаар харуулна |
| 📝 Auto Clinical Report | Эмч уншихад бэлэн тайлан автоматаар гаргана |

---

## 🏥 How It Works / Ашиглалтын явц

1. Upload patient lung CT (DICOM)  
2. LS-AI evaluates current lung condition  
3. System simulates future progression  
4. Doctor receives:
   - Time-based risk score  
   - Urgency classification  
   - Treatment recommendation

---

## 🧪 Technology Stack

- FastAPI · Python  
- DICOM · OpenCV · NumPy  
- PyTorch · Time-Series Modeling  

---

## 🌍 Vision / Алсын хараа

**LungSimulation-AI is not about diagnosis.  
It is about saving lives *before* diagnosis is too late.**

LS-AI бол эмчид ирээдүйг харуулдаг уушгины хамгаалалтын систем юм.

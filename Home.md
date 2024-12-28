
![image](https://github.com/user-attachments/assets/cecd5700-20a8-423a-95af-86d53faea2d5)

---

![image](https://github.com/user-attachments/assets/43b1a9b3-10fa-46fe-9be6-7155e5a80e8f)

---

![image](https://github.com/user-attachments/assets/be7c8236-9ce9-433d-908c-3150c37ed514)

---

![image](https://github.com/user-attachments/assets/b0b91b83-94cc-4967-bbdd-597369d76952)

---

![image](https://github.com/user-attachments/assets/e6601ec4-5300-493b-9508-37fe2642f95b)

---

![image](https://github.com/user-attachments/assets/4350d599-85ac-42e2-b8c6-ed68432288dd)

---

![image](https://github.com/user-attachments/assets/2bd5cb50-ec92-4323-835e-2c3a07019128)

---

![image](https://github.com/user-attachments/assets/5e2d99b7-3c3c-4714-b1eb-e4bd93e9b0f0)


---


![image](https://github.com/user-attachments/assets/7f7ceae8-743b-4acf-94c4-a31175416461)

---

![image](https://github.com/user-attachments/assets/5e61c49d-430b-4c51-b701-85c36302d090)

---

![image](https://github.com/user-attachments/assets/37659a43-3046-45e8-b9eb-a0b45b3742fe)

---

How many partitions?

If I want to be able to write and read 1 GB/sec from a topic, and I know each consumer can only process 50 MB/s, then I know I need at least 20 partitions. This way, I can have 20 consumers reading from the topic and achieve 1 GB/sec.
If you don’t have this detailed information, our experience suggests that limiting the size of the partition on the disk to less than 6 GB per day of retention often gives satisfactory results.

















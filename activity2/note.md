2110415/2110506Software-defined Systems
Activity: Docker Compose

1. ให้นิสิตติดต้งั application ที่ประกอบด้วย

1) node_exporter 3 replicas
2) prometheus
3) grafana
   -project name คือ monitoring

- ใช้custom network ชื่อ"monitoring"
  -ก ำหนด resource limit ส ำหรับ node_exporter ให้ใช้CPU ได้ไม่เกิน 25%
  -ก ำหนด dependencies ที่เหมำะสม
  -Prometheus ดึงข้อมูลจำก node_exporter ทุกreplicas
  Hint: เขียน prometheus.yml ให้ต้งั targets เป็ น arrays
- targets: [monitoring-node-exporter-1:9100, monitoring-node-exporter-2:9100, monitoring-node-exporter-3:9100]
  หรือ
- targets:
- monitoring-node-exporter-1:9100
- monitoring-node-exporter-2:9100
- monitoring-node-exporter-3:9100
- ใช้ Docker Compose บนคอมพิวเตอร์ 1 เครื่อง ด้วยคำ สั่ง
  docker compose up --scale node-exporter=3 -d
  -รันคำ สั่งต่อไปน้ีเพื่อให้node-exporter ใช้CPU
  docker exec -d monitoring-node-exporter-1 sh -c "while true; do echo > /dev/null; done"
  docker exec -d monitoring-node-exporter-2 sh -c "while true; do echo > /dev/null; done"
  docker exec -d monitoring-node-exporter-3 sh -c "while true; do echo > /dev/null; done"
- ใช้ Grafana สร้ำง dashboard เพื่อ monitor metrics node_load1
  -รันโปรแกรม grader ขณะที่ทุกservice ท ำงำนอยู่ (รำยละเอียดของโปรแกรมจะแจ้งใน myCourseVille
  สิ่งที่ตอ้งส่ง
  -ไฟล์ compose.yml
  -ไฟล์ prometheus.yml
- screen capture กำรรันคำ สั่ง docker stats
- screen capture หน้ำจอของ Grafana: http://localhost:3000 แสดง metrics node_load1 ตัวอย่ำงเช่น
  (หมำยเหตุ: node_load1วัด load ของเครื่อง ไม่ใช่เฉพำะ container เนื่องจำก node-exporter ท้งั 3 ตัวรันอยู่บนเครื่องเดียวกัน
  จึงรำยงำนผลใกล้เคียงกัน ถ้ำอยู่คนละเครื่องก็จะต่ำงกัน)

ไปที่เว็ป [MongoDB](https://www.mongodb.com/)

# การติดตั้ง

1.เลือก community Server

![image](https://user-images.githubusercontent.com/110613702/183277085-61e94327-dd0b-436c-9d79-0410ba8ed05c.png)

2.เลือก download

![image](https://user-images.githubusercontent.com/110613702/183277090-150bec6b-607c-48ea-8059-d5098b77e16e.png)

3.ทำการ Run file แล้วกด Next

![image](https://user-images.githubusercontent.com/110613702/183277093-d4d0bd9f-a61c-4641-8a2a-491a43c6b1af.png)

4.กด ยอมรับเงื่อนไข แล้วกด Next

![image](https://user-images.githubusercontent.com/110613702/183277094-7a1e640d-72d6-43c8-ae3d-bb855f95790a.png)

5.เลือก complete

![image](https://user-images.githubusercontent.com/110613702/183277099-025221e8-ce35-40d4-a374-226a4590b5e2.png)

6.หากไม่ต้องการรัหัสในการเข้าถึงให้เลือก Network Service user แล้วกด Next

![image](https://user-images.githubusercontent.com/110613702/183277104-33df51d1-4e9b-4ba2-bb7d-f1db7c32d3a4.png)


7.หากต้องการติดตั้ง MongoDB Compass แล้วกดติ้กแล้ว กด Next

![image](https://user-images.githubusercontent.com/110613702/183277109-60689ef0-1eb5-4703-9427-7cb767fc9c8b.png)

8.กด install

![image](https://user-images.githubusercontent.com/110613702/183277112-85304a5e-e113-402e-bc5b-e110ff8ec067.png)

9.กด Finish

![image](https://user-images.githubusercontent.com/110613702/183277115-ef091e35-b53d-433c-94f3-754e97c0cc07.png)



***

## กรณี MongoDB compass ยังไม่มีในเครื่อง

ไปที่ https://www.mongodb.com/try/download/compass

![image](https://user-images.githubusercontent.com/110613702/183277158-ccf5c41a-8044-4333-99d7-03a69e402246.png)

10.กด download แล้ว ทำการกด Run

![image](https://user-images.githubusercontent.com/110613702/183277163-7978ea61-4ec6-47e8-986e-020fa07258c3.png)

11.กด connect เสร็จสิ้น


***
## ทดลองใช้สร้างและลบ database  

### การสร้าง database

1.พิม use admin เพื่อเข้าใช้ database  ของ admin (มีมาให้ตั้งแต่โหลด)

![image](https://user-images.githubusercontent.com/110613702/184499959-baad8093-c550-4ae7-b30f-e4cdaae2a397.png)

2.พิม use ตามด้วยชื่อ database ที่เราต้องการสร้าง (กรณีที่มีชื่อนี้แล้วจะเข้าใช้ database นั้น) 

![image](https://user-images.githubusercontent.com/110613702/184499967-b2760763-59be-42ec-b40e-16f32596ac1e.png)

3.การสร้าง collection โดยใช้คำสั่ง  db.createCollection(“ชื่อที่เราจะตั้ง”)

![image](https://user-images.githubusercontent.com/110613702/184499984-2a3b6afb-4ef8-481d-9b69-99e402fad2ec.png)

4.สร้าง สำเร็จ สังเกตจากบนหน้าจอมี Mydb เพิ่มขึ้นมาแล้ว

### การลบ database

1.เข้า database ที่ต้องการลบ

![image](https://user-images.githubusercontent.com/110613702/184500031-c6af3d6c-f4d9-42e2-9397-7c4b77d695f8.png)

2.ใช้คำสั่ง db.dropDatabase()

![image](https://user-images.githubusercontent.com/110613702/184500046-c917aa86-f931-4060-ab43-554eb6bc8b94.png)

3.เป็นอันเสร็จสิ้น
## การสมัคร

1.เข้าเว็ปของ[Heroku](https://dashboard.heroku.com/apps)

![image](https://user-images.githubusercontent.com/110613702/183255103-7573a50f-fe5e-4612-a1f8-421135478502.png)

2.หากมีบัญชีให้เลือก login หากไม่มีเลือก sign up

![image](https://user-images.githubusercontent.com/110613702/183255117-53816dc7-33b5-4eb0-ad3a-3d37440f3044.png)

3.ให้ไปที่ email ที่ทำการสมัคร

![image](https://user-images.githubusercontent.com/110613702/183255140-cefb262b-906b-4eea-9f07-53716d4cc556.png)

4. ทำการกด link ที่ได้จาก Heroku

![image](https://user-images.githubusercontent.com/110613702/183255149-02686688-0f1a-4768-a75c-1f86767541ae.png)

5.ตั้ง password

![image](https://user-images.githubusercontent.com/110613702/183255155-25ab55a0-6439-4baf-a9f9-3df1dfe39757.png)

6.เสร็จสิ้น

![image](https://user-images.githubusercontent.com/110613702/183255179-2f642b10-8cd6-48fc-ab3b-7abbfb382bc2.png)


***

## ทดลอง Deploy บน Heroku

1.เข้าเว็ปของ[Heroku](https://dashboard.heroku.com/apps)

![image](https://user-images.githubusercontent.com/110613702/184505507-446b79dd-60ec-45a7-8404-b7989e1d1198.png)

2.ทำการตั้งชื่อ app name แล้วเลือก region หลังจากนั้นกด create app

![image](https://user-images.githubusercontent.com/110613702/184505515-aff10eb1-9475-4c60-b4a8-fb28cdc03d9f.png)

3.ทำการติดตั้ง Heroku CLI

![image](https://user-images.githubusercontent.com/110613702/184505521-e28a2d61-b9f4-4265-803c-38464f645ef6.png)

4.เลือกโหลดตามความเหมาะสม

![image](https://user-images.githubusercontent.com/110613702/184505534-f25ffe4f-1e85-4d68-bda0-228284729dbc.png)

5.กด Next

![image](https://user-images.githubusercontent.com/110613702/184505546-b8073fb7-31be-4318-8d46-58148d9bf6f2.png)

6.กด install

![image](https://user-images.githubusercontent.com/110613702/184505557-38d81948-279e-4973-958d-1eb2320d1f55.png)

7.กด close

8. copy link จาก github ที่เราสนใจ (ในการทดลองครั้งนี้ได้ยืมมาจาก คุณปฏิภาณ เพ็งเภา)

![image](https://user-images.githubusercontent.com/110613702/184505612-1ef696e9-afc1-4b50-bf97-4e42f3eee230.png)

9.ใช้คำสั่ง `git clon` ตามด้วย link จากขั้นตอนที่8

![image](https://user-images.githubusercontent.com/110613702/184505617-ced61840-e228-4534-8911-c9dae0bffddf.png)

10. สร้างไฟล์ ชื่อ Procfile

![image](https://user-images.githubusercontent.com/110613702/184505622-2d414491-ca12-4622-932d-a3048c68777a.png)

11. พิม `web: npm start` ลงในไฟล์ แล้ว save

![image](https://user-images.githubusercontent.com/110613702/184505625-a0fa615c-2d1d-4c54-a58f-a47259aeb181.png)

12. ทำการ New terminal แล้วพิม `heroku login`

![image](https://user-images.githubusercontent.com/110613702/184505634-e58eb27f-2f07-4e4d-9900-bdd993d7e4a2.png)

13. กด Enter แล้ว login

![image](https://user-images.githubusercontent.com/110613702/184505665-d139ce82-e2e5-4dc3-b33f-5633350f8f9a.png)

14.login สำเร็จ

![image](https://user-images.githubusercontent.com/110613702/184505676-4ff82239-4369-4121-91d1-3a6b3873ebdf.png)

15. ใช้คำสั่ง `git init`

![image](https://user-images.githubusercontent.com/110613702/184505681-6749b392-7fc8-47f4-9770-81a50bf8510d.png)

16.ใช้คำสั่ง `heroku git:remote -a ตามด้วย ชื่อ app name ที่ตั้งไว้`

![image](https://user-images.githubusercontent.com/110613702/184505690-ccbf2c23-dcb9-431c-aa64-73c728bd7e98.png)

17. ทำการพิม 3 คำสั่ง ลงใน terminal Run ทีละคำสั่ง
กรณี `git push Heroku master` มีปัญหาให้ลองแทน `master` ด้วย `main`

![image](https://user-images.githubusercontent.com/110613702/184505705-af109250-6677-41ac-908e-796125650225.png)
![image](https://user-images.githubusercontent.com/110613702/184505706-76afce7b-12ac-4c75-a670-deebf6adbf02.png)

18. กลับไปที่ overview แล้ว กด Open app

![image](https://user-images.githubusercontent.com/110613702/184505716-7951717b-077d-4dc0-8e68-9986aabb71bb.png)

19.หาก error แก้ดังนี้

![image](https://user-images.githubusercontent.com/110613702/184505725-d9aa8d6c-1c59-4ea9-9df8-bb43c6138d36.png)

20. เพิ่ม let PORT = process.env.PORT || 5000; และแก้ไข บรรทัด 145 146

![image](https://user-images.githubusercontent.com/110613702/184505736-906526c2-e5e3-4a14-8969-c7cc24c61d6b.png)

![image](https://user-images.githubusercontent.com/110613702/184505742-f88ba488-3722-4698-aa8e-94906efaaeed.png)

21. แก้ไฟล์ Procfile

![image](https://user-images.githubusercontent.com/110613702/184505745-225128e3-3bec-4c54-a1e9-0d634ff0b243.png)

22.ใช้คำสั่ง `git add .` ตามด้วย `git commit -am "edite file"` และ `git push heroku main`

23. ทำการ refuse หน้าเว็ปใหม่อีกครั้ง 

![image](https://user-images.githubusercontent.com/110613702/184505776-b0f07be9-55fc-4d07-9ea8-86f94103f038.png)

ref:https://www.youtube.com/watch?v=3WNm7mFWmug&t=285s

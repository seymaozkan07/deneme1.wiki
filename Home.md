
#online bankacılık işlemlerini yapıldığı bir kod yazın.

users = {"123":{"name":"Monty Phyton", "password":"abc", "balance":20000},
        "124":{"name": "Ersin Python", "password":"abcd","balance":500}}


print("Python Bank'a Hoşgeldiniz")
cusNo = input ("Lütfen müşteri numaranızı giriniz: ")
cusPw = input ("Lütfen parolanızı giriniz: ")

if cusNo not in users:
    print("kullanıcı bulunamadı")
else:
    if cusPw == users[cusNo]["password"]:
        print("giriş başarılı")
        
        opt = input ("Lütfen işlem seçiniz: 1-Para çek 2-Para gönder")
        
        if int(opt) == 1:
            amount = int(input("miktar giriniz: ")) 
            if users[cusNo]["balance"] > amount:
                print(amount,"Tl'niz hazır.")
                users[cusNo]["balance"] -= amount
            else:
                print("bakiyeniz yetersiz")
                
        elif int(opt) == 2:
            sendNo = input("hangi hesaba göndermek istiyorsunuz?")
            amount = int(input("miktar giriniz: "))
            if users[cusNo]["balance"] >= amount:
                print("parolanız gönderiliyor.")
                users[cusNo]["balance"] -= amount
                users[sendNo]["balance"] += amount
                
            else:
                print("bakiyeniz yetersiz")
                
        else:
            print("bilgiler hatalı. giriş başarısız")


print(users)

class Ogrenci:

    def __init__(self, ad, soyad, tc_kimlik):
        self.ad = ad
        self.soyad = soyad
        self.__dersler = []
        self.tc_kimlik = tc_kimlik

    
    @property
    def tc_kimlik(self):
        return self.__tc_kimlik

    
    @tc_kimlik.setter
    def tc_kimlik(self, yeni_tc):

        if not isinstance(yeni_tc, str):
            raise TypeError("TC kimlik numarası metin olmalıdır!")

        if not yeni_tc.isdigit():
            raise ValueError("TC kimlik sadece rakamlardan oluşmalıdır!")

        if len(yeni_tc) != 11:
            raise ValueError("TC kimlik 11 haneli olmalıdır!")

        self.__tc_kimlik = yeni_tc

    
    def ders_ekle(self, ders):
        self.__dersler.append(ders)

    
    def bilgileri_goster(self):
        print("Ad:", self.ad)
        print("Soyad:", self.soyad)
        print("TC Kimlik:", self.tc_kimlik)
        print("Dersler:", self.__dersler)



try:
    ogrenci1 = Ogrenci("Tuğba", "Örnek", "12345678901")

    ogrenci1.ders_ekle("Python")
    ogrenci1.ders_ekle("Veritabanı")

    ogrenci1.bilgileri_goster()

    # TC kimlik değiştirme
    ogrenci1.tc_kimlik = "12345678902"

    print("Yeni TC:", ogrenci1.tc_kimlik)

except (TypeError, ValueError) as hata:
    print("Hata:", hata)

İçindekiler
===========

[1. GİRİŞ 3]

[1.1. AMAÇ 3]

[1.2. KAPSAM 3]

[2. FRAMEWORK KATMANLARI ve FONKSİYON TANITIMLARI 4]

[2.1. ENTITIES KATMANI 4]

[2.1.1. CONCRETE KLASÖRÜ 4]

[2.1.2. DTOS KLASÖRÜ 6]

[2.2. DATA ACCESS KATMANI 8]

[2.2.1. ABSTRACT KLASÖRÜ 8]

[2.2.2. CONCRETE KLASÖRÜ 9]

[2.2.3. MIGRATIONS KLASÖRÜ 14]

[2.3. BUSINESS KATMANI 15]

[2.3.1. BUSINESS ASPECTS KLASÖRÜ 15]

[2.3.2. CONSTANTS KLASÖRÜ 17]

[2.3.3. DEPENDENCY RESOLVERS KLASÖRÜ 18]

[2.3.4. HANDLERS KLASÖRÜ 20]

[2.3.5. VALIDATIONRULES KLASÖRÜ 40]

[2.4. WEB API 43]

[2.4.1. CONTROLLERS 43]

[2.4.2. PROGRAM.CS SINIFI 58]

[2.4.3. STARTUP.CS SINIFI 59]

[3. KULLANILAN TEKNOLOJİLER 61]

[3.1. AUTOFAC 61]

[3.2. ENTITY FRAMEWORK 61]

[3.3. NPGSQL 63]

[3.4. FLUENT VALIDATION 63]

[3.5. SWAGGER 64]

[3.5.1. SWASHBUCKLE 64]

[3.6. JWT 65]

[3.7. NLOG 66]

[3.8. LOG4NET 67]

[3.9. RABBITMQ 68]

[3.10. REDIS 68]

[3.11. MEDIATR 70]

[3.12. MICROSOFT 70]

[4. ARKA PLANDA KULLANILAN PATTERNLER 71]

[4.1. SOLID Prensipleri 71]

[4.1.1. SINGLE RESPONSIBILITY PRENSİBİ 71]

[4.1.2. OPEN / CLOSED PRENSİBİ 71]

[4.1.3. LISKOV SUBSTITUTION PRENSİBİ 72]

[4.1.4. INTERFACE SEGREGATION PRENSİBİ 72]

[4.1.5. DEPENDENCY INVERSION PRENSİBİ 72]

[4.2. ASPECT ORIENTED PROGRAMMING (AOP) 73]

[4.2.1. CROSS CUTTING CONCERNS (CCC) 73]

[4.3. MODEL VİEW CONTROLLER PATTERN(MVC) 74]

[4.3.1. MODEL 75]

[4.3.2. VIEW 75]

[4.3.3. CONTROLLER 75]

[4.3.4. MVC YAŞAM DÖNGÜSÜ 75]

[4.4. OBJECT RELATIONAL MAPPING (ORM) 76]

[4.4.1. CODE FIRST YAKLAŞIMI 76]

[4.5. DATA TRANSFER OBJECT (DTO) 76]

[4.6. REPOSITORY PATTERN 77]

[4.7. COMMAND QUERY RESPONSIBILITY SEGREGATION 78]

[5. REFERANSLAR 80]

1.  GİRİŞ 
    =====

    1.  AMAÇ
        ----

Bu dokümanın hazırlanmasının amacı, SOLID prensipleri ile CQRS yaklaşımını benimseyerek, **.netCore** altyapısına ve yazılım mühendisliği pratiklerine uygun olarak kodlanmış **Sennedjem Uygulama Çatısı**nın (Sennedjem Framework) tanıtılmasını sağlamaktır.

KAPSAM
------

Bu doküman Sennedjem Framework’ü kullanmaya yeni başlayanlar için hazırlanmıştır. Dokümanda Sennedjem Framework’ünün katmanları, katmanlarda yer alan fonksiyonların işlevleri ve nasıl kullanılması gerektiği örnek sınıflar üzerinden anlatılmaktadır.

FRAMEWORK KATMANLARI ve FONKSİYON TANITIMLARI
=============================================

Sennedjem Uygulama Çatısında beş (5) adet katman bulunmaktadır. **Core** katmanı dışındaki tüm katmanlar web ve/veya mobil bir uygulamanın geliştirilmesiyle alakalı olup **Core** katmanı bu katmanların kullanacağı yardımcı metot ve sınıfları içermektedir. Bu katmanlar sırasıyla

-   Core

-   Entities

-   DataAccess

-   Business

-   WebAPI

Uygulamaya dönüşmeden önceki son katman Web API katmanıdır. Bu katman üzerine Angular, Java, Blazor, React, Vue vb gibi uygulama çatıları kurularak web ya da mobil tabanlı son kullanıcı yazılımları oluşturulabilir.

ENTITIES KATMANI
----------------

**Entities** katmanında domain olarak adlandırılan veritabanı tablolarına karşılık gelen somut nesneler yer alır. Diğer bir deyişle proje boyunca kullanacağımız ana sınıflarımızı belirliyoruz. Proje içerisinde bu katmanda **Concrete** ve **Dtos** olmak üzere iki klasör yer alır.

### CONCRETE KLASÖRÜ

Bu klasör içerisinde veri tabanında yer alacak olan nesneleri birebir map eden örnek sınıflar bulunmaktadır. İsimlendirmelerde veri tabanında yer alan tablo isimleri çoğul iken uygulama çatısı üzerinde bu katmanda yer alan sınıf isimleri tekil olarak verilmiştir. Bir nesne örneği oluşturulduğunda veri tabanına eklenecek tek bir satır kayıt bu şekilde temsil edilmektedir. Sennedjem Uygulama Çatısın da veritabanı operasyonlarında **Repository Pattern** kullanıldığı için generic sınıf kısıtlarında veritabanı nesnelerini diğer nesnelerden ayırabilmenin yolu olarak bu sınıflar boş bir imzaya sahip **IEntity** arabiriminden türer.

**Şekil 1** üzerinde de görüldüğü üzere **Category** sınıfı **IEntity** arabiriminde türer ve içerisinde iki adet nesne özelliği bulundurur.

**CategoryId** nesne özelliğinin üzerinde yer alan **\[Key\]** sözcüğü bu özelliğin veritabanı üzerinde **Birincil Anahtar** (primary key) olduğunu belirtir.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image1.png" style="width:6in;height:2.79167in" />

Şekil 1

**Şekil 1** üzerinde gösterilen **Category** sınıfı gibi bu klasör içerisinde aynı zamanda **Şekil 2** ve **Şekil 3** üzerinde görüldüğü gibi **Product** ve **Log** sınıfları da bulunmaktadır. Diğer örnek sınıflardan farklı olarak **Log** sınıfı uygulama çatısına ait genişletilebilir bir sınıftır.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image2.png" style="width:6.3in;height:4.06597in" />

Şekil 2

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image3.png" style="width:6.3in;height:3.14514in" />

Şekil 3

### DTOS KLASÖRÜ

**DTO** olarak yapılan kısaltma **Data Transfer Object** yani veri aktarım nesneleridir. Web API katmanımız veritabanı varlıklarını, istemciler (client) için kullanıma sunar. Neden **DTO** sınıflarına ihtiyaç duyulduğunu anlatmak gerekirse, istemci doğrudan veritabanı tablolarımızı eşleyen nesnelerle gönderilen verileri alır. Bununla birlikte bu şekilde kullanım her zaman iyi bir fikir değildir. Bazen istemciye göndereceğimiz verilerin şeklini değiştirmek isteriz. Bunu gerçekleştirmek için veri aktarım nesnelerine ihtiyaç duyulmaktadır. Bir **DTO**, verilerin ağ üzerinden nasıl gönderileceğini tanımlayan bir nesnedir. \[Bkz. Şekil 4\]

Sennedjem Uygulama Çatısında **Dtos** klasörünün altında bu uygulama çatısı ile geliştirilen bir uygulamanın kullanıcı kaydı yaratmak (**Register**) ve giriş yapmak (**Login**) için kullanılacak olan sınıflar yer alır.

Giriş yapmak için kullanılan sınıf **UserForLoginDto** sınıfıdır ve bu sınıf **Şekil 4** üzerinde de gösterildiği gibi **IDto** arabiriminden geçerleme yapılmaktadır. Sistemin işleyişi yine bu şekilde **Repository Pattern** kullanımına uygun generic sınıfların DTO sınıflarını anlayabileceği hale getirilmiştir.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image4.png" style="width:6in;height:2.38542in" />

Şekil 4

Sisteme kayıt olmak için kullanılan sınıf ise **UserForRegisterDto** sınıfıdır. **Şekil 4** üzerinde gösterilen **UserForLoginDto** sınıfı gibi **Şekil 5** üzerinde gösterilen **UserForRegisterDto** sınıfı da **IDto** arabiriminde türemiştir.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image5.png" style="width:6.3in;height:3.10069in" />

Şekil 5

DATA ACCESS KATMANI
-------------------

Bu katmanda sadece veri tabanı işlemleri yapılmaktadır. Bu katmanın görevi veriyi ekleme, silme, güncelleme ve veri tabanından çekme işlemidir. Bu katmanda bu işlemlerden başka herhangi bir işlem yapılmamaktadır. \[Bkz. 5\]

### ABSTRACT KLASÖRÜ

Sennedjem Uygulama Çatısı projesinde **Repository Pattern**’i uygulanmıştır. Bu tasarım deseni projelerde veriye erişimin ve yönetimin tek noktaya indirilmesini sağlayan bir tasarım desenidir. .Net Core projelerinin doğası itibariyle asyncawait tasarım desenine de uygun olarak kodlanmıştır. Bu tasarım deseni ile;

-   Kod tekrarlarından kaçınılır.

-   Hata yakalamak kolaylaşır.

-   Kod yazımı ve okunuşu kolaylaşır.

-   Test edilebilir bir yapı kurgulanır. \[Bkz. 3\]

**Şekil 6** üzerinde gösterilen **ICategoryDal** arabirimi içerisine **Category** sınıfı alan **IEntityRepository** arabiriminde geçerleme yapılmakta ve içerisinde herhangi bir metot bulunmamaktadır. Bütün metotlar **IEntityRepository** arabiriminde generic olarak yazılmıştır.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image6.png" style="width:6.3in;height:0.86042in" />

Şekil 6

**Şekil 6** üzerinde gösterilen **ICategoryDal** gibi bu klasör içerisinde aynı zamanda **Şekil 7** ve **Şekil 8** üzerinde görüldüğü gibi **IProductDal** ve **IUserDal** arabirimleri de bulunmaktadır. **Şekil 7** üzerinde gösterilen **IProductDal** arabirimi içerisine **Product** sınıfı alan **IEntityRepository** arabiriminde geçerleme yapılmakta ve içerisinde herhangi bir metot bulunmamaktadır.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image7.png" style="width:6.3in;height:1.21667in" />

Şekil 7

Fakat **Şekil 8** üzerinde gösterilen örnek kullanımında **IUserDal** arabirimi içerisine **User** sınıfı alan **IEntityRepository** arabiriminde implemente edilmekte ve içerisinde talep edilen kullanıcının yetki bilgisini liste olarak dönen ekstra bir **GetClaims** adlı metot bulunmaktadır. Bu da mevcut yapının **SOLID** prensiplerinin “**O**” harfine yani **Open/Closed** **Prensibine** uygun olarak mevcut kodlama yapısını hiç değiştirmeden genişletilebilmesine imkân tanımaktadır.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image8.png" style="width:6.3in;height:1.24236in" />

Şekil 8

### CONCRETE KLASÖRÜ

Bu klasör içerisinde veritabanı yönetim sistemlerinin çeşidine göre veritabanı bağlanma biçimleri yer alır. Bir önceki bölümde anlatılan **I&lt;InterfaceName&gt;Dal** şeklindeki kullanım örneği sistemin herhangi bir veritabanı teknolojisinin uygulanması aşamasında bağımlılıkların gevşek (Loosely Coupled) olmasını sağlamaktadır. İçerisinde **EntityFramework (ÖnTanımlı olarak MsSql)** \[Bkz. 14\] ve **NpgSql** \[Bkz. 15\] gibi iki tip veritabanı yönetim sisteminin geçerlemesini gösteren örnek kullanım klasörleri yer alır. Bu klasörler aynı zamanda kullanılan kütüphanelerin de adlarıdır. Bu şekilde bir klasör ayırma tekniği yazılımın devredilebilir olmasında çok etkin rol oynamakta var olan bir projeyi devralacak yeni bir yazılım geliştiricinin hangi teknolojinin kullanıldığını takip etmesini kolaylaştıracaktır. Böylece eğer istenirse farklı veritabanı yönetim sistemleri üzerinde çalışma gerçekleştirilebilir ve /veya uygulamanın gerçekleştirimi aşamasında çeşitli ekiplere dağıtımını ve farklı teknolojilerle çalışılabilmesini sağlar.

#### ENTITY FRAMEWORK KLASÖRÜ

**EntityFramework** klasörü adından da anlaşıldığı gibi ismini Microsoft’un **ORM** altyapısı olarak kullanılan Entity Framework teknolojisinden almıştır. Entity Framework, Microsoft tarafından geliştirilen .NET tabanlı bir **ORM** (**Object Relational Mapping**) aracıdır. **ORM** araçları ilişkisel veri tabanı ile nesneye yönelik programlama arasında bir tür köprü özelliği gören ve ilişkisel veri tabanındaki bilgilerimizi yönetmek için, nesne modellerimizi kullandığımız bir tekniktir / metottur. Yani veri tabanındaki tabloları sınıflara, kolonları alan/özelliklere, kayıtları ise objelere dönüştürerek uygulamanın direkt olarak veri tabanına erişmesine gerek kalmadan tüm veri tabanı işlemlerini gerçekleştirir. Bu sayede veri tabanı işlemlerinin sql kodları yazmadan nesneler üzerinden kolayca yapılmasını sağlar. \[Bkz. 4\]

**Şekil 9** üzerinde gösterilen ve **EntityFramework** klasörü altında bulunan **Contexts** klasörünün içerisinde yer alan **NorthwindContext** sınıfı **DbContext** sınıfından türer ve veri tabanına bağlanmak için verilmesi gereken “**ConnectionString**” bilgisini bulundurur. Ayrıca **DbContext** sınıfından türeyen **NorthwindContext** sınıfı veri tabanı tablolarına ve görünümlerine eşlenen nesnelerin **DbSet** türü özelliklerini içermelidir. **DbSet** sınıfı **CRUD (Create, Read, Update, Delete)** işlemleri yapmak için kullanılabilen bir varlık kümesini temsil eder.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image9.png" style="width:6.36667in;height:3.06332in" />

Şekil 9

Aynı zamanda **EntityFramework** klasörünün içerisinde **EfCategoryDal**, **EfProductDal** ve **EfUserDal** olmak üzere **Concrete** klasöründe bulunan arabirimleri geçerleyen üç örnek sınıf yer alır.

**Şekil 10** üzerinde gösterilen **EfCategoryDal** örnek sınıfı **EfEntityRepositoryBase** sınıfından ve **ICategoryDal** arabiriminde geçerlenmiştir. Örnek olarak gösterilen **EfCategoryDal** sınıfı **EfEntityRepositoryBase**’den türerken içerisine **Category** ve **NorthwindContext** sınıflarını parametre olarak alır.

**EfEntityRepositoryBase** sınıfı ise **Core** Katmanında bulunan ve **Repository Pattern**’i uygulayan generic bir sınıf olup içerisine **IEntity** arabiriminde geçerleyen bir veritabanı nesnesi örneği (**TEntity**) ve **DbContext** sınıfından türeyen bir sınıf (**TContext**) olmak üzere iki generic parametre alır **Category** sınıfı ve **NorthwindContext** sınıfı bu şekilde oluşturulmuştur.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image10.png" style="width:6.3in;height:1.48194in" />

Şekil 10

**Şekil 11** üzerinde de görüldüğü gibi **EfProductDal** sınıfı **EfEntityRepositoryBase** sınıfından ve **IProductDal** arabiriminde geçerlenmiştir. **EfProductDal** sınıfı **EfEntityRepositoryBase’den** türerken içerisine **Product** ve **NorthwindContext** sınıflarını parametre olarak alır.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image11.png" style="width:6.3in;height:1.50278in" />

Şekil 11

**Şekil 12** üzerinde de görüldüğü gibi **EfUserDal** sınıfı **EfEntityRepositoryBase** sınıfından ve **IUserDal** arabiriminde geçerlenmiştir. **EfUserDal** sınıfı **EfEntityRepositoryBase**’den türerken içerisine **User** ve **NorthwindContext** sınıflarını parametre olarak alır. Aynı zamanda bu sınıf **IUserDal** arabiriminde geçerlendiği için o arabirim üzerinde de kullanıcının yetki bilgisini liste olarak dönen **GetClaims** fonksiyonu bulunmaktadır ve bu fonksiyonun kodlanması **EfUserDal** sınıfı üzerinde gerçekleştirilmektedir. Bu metot hangi sınıf için gerekli ise o sınıfta kodlama gerçekleştirilmiş olup diğer sınıfları etkilememektedir.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image12.png" style="width:6.3in;height:2.77708in" />

Şekil 12

#### NPGSQL KLASÖRÜ

**NpgSql** klasörü adından da anlaşıldığı gibi ismini **PostgreSql Veritabanı Yönetim** **Sistemi**’nin, .**netCore** için uyarlanmış **NpgSql** adında bir sağlayıcıdan (**provider**) almıştır. **PostgreSql** veri tabanına .NET teknolojileri tarafından erişebilmek için **NpgSql** adında bir sağlayıcı geliştirmiştir. Bu sağlayıcı aracılığı ile veri tabanına sorgular atmak mümkündür. Ancak günümüzde **ORM** araçlarının yaygınlaşması ile birlikte sağlayıcı kullanarak veri tabanına erişim yerine **ORM** araçları tercih edilmektedir. Microsoft .NET tarafında kullanılan ORM aracı **Entity Framework**’tür. **Entity Framework** kullanarak **PostgreSql** veri tabanına erişmek için **NpgSql** paketlerini **Nuget** üzerinden indirmek gerekmektedir \[Bkz. 6\].

**Nuget**; Microsoft geliştirme platformu için 2010’da piyasaya sunulan ve 2012 ile **Visual Studio IDE**’sinde ön tanımlı olarak yüklü gelen **Nuget**, **Visual Studio** projelerimiz için eklemek istediğimiz üçüncü parti paketleri (**sonradan eklenebilen programlar, AjaxControlToolkit, Jquery, Facebook, log4net, vb. harici paketler**) ve DLL (**Dynamic Link Library**) bizim yerimize otomatik olarak ekleyen ücretsiz ve açık kaynak paket yöneticisidir. \[Bkz. 7\]

**PostgreSql** ise **açık kaynak kodlu** ve tamamen ücretsiz nesne ilişkisel veri tabanı sistemidir. SQL dilinin güvenlik, depolanabilirlik ve ölçeklendirilebilme özelliklerinden faydalanan **PostgreSql** birçok alanda veri tabanı yöneticisi olarak da kullanılmaktadır. Aynı zamanda yukarıda bahsettiğimiz ücretsiz ve açık kaynaklı olması nedeni ile **PostgreSql** birçok veri tabanının aksine tamamen uyarlanabilir yapıdadır \[Bkz. 8\].

**Şekil 13** üzerinde gösterilen ve **NpgSql** klasörü altında bulunan **Contexts** klasörünün içerisinde yer alan **NorthwindNPgSqlDbContext** sınıfı **DbContext** sınıfından türer ve veri tabanına bağlanmak için verilmesi gereken “**ConnectionString**” bilgisini bulundurur. Ayrıca **DbContext** sınıfından türeyen **NorthwindNPgSqlDbContext** sınıfı veri tabanı tablolarına ve görünümlerine eşlenen nesnelerin **DbSet** türü özelliklerini içermelidir. **DbSet** sınıfı **CRUD (Create, Read, Update, Delete)** işlemleri yapmak için kullanılabilen bir varlık kümesini temsil eder.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image13.png" style="width:6.3in;height:2.89792in" />

Şekil 13

Aynı zamanda **NpgSql** klasörünün içerisinde **PgCategoryDal**, **PgProductDal** ve **PgUserDal** olmak üzere üç örnek sınıf daha yer alır.

**Şekil 14** üzerinde gösterilen **PgCategoryDal** sınıfı **EfEntityRepositoryBase** sınıfından ve **ICategoryDal** arabiriminden geçerlenmiştir. **EfEntityRepositoryBase** sınıfı generic bir sınıf olup içerisine **IEntity** arabiriminde geçerlenen bir sınıf ve **DbContext** sınıfından türeyen bir sınıf olmak üzere iki parametre alır. **PgCategoryDal** sınıfı **EfEntityRepositoryBase**’den türerken içerisine **Category** ve **NorthwindNPgSqlDbContext** sınıflarını parametre olarak alır.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image14.png" style="width:6.3in;height:1.36944in" />

Şekil 14

**Şekil 15** üzerinde de görüldüğü gibi **PgProductDal** sınıfı **EfEntityRepositoryBase** sınıfından ve **IProductDal** arabiriminde geçerlenmiştir. **PgProductDal** sınıfı **EfEntityRepositoryBase’den** türerken içerisine **Product** ve **NorthwindNPgSqlDbContext** sınıflarını parametre olarak alır.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image15.png" style="width:6.3in;height:1.24931in" />

Şekil 15

**Şekil 16** üzerinde de görüldüğü gibi **PgUserDal** sınıfı **EfEntityRepositoryBase** sınıfından ve **IUserDal** arabiriminde geçerlenmiştir. **PgUserDal** sınıfı **EfEntityRepositoryBase**’den türerken içerisine **User** ve **NorthwindNPgSqlDbContext** sınıflarını parametre olarak alır. Aynı zamanda bu sınıf **IUserDal** arabiriminde geçerlendiği için o arabirim üzerinde de kullanıcının yetki bilgisini liste olarak dönen **GetClaims** fonksiyonu bulunmaktadır ve bu fonksiyonun kodlanması **PgUserDal** sınıfı üzerinde gerçekleştirilmektedir. Bu metot hangi sınıf için gerekli ise o sınıfta kodlanma gerçekleştirilmiş olup diğer sınıfları etkilememektedir.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image16.png" style="width:6.3in;height:2.35069in" />

Şekil 16

### MIGRATIONS KLASÖRÜ

**CodeFirst** yaklaşımlı projelerde kullanılmak üzere Nesnelerin veritabanı üzerindeki yaratım aşamalarının yapıldığı yerdir. Context sınıfı üzerinden yönetilir. Bu projede otomatik olarak oluşturulmuştur ve komutları aşağıdaki gibi mevcuttur.

**EntiyFramework:**

**dotnet ef migrations add Initial --context NorthwindContext --project DataAccess --startup-project WebAPI**

**dotnet ef database update --context NorthwindContext --project DataAccess --startup-project WebAPI**

**NpgSql:**

**dotnet ef migrations add Initial --context NorthwindNPgSqlDBContext --project DataAccess --startup-project WebAPI**

**dotnet ef database update --context NorthwindNPgSqlDBContext --project DataAccess --startup-project WebAPI**

BUSINESS KATMANI
----------------

Bu katman içerisinde iş yüklerimizi kodlamaya başlarız. Bu katman **Data Access** katmanı tarafından projeye çekilmiş olan verileri alarak işleyecek ve/veya bilgileri veritabanı ortamında işlenmesini sağlayacak olan katmandır. Uygulamamızda **Data Access** katmanını direk olarak kullanmayız. Araya **Business** katmanını koyarak bizim yerimize **Business** katmanının yapmasını böylelikle hem katmanlar arasında geçişi ve bağımlılıkları azaltmayı hem de **SOLID** prensiplerinden **Single-Responsibility Principle** (Tek Sorumluluk Prensibi) uygunluğunu sağlarız. Kullanıcı ara yüzlerinden gelen veriler öncelikle **Business** katmanına gelir, bu katmanda işlenir ve **Data Access** katmanına aktarılır. Bu katmanda ayrıca verilere kimlerin erişim sağlayabileceğini, **Loglama**, **Cache** vb uygulamaları da burada belirtiriz. Örneğin IT ve Muhasebe bölümlerinin kullanacağı bir uygulama yazacağız. Kullanıcı gereksinimlerimizin bir kısmı şu şekilde olsun.

1.  IT bölümünde çalışanların veri tabanına ekleme işlemleri yapmasını istiyoruz ama muhasebe bölümünün sadece verileri çekmesini istiyoruz.

2.  Aynı zamanda bu verilerin bir kere çekildikten hafıza da tutulmasını muhasebe bölümüne hafızadan çok hızlı bir şekilde veri gösterilmesini istiyoruz.

3.  Yeni bir kayıt eklendiğinde tüm uygulama hafızasının ya da bir bölümünün yenilenmesini istiyoruz.

4.  Uygulama üzerinden yapılan tüm işlemlerin kayıt altına alınmasını istiyoruz.

5.  IT bölümünün yaptığı işlemlerin **Postgresql** veri tabanında kayıt altına alınmasını istiyoruz.

6.  Muhasebe bölümünün yaptığı işlemlerin Dosya ortamında kayıt altına alınmasını istiyoruz.

İşte yukarıda belirtilen gereksinimlerin uygulamaya dönüştürüldüğü kısım **Business** **Katmanı** yani iş kurallarının kodlandığı kısımdır.

### BUSINESS ASPECTS KLASÖRÜ

Bu klasörün içerisinde **Autofac** \[Bkz. 16\] klasörü vardır ve bu klasör adını kullanılan kütüphaneden almıştır. Bu sınıfta **Aspect Oriented Programming** yaklaşımı kullanılarak her iş kuralında ortak olarak gerçekleştirdiğimiz yetki(role) kontrolü yapılır.

**Aspect Oriented Programming (AOP)** bir programlama paradigmasıdır. **AOP** birbiriyle kesişen ilgilerin (**Cross Cutting Concerns**) ayrılması üzerinedir. Geliştirilen uygulamalarda veya yazılan modüllerde çoğu zaman ortak işleri yapan yapılar bulundurabiliriz. Bu işlemlerin tümü **Cross Cutting Concerns (CCC)** olarak adlandırılır ve **Exception** **Handling**, **Method Authorization**, **Logging**, **Caching** bunlardan bazılarıdır. **CCC**’ler her katman içerisinde kullanılabilirler ve bu işlemler ayrı bir katman da ele alınabildiği gibi bir kütüphane içerisine de taşınabilirler. **Şekil 17** üzerinde **CCC** kullanımı örnek olarak verilmiştir \[Bkz. 10\]

**Sennedjem Uygulama Çatısı** özellikle birbiriyle kesişen ilgiler (**Cross Cutting Concerns**) yani **Authorization, Caching, Exception Handling, Log, Performance, Transaction, Validation** kodlarını **AOP** (**Aspect Oriented Programming**) pratikleriyle iş kodlarının içine yazılmadan **Method Attribute**’leri şeklinde yazılarak kullanılmasına imkân veren bir yapıyı destekler.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image17.png" style="width:6.3in;height:3.31597in" />

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image18.jpeg" style="width:5.38056in;height:4.03542in" alt="crss2" />

Şekil 17

\*\***Şekil 18** üzerinde gösterilen **Business Aspects** içerisinde **Autofac** klasöründe bulunan ve **MethodInterception** sınıfından türeyen **SecuredOperation** sınıfına ait ekran görüntüsü verilmiştir. Bu sınıfta kullanıcının yetki alanları kontrol edilir ve kullanıcı yetkisi dışında işlem yapmaya çalıştığında kullanıcıya hata mesajı döndürülür.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image19.png" style="width:6.3in;height:3.21736in" />

Şekil 18

**\*\*Dipçe**: Dokümanın bu kısmıyla ilgili geliştirme süreci devam etmekte olup güncellenmesi revizyon takibine alınacaktır.

### CONSTANTS KLASÖRÜ

Yazılım geliştiriciler kullanıcıya bilgi vermek için kullanılan bazı metin ya da sayısal ifadeleri pek çok sınıf içerisinde tekrarlamak zorunda kalabilir. Bu tür metin bazlı uyarı ve/veya bildirim kullanımına “**magic string**” denir. İlgili kod parçacıkları içerisinde kullanılan **magic string**’ler tekrar kullanılabilirliği engellemekle kalmayıp ilgili ifade değiştiğinde ise bu ifade her nerede kullanıldı ise tek tek bulunup güncellenmesi gerekmektedir. Metin bazlı ifadeler takım bazlı geliştirme ortamlarında yazılım geliştiricilerin anadil kullanımına göre farklılık gösterebildiğinden uygulama geliştirme sürecinde tüm metin bazlı ifadeleri taramak zorunda kalınabilir. Böyle bir tarama ise gereksiz iş yükü ve zaman kaybı yaratır. Kodlama standartları doğrultusunda bu tarz değişkenler global ve statik olarak tanımlanmalıdır. \[Bkz. 9\]

**Şekil 19** üzerinde de görüldüğü gibi proje içerisinde kodlama standartlarına uyularak her sınıf içerisinde **magic string**/**number**’lar değişken olarak tekrarlanmak yerine bir sınıf haline getirilerek bu ifadelerin kullanımı kolaylaştırılmıştır.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image20.png" style="width:6.3in;height:3.00556in" />

Şekil 19

### DEPENDENCY RESOLVERS KLASÖRÜ

**DependencyResolvers** olarak adlandırılan klasör, bağımlılık çözücü anlamına gelmektedir ve **SOLID** prensibinin **Dependency Inversion** (Bağımlılıkların Tersine Çevrilmesi) prensibini gerçekleştirmek için yaratılmış olan **AutofacBusinessModule** isimli bir sınıfı **Autofac** klasöründe bulundurur.

**Dependency Inversion** prensibi “üst seviyeli katmanlar kesinlikle alt seviyelerdeki katmanlara bağlı olmamalı, alt sınıflarda yapılan değişiklikler üst sınıfları etkilememeli, bağımlılıklar sadece abstract(soyut) kavramlara olmalıdır.” şeklinde ifade edilebilir. Diğer bir deyişle varlıklar (Alt sınıflar ve Üst sınıflar) somut olmayan soyutlamalara bağlı olmalıdır. Üst seviye modülün düşük seviye modülüne bağlı olmamasını, ancak soyutlamalara bağlı olması gerektiğini belirtir. Alt sınıflarda yapılan değişiklikler üst sınıfları etkilememelidir. Daha kaba bir anlatım ile üst seviyedeki modül alt seviyedeki işin nasıl yürüdüğünü bilmemeli ve ilgilenmemelidir \[Bkz. 11\].

**DependencyResolvers** klasörünün altında **Autofac** klasörü yer alır ve bu klasör **Dependency Inversion** prensibini uygulayabilmek için hangi kütüphanenin kullanıldığının da bilgisini vermektedir.

**Autofac** .net dünyasında oldukça popüler bir DI Framework’üdür. **Autofac** klasörü altında yer alan **AutofacBusinessModule** sınıfı **Module** sınıfından türemektedir ve **Module** sınıfı içerisinde yer alan **Load** metodu **AutofacBusinessModule** sınıfı içerisinde **override** edilmiştir. Fonksiyon bir **ContainerBuilder** nesnesi olan **builder** ile içerisine **container** alır. Bu **container** nesnesi ile arabirimlerde kullanılacak nesneleri; nesnelere uygulanan metotlar, custom attribute’ları diğer bir adı ile aspects’leri ve bunlar (aspects’leri ve fonksiyonlar) çalışırken meydana gelen hataların listesini; kullanılan veritabanı ortamını sarmal bir yapı haline getirerek uygulamaya sunmaktadır. Aşağıdaki şekillerde sınıf içerisinde bulunan bazı kod satırlarının açıklamaları verilmiştir.

**Şekil 20** üzerinde gösterilen kod satırı ile kullanılan veritabanı belirtilmiştir. **InstancePerLifetimeScope()** iç içe yaşamlar için kullanılır ve “yaşam boyu kapsamı olan bir bileşenin iç içe yaşam boyu kapsamı başına en fazla tek bir örneği olacaktır” anlamına gelmektedir. Kısacası nesnelerin \*\***singleton** olarak yaratılmasını ve kullanılmasını garantilemek için **Autofac** tarafında verilmiş bir yardımcı metotdur. Böylelikle **Repository Pattern**’in uygulandığı katman olan **Core** katmanında **using** kullanımından ve **disposable pattern** geçerlemesinden çıkılmıştır.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image21.png" style="width:6.3in;height:0.33056in" />

Şekil 20

\*\***Dipçe:** Singleton ile oluşturulan nesneler tek bir örnek üzerinde kalır ve her istemci bu örneği kullanır.

**Şekil 21** üzerinde gösterilen kod satırı uygulama yaşam döngüsünde “**IProductDal** istenmişse **PgProductDal** nesnesi yarat” anlamına gelmektedir.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image22.png" style="width:5.34375in;height:0.26042in" />

Şekil 21

**Şekil 22** üzerinde gösterilen kod ile Assembly sınıfının **GetExecutingAssembly()** statik metodu ile o an çalışan programa ait assembly bilgisine ulaşılabilir ve “**assembly**” isimli değişkenine atılır.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image23.png" style="width:6.3in;height:0.26736in" />

Şekil 22

**Şekil 23** üzerinde gösterilen kod parçacığı ile bir seçici yaratılır. Bu seçici **Şekil 24** üzerinde gösterildiği gibi bir **AspectInterceptorSelector** nesnesidir. Bu nesne **IInterceptorSelector** arabiriminde geçerlenmiş ve içerisinde **IInterceptor** listesi dönen bir fonksiyon bulundurmaktadır. **IInterceptorSelector** yakalanan her metot için çalışır. Bu liste içerisinde **AutofacBusinessModule** sınıfta yaratılan nesneler için custom attribute’lar (aspects), fonksiyonlar ve bunlar çalışırken meydana gelen hatalar bir liste içerisinde öncelik sırasına (**Priority**) göre sıralanarak verilir. Gelen liste **Şekil 23** üzerindeki kod parçacığı ile register edilmektedir.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image24.png" style="width:6.3in;height:1.25069in" />

Şekil 23

**Şekil 24**’te görüldüğü üzere iş kuralları için özellikle bir **ExceptionLog** yazmaya ve/veya aspect olarak kullanmaya gerek kalmamaktadır **IInterceptorSelector** yakalanan her metot için tüm bilgilerini işler eğer bir exception durumuyla karşılaşırsa otomatik olarak bir dosyaya log atar.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image25.png" style="width:6.3in;height:1.44653in" />

Şekil 24

**Şekil 25** üzerinde de **DependencyResolvers** klasörünün altında bulunan **Autofac** klasörünün içinde yer alan ve **Module** sınıfından türeyen **AutofacBusinessModule** sınıfı gösterilmektedir. Bu sınıf tüm iş katmanıyla ilgili tüm soyutlamaları DI Framework’üne register edildiği sınıftır. Yani uygulama genelinde iş çözümlerine yönelik bir arabirim talep edildiğinde hangi somut sınıfın verileceği burada tanımlanır.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image26.png" style="width:6.3in;height:3.39653in" />

Şekil 25

### HANDLERS KLASÖRÜ

**Handlers** klasörü kullanıcıdan gelen verilerin işlenmesi ve tüm iş kurallarının **CQRS** yaklaşımı kullanılarak uygulandığı yerdir. Bunlar örnek uygulama içerisinde kullanılan sisteme giriş yapma, sisteme kayıt olma ve CRUD işlemleridir. Bu işlemler yapılırken **MediatR** \[Bkz. 17\] adlı bir kütüphane kullanılmaktadır.

**Handlers** klasörü altında **Authorizations**, **Categories** ve **Products** olmak üzere üç örnek klasör daha yer almaktadır. Her bir klasör **Commands** ve **Queries** isimli iki klasör barındırmaktadır. Bu klasör ayrımı “bir metot objenin durumunu değiştirmelidir ya da geriye bir sonuç dönmelidir” ilkesine göre yapılmıştır. Bu ilkenin adı CQS (**Command – Query Seperation**)’dır.

CQS ilkesi bize metotların ne yapıp ne yapmadığını anlamamız konusunda yardımcı olur. Bu ilkeye göre “metodun bir dönüş değeri varsa nesnenin durumunu değiştirmiyor, metodun dönüş değeri yoksa (void) nesnenin durumunu değiştiriyor” açıklamasıyla anlatır. Böylelikle CQS, nesneleri daha kolay ele alabilmemizi ve kodumuzun daha okunabilir, yapılandırılabilir, test edilebilir ve tekrar kullanılabilir olmasını sağlar.

Bu ilke kullanılarak uygulama çatısı yapısında bulunan **Commands** klasöründe yer alan metotlar objenin veya sistemin durumunu değiştirirken, **Queries** klasöründe yer alan metotlar ise sadece sonucu geriye döner herhangi bir objenin veya sistemin durumunu değiştirmez.

#### AUTHORIZATIONS KLASÖRÜ

**User** ile ilgili olan kayıt ve giriş işlemlerinin yapıldığı klasördür.

##### COMMANDS KLASÖRÜ

**Authorizations** klasörü içerisinde bulunan **Commands** klasörü **user**’ın sisteme kayıt olmasını sağlamaktadır ve içerisinde **RegisterAuth** klasörü bulunmaktadır.

###### REGISTER AUTH KLASÖRÜ

**RegisterAuth** klasörü içerisinde **RegisterUser** sınıfı bulunmaktadır, bu sınıf içerisinde de **Command** sınıfı bulunmaktadır ve **Command** sınıfı içerisine generic bir arabirim parametresi alan **IRequest** arabiriminde geçerleme yapılmaktadır. **IRequest** arabirimi **mediatR** kütüphanesine aittir ve **TResponse** türünde bir sonuç (**result**) döndürür. Ayrıca **Command** sınıfı içerisinde **RegisterUserCommandHandler** isimli bir sınıf daha yer alır. Bu sınıf içerisine **request** ve **response** değeri olmak üzere iki parametre alan **IRequestHandler** arabiriminde geçerlenir ve bu arabirim de **mediatR** kütüphanesine aittir. **IRequestHandler** arabirimi request değeri olarak **IRequest** arabiriminden geçerleyen bir parametre alırken response değeri olarak **TResponse** türünde parametre alır ve response olarak **TResponse** türünde bir sonuç döner.

<span id="aspectler" class="anchor"></span>**Şekil 26** üzerinde gösterilen fonksiyon üzerinde bulunan ve “\[ \]” işaretin arasında yer alan yani **attribute** olarak kullanılan ifadeler ise bizim **aspect** yapılarımızı temsil eder. **Aspect** yapılar kod olarak tekrar edilmemesi için **attribute** olarak kullanılmıştır. Örneğin **Şekil 26** üzerinde gösterilen **aspect** ifadeleri cache silme ve log işlemlerini yapmak için kullanılmıştır. **CacheRemoveAspect** içerisine metinsel bir desen alabildiği için istenir tüm **Get** metotlarına ait **Cache** bilgisini istenirse özel bir sınıfın **Cache** bilgisinin silinmesi sağlayabilir. Örneğin **\[CacheRemoveAspect(“Product.Get”)\]** gibi kullanımı da mümkün kılar.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image27.png" style="width:6.3in;height:0.49653in" />

Şekil 26

**Şekil 27** üzerinde gösterilen fonksiyonda şu adımlar uygulanır:

-   **Request**’ten gelen ve kaydedilmek istenen **User** nesnesinin **Email** bilgisinin daha önce veri tabanında kayıtlı olan herhangi bir **User** ve **Email** bilgisi ile aynı olup olmadığına bakılır ve sonuç bir değişkene atanır.

-   Değişken **null** değerinde değil ise kullanıcıya hata mesajı olarak “**Oluşturmaya çalıştığınız nesne zaten var**” ifadesi döndürülür.

-   Değişken **null** değerinde ise request’ten gelen **password** bilgisi **HashingHelper** sınıfında bulunan **CreatePasswordHash** fonksiyonu yardımı ile hash’lenir ve yeni bir **User** nesnesi yaratılır.

-   Yaratılan **User** nesnesinin **Email**, **Firstname** ve **Lastname** alanlarına request’ten gelen **Email**, **Firstname** ve **Lastname** değerleri sırası ile atanır.

-   Yaratılan **User** nesnesinin **PasswordHash** ve **PasswordSalt** alanlarına ise **HashingHelper** sınıfında bulunan **CreatePasswordHash** fonksiyonun dönüş değerleri olan **passwordHash** ve **passwordSalt** değerleri sırası ile atanır.

-   Yaratılan **User** nesnesi, veri tabanında bulunan **User** tablosunun altına benzersiz (**unique**) bir **Id** bilgisi ile eklenir ve böylece sisteme kaydı yapılmış olur.

-   Son olarak da kullanıcıya “**Başarıyla Eklendi**” mesajı döndürülür.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image28.png" style="width:6.3in;height:3.39514in" />

Şekil 27

**Şekil 28** ve **Şekil 29** üzerinde ise **RegisterUser** sınıfı gösterilmektedir.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image29.png" style="width:6.3in;height:3.81389in" />

Şekil 28

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image30.png" style="width:6.3in;height:3.44097in" />

Şekil 29

##### QUERIES KLASÖRÜ

**Authorizations** klasörü içerisinde bulunan **Queries** klasörü **kullanıcının** sisteme giriş yapmasını sağlamaktadır ve içerisinde **LoginUser** klasörü bulunmaktadır.

###### LOGIN USER KLASÖRÜ

**LoginUser** klasörü içerisinde **LoginUserQuery** sınıfı bulunmaktadır ve içerisine generic bir arabirim parametresi alan **IRequest** arabiriminde geçerleme yapılmaktadır. **IRequest** arabirimi **mediatR** kütüphanesine ait bir arabirimdir ve **TResponse** türünde bir result döndürür. **TResponse** değeri generic bir sınıf parametresi alan **IDataResult** arabirimi türünden parametre olarak verilen nesne türünden dönüş yapmaktadır. Kod içerisinde **AccessToken** bilgisi üzerinden sisteme giriş yapılacağı için **IDataResult** arabirimi parametre olarak **AccessToken** nesnesini almaktadır. Bunun sonucu olarak da **AccessToken** nesnesi dönmektedir. Ayrıca **LoginUserQuery** sınıfı içerisinde **LoginUserQueryHandler** isimli bir sınıf daha yer alır. Bu sınıf içerisine request ve response değeri olmak üzere iki parametre alan **IRequestHandler** arabiriminde türer ve bu arabirim de **mediatR** kütüphanesine ait bir arabirimdir. **IRequestHandler** arabirimi request değeri olarak **IRequest** arabiriminde türeyen bir parametre alırken response değeri olarak **TResponse** türünde parametre alır ve response olarak **TResponse** türünde bir result döner. Fakat yukarıdaki sınıf içerisine **TRequest** olarak verilen **IDataResult&lt;AccessToken&gt;** parametresinden response değeri olarak **AccessToken** nesnesi döner.

**Şekil 30** üzerinde gösterilen aspect ifadesi loglama işlemini yapmaktadır \[Bkz. [aspectler]\].

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image31.png" style="width:6.3in;height:0.31042in" />

Şekil 30

**Şekil 31** üzerinde gösterilen fonksiyonda şu adımlar uygulanır:

-   **Request**’ten gelen **Email** bilgisinin daha önce veri tabanında kayıtlı olan herhangi bir user email bilgisi ile aynı olup olmadığına bakılır ve sonuç bir user nesnesi olan user isimli bir değişkene atanır.

-   Değişken null değerinde ise kullanıcıya hata mesajı olarak “**Kimlik Bilgileri Doğrulanamadı.**” ifadesi döndürülür.

-   Değişken null değerinde değil ise requestten gelen password bilgisi ve yaratılan user değişkeninde yer alan **PasswordSalt** ve **PasswordHash** alanları kullanılarak **HashingHelper** sınıfında bulunan **VerifyPasswordHash** fonksiyonu yardımı ile kullanıcı doğrulaması yapılır ve **VerifyPasswordHash** fonksiyonu **boolean** bir değer döndürür.

-   Return değeri olan **boolean** değer eğer false ise if bloğu içerisinde değili alındığında true değerine gelir ve kullanıcıya “**Kimlik Bilgileri Doğrulanamadı, Kullanıcı adı ve/veya parola hatalı.**” mesajı döndürülür.

-   Return değeri olan boolean değer eğer true ise if bloğuna girmez ve yaratılan değişkene ait yetki bilgileri liste türünde olan claims adlı bir değişkene atanır.

-   Sonrasında user değişkeni **claims** değişkeni kullanılarak claims değişkeni içerisinde yer alan yetkiye göre bir **access token** yaratılır

-   Son olarak da kullanıcıya “**Sisteme giriş başarılı**.” mesajı döndürülür.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image32.png" style="width:6.3in;height:2.04792in" />

Şekil 31

**Şekil 32** ve **Şekil 33** üzerinde ise **LoginUserQuery** sınıfı gösterilmektedir

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image33.png" style="width:6.3in;height:2.62778in" />

Şekil 32

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image34.png" style="width:6.3in;height:2.22708in" />

Şekil 33

#### CATEGORIES KLASÖRÜ

**Category** nesnesi ile ilgili iş kurallarının ve CRUD işlemlerin yapıldığı klasördür.

##### COMMANDS KLASÖRÜ

**Categories** klasörü içerisinde bulunan **Commands** klasörü içerisinde **CreateCategory**, **UpdateCategory** ve **DeleteCategory** olmak üzere üç örnek klasör bulunmaktadır. **CreateCategory** klasörü içerisinde category yaratma işlemi, **UpdateCategory** klasörü içerisinde category güncelleme işlemi ve **DeleteCategory** klasörü içerisinde de category silme işlemi yapılır.

###### CREATE CATEGORY KLASÖRÜ

**CreateCategory** klasörü içerisinde **CreateCategoryCommand** sınıfı bulunmaktadır ve içerisine generic bir arabirim parametresi alan **IRequest** arabiriminde geçerleme yapılmaktadır. **IRequest** arabirimi **mediatR** kütüphanesine ait bir arabirimdir ve **TResponse** türünde bir result döndürür. Ayrıca **CreateCategoryCommand** sınıfı içerisinde **CreateCategoryCommandHandler** isimli bir sınıf daha yer alır. Bu sınıf içerisine request ve response değeri olmak üzere iki parametre alan **IRequestHandler** arabiriminde türer ve bu arabirim de **mediatR** kütüphanesine ait bir arabirimdir. **IRequestHandler** arabirimi request değeri olarak **IRequest** arabiriminde türeyen bir parametre alırken response değeri olarak **TResponse** türünde parametre alır ve response olarak **TResponse** türünde bir result döner.

**Şekil 34**. üzerinde gösterilen aspect ifadeleri cache silme, loglama ve validation rule (doğrulama kuralları) \[Bkz. 2.3.5\] kontrol işlemlerini yapmaktadırlar \[Bkz. [aspectler]\].

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image35.png" style="width:6.3in;height:0.85486in" />

Şekil 34

**Şekil 35** üzerinde gösterilen fonksiyonda şu adımlar uygulanır:

-   Request’ten gelen ve yaratılmak istenen **Category** nesnesinin **CategoryName** bilgisinin daha önce veri tabanında kayıtlı olan herhangi bir kategorinin isim bilgisi ile aynı olup olmadığına bakılır ve sonuç bir değişkene atanır.

-   Değişken **null** değerinde değil ise kullanıcıya hata mesajı olarak “**Oluşturmaya çalıştığınız nesne zaten var**” ifadesi döndürülür.

-   Değişken **null** değerinde ise yeni bir **Category** nesnesi yaratılır.

-   Yaratılan **Category** nesnesinin **CategoryName** alanına request’den gelen **CategoryName** değeri atanır.

-   Yaratılan **Category** nesnesi, veri tabanında bulunan **Category** tablosunun altına unique bir Id bilgisi ile eklenir ve böylece yeni bir **Category** yaratılmış olur.

-   Son olarak da kullanıcıya “**Başarıyla eklendi**” mesajı döndürülür.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image36.png" style="width:6.3in;height:1.87569in" />

Şekil 35

**Şekil 36** üzerinde ise **CreateCategoryCommand** sınıfı gösterilmektedir.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image37.png" style="width:6.3in;height:4.17292in" />

Şekil 36

###### UPDATE CATEGORY KLASÖRÜ

**UpdateCategory** klasörü içerisinde **UpdateCategoryCommand** sınıfı bulunmaktadır ve içerisine generic bir arabirim parametresi alan **IRequest** arabiriminde geçerleme yapılmaktadır. **IRequest** arabirimi **mediatR** kütüphanesine ait bir arabirimdir ve **TResponse** türünde bir sonuç döndürür. Ayrıca **UpdateCategoryCommand** sınıfı içerisinde **UpdateCategoryCommandHandler** isimli bir sınıf daha yer alır. Bu sınıf içerisine request ve response değeri olmak üzere iki parametre alan **IRequestHandler** arabiriminde geçerlenir ve bu arabirim de mediatR kütüphanesine ait bir arabirimdir. **IRequestHandler** arabirimi request değeri olarak **IRequest** arabiriminde geçerleyen bir parametre alırken response değeri olarak **TResponse** türünde parametre alır ve response olarak **TResponse** türünde bir sonuç döner.

Şekil 37 üzerinde gösterilen aspect ifadeleri cache silme ve loglama işlemlerini yapmaktadırlar \[Bkz. [aspectler]\].

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image38.png" style="width:6.3in;height:0.48889in" />

Şekil 37

**Şekil 38** üzerinde gösterilen fonksiyonda şu adımlar uygulanır:

-   Request’ten gelen ve güncellenmek istenen **Category** nesnesinin **CategoryName** bilgisinin daha önce veri tabanında kayıtlı olan herhangi bir kategorinin isim bilgisi ile aynı olup olmadığına bakılır ve sonuç bir değişkene atanır.

-   Değişken **null** değerinde değil ise kullanıcıya hata mesajı olarak “**Oluşturmaya çalıştığınız nesne zaten var**” ifadesi döndürülür.

-   Değişken **null** değerinde ise yeni bir kategori yaratılır.

-   Yaratılan **Category** nesnesinin **CategoryName** ve **CategoryId** alanlarına sırası ile request’den gelen **CategoryName** ve **CategoryId** değerleri atanır.

-   Yaratılan **Category**, veri tabanında bulunan **Categories** tablosunda yer alan ve **Id** bilgisi üzerinden eşleştirilen **Category** nesnesi ile değiştirilir.

-   Son olarak da kullanıcıya “**Başarıyla güncellendi**” mesajı döndürülür.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image39.png" style="width:6.3in;height:2.09792in" />

Şekil 38

**Şekil 39** üzerinde ise **UpdateCategoryCommand** sınıfı gösterilmektedir.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image40.png" style="width:6.3in;height:4.40972in" />

Şekil 39

###### DELETE CATEGORY KLASÖRÜ

**DeleteCategory** klasörü içerisinde **DeleteCategoryCommand** sınıfı bulunmaktadır ve içerisine generic bir arabirim parametresi alan **IRequest** arabiriminde geçerleme yapılmaktadır. **IRequest** arabirimi **mediatR** kütüphanesine ait bir arabirimdir ve **TResponse** türünde bir sonuç döndürür. Ayrıca **DeleteCategoryCommand** sınıfı içerisinde **DeleteCategoryCommandHandler** isimli bir sınıf daha yer alır. Bu sınıf içerisine request ve response değeri olmak üzere iki parametre alan **IRequestHandler** arabiriminde türer ve bu arabirim de **mediatR** kütüphanesine ait bir arabirimdir. **IRequestHandler** arabirimi request değeri olarak **IRequest** arabiriminde türeyen bir parametre alırken response değeri olarak **TResponse** türünde parametre alır ve response olarak **TResponse** türünde bir sonuç döner.

**Şekil 40** üzerinde gösterilen aspect ifadeleri cache silme ve loglama işlemlerini yapmaktadırlar \[Bkz. [aspectler]\].

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image41.png" style="width:6.3in;height:0.45208in" />

Şekil 40

**Şekil 41** üzerinde gösterilen fonksiyonda şu adımlar uygulanır:

-   **Request**’ten gelen ve silinmek istenen **Category** nesnesinin **CategoryId** bilgisi ile daha önce veri tabanında kayıtlı olan ve **CategoryId’leri** aynı olan **Category** nesnesi eşleştirilir ve bir değişkene atanır.

-   Değişken bir **Category** nesnesidir ve bu yüzden **Category** nesnesi yaratmaya gerek duyulmadan bu değişkene karşılık gelen **Category** nesnesi veritabanı üzerinden silinir.

-   Son olarak da kullanıcıya “**Başarıyla Silindi**” mesajı döndürülür.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image42.png" style="width:6.3in;height:0.82292in" />

Şekil 41

**Şekil 42** üzerinde ise **DeleteCategoryCommand** sınıfı gösterilmektedir.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image43.png" style="width:6.3in;height:3.41736in" />

Şekil 42

##### QUERIES KLASÖRÜ

**Categories** klasörü içerisinde bulunan **Queries** klasörü içerisinde **GetCategories** klasörü bulunmaktadır ve bu klasör veri tabanından okuma işlemini yapmaktadır.

###### GET CATEGORIES KLASÖRÜ

**GetCategories** klasörü içerisinde **GetCategoriesQuery** sınıfı bulunmaktadır ve içerisine generic bir arabirim parametresi alan **IRequest** arabiriminde geçerleme yapılmaktadır. **IRequest** arabirimi **mediatR** kütüphanesine ait bir arabirimdir ve **TResponse** türünde bir sonuç döndürür. **GetCategoriesQuery** sınıfında category listesi döneceği için **IRequest** içerisine **IDataResult** arabirim parametresini almıştır. **IDataResult** arabirimi listelerin üst sınıfı olan **IEnumerable** arabirimini içerisine parametre olarak almıştır ve **IEnumerable** arabirimine parametre olarak verilen **Category** sınıfı sayesinde **IReguest** arabirimi dönüş tipini **TRequest** türünde **Category** listesi olarak yapmaktadır. Ayrıca **GetCategoriesQuery** sınıf içerisinde **GetCategoriesQueryHandler** isimli bir sınıf daha yer alır. Bu sınıf içerisine request ve response değeri olmak üzere iki parametre alan **IRequestHandler** arabiriminde geçerlenir ve bu arabirim de **mediatR** kütüphanesine ait bir arabirimdir. **IRequestHandler** arabirimi request değeri olarak **IRequest** arabiriminde türeyen bir parametre alırken response değeri olarak **TResponse** türünde parametre alır ve response olarak **TResponse** türünde bir sonuç döner. Result değeri **GetCategoriesQuery** sınıfından dönüş yapan **Category** listesidir.

**Şekil 43** üzerinde gösterilen aspect ifadeleri cache’leme ve performans ölme işlemlerini yapmaktadırlar \[Bkz. [aspectler]\].

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image44.png" style="width:6.3in;height:0.53472in" />

Şekil 43

**Şekil 44** üzerinde gösterilen fonksiyon **category** listesini döndürür.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image45.png" style="width:6.3in;height:0.54306in" />

Şekil 44

**Şekil 45** üzerinde ise **GetCategoriesQuery** sınıfı gösterilmektedir.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image46.png" style="width:6.3in;height:2.70556in" />

Şekil 45

#### PRODUCTS KLASÖRÜ

**Product** nesnesi ile ilgili iş kurallarının ve CRUD işlemlerin yapıldığı klasördür.

##### COMMANDS KLASÖRÜ

**Products** klasörü içerisinde bulunan **Commands** klasörü içerisinde **CreateProduct**, **UpdateProduct** ve **DeleteProduct** olmak üzere üç klasör bulunmaktadır. **CreateProduct** klasörü içerisinde **Product** yaratma işlemi, **UpdateProduct** klasörü içerisinde **Product** güncelleme işlemi ve **DeleteProduct** klasörü içerisinde de **Product** silme işlemi yapılır.

###### CREATE PRODUCT KLASÖRÜ

**CreateCategory** klasörü içerisinde **CreateProductCommand** sınıfı bulunmaktadır ve içerisine generic bir arabirim parametresi alan **IRequest** arabiriminde geçerleme yapılmaktadır. **IRequest** arabirimi **mediatR** kütüphanesine ait bir arabirimdir ve **TResponse** türünde bir sonuç döndürür. Ayrıca **CreateProductCommand** sınıfı içerisinde **CreateProductCommandHandler** isimli bir sınıf daha yer alır. Bu sınıf içerisine request ve response değeri olmak üzere iki parametre alan **IRequestHandler** arabiriminde geçerlenir ve bu arabirim de **mediatR** kütüphanesine ait bir arabirimdir. **IRequestHandler** arabirimi request değeri olarak **IRequest** arabiriminde türeyen bir parametre alırken response değeri olarak **TResponse** türünde parametre alır ve response olarak **TResponse** türünde bir result döner.

**Şekil 46**. üzerinde gösterilen aspect ifadeleri cache silme, loglama ve validation rule (doğrulama kuralları) \[Bkz. 2.3.5\] kontrol işlemlerini yapmaktadırlar \[Bkz. [aspectler]\].

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image47.png" style="width:6.3in;height:0.63333in" />

Şekil 46

**Şekil 47** üzerinde gösterilen fonksiyonda şu adımlar uygulanır:

-   **Request**’ten gelen ve yaratılmak istenen **Product** nesnesinin **ProductName** bilgisinin daha önce veri tabanında kayıtlı olan herhangi bir ürünün isim bilgisi ile aynı olup olmadığına bakılır ve sonuç bir değişkene atanır.

-   Değişken **null** değerinde değil ise kullanıcıya hata mesajı olarak “**oluşturmaya çalıştığınız nesne zaten var**” ifadesi döndürülür.

-   Değişken **null** değerinde ise yeni bir **Product** nesnesi yaratılır.

-   Yaratılan **Product** nesnesinin **CategoryId**, **ProductName**, **QuantityPerUnit**, **UnitPrice**, **UnitsInStock** alanlarına request’den gelen **CategoryId**, **ProductName**, **QuantityPerUnit**, **UnitPrice**, **UnitsInStock** değerleri sırası ile atanır.

-   Yaratılan **Product** nesnesi, veri tabanında bulunan **Products** tablosunun altına eşsiz bir **Id** bilgisi ile eklenir ve böylece yeni bir **Product** yaratılmış olur.

-   Son olarak da kullanıcıya “**Ürün başarıyla eklendi**” mesajı döndürülür.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image48.png" style="width:6.3in;height:2.41042in" />

Şekil 47

**Şekil 48** ve **Şekil 49** üzerinde ise **CreateProductCommand** sınıfı gösterilmektedir.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image49.png" style="width:6.3in;height:3.69861in" />

Şekil 48

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image50.png" style="width:6.3in;height:2.52083in" />

Şekil 49

###### UPDATE PRODUCT KLASÖRÜ

**UpdateProduct** klasörü içerisinde **UpdateProductCommand** sınıfı bulunmaktadır ve içerisine generic bir arabirim parametresi alan **IRequest** arabiriminde geçerlenir. **IRequest** arabirimi **mediatR** kütüphanesine ait bir arabirimdir ve **TResponse** türünde bir sonuç döndürür. Ayrıca **UpdateProductCommand** sınıfı içerisinde **UpdateProductCommandHandler** isimli bir sınıf daha yer alır. Bu sınıf içerisine request ve response değeri olmak üzere iki parametre alan **IRequestHandler** arabiriminde türer ve bu arabirim de **mediatR** kütüphanesine ait bir arabirimdir. **IRequestHandler** arabirimi request değeri olarak **IRequest** arabiriminde geçerleyen bir parametre alırken response değeri olarak **TResponse** türünde parametre alır ve response olarak **TResponse** türünde bir result döner.

**Şekil 50** üzerinde gösterilen aspect ifadesi cache silme işlemini yapmaktadırlar \[Bkz. [aspectler]\].

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image51.png" style="width:6.3in;height:0.45556in" />

Şekil 50

**Şekil 51** üzerinde gösterilen fonksiyonda şu adımlar uygulanır:

-   **Request**’ten gelen ve güncellenmek istenen **Product** nesnesinin **ProductName** bilgisinin daha önce veri tabanında kayıtlı olan herhangi bir ürünün isim bilgisi ile aynı olup olmadığına bakılır ve sonuç bir değişkene atanır.

-   Değişken **null** değerinde değil ise kullanıcıya hata mesajı olarak “**oluşturmaya çalıştığınız nesne zaten var**” ifadesi döndürülür.

-   Değişken **null** değerinde ise yeni bir **Product** yaratılır.

-   Yaratılan **Product** nesnesinin **CategoryId**, **ProductName**, **QuantityPerUnit**, **UnitPrice**, **UnitsInStock** alanlarına request’den gelen **CategoryId**, **ProductName**, **QuantityPerUnit**, **UnitPrice**, **UnitsInStock** değerleri sırası ile atanır.

-   Yaratılan **Product**, veri tabanında bulunan **Product** tablosunda yer alan ve **Id** bilgisi üzerinden eşleştirilen **Product** nesnesi ile değiştirilir.

-   Son olarak da kullanıcıya “**Ürün başarıyla güncellendi**” mesajı döndürülür.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image52.png" style="width:6.3in;height:2.60208in" />

Şekil 51

**Şekil 52** ve **Şekil 53** üzerinde ise **UpdateProductCommand** sınıfı gösterilmektedir.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image53.png" style="width:6.3in;height:3.25069in" />

Şekil 52

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image54.png" style="width:6.3in;height:2.64653in" />

Şekil 53

###### DELETE PRODUCT KLASÖRÜ

**DeleteProduct** klasörü içerisinde **DeleteProductCommand** sınıfı bulunmaktadır ve içerisine generic bir arabirim parametresi alan **IRequest** arabiriminde geçerlenir. **IRequest** arabirimi **mediatR** kütüphanesine ait bir arabirimdir ve **TResponse** türünde bir sonuç döndürür. Ayrıca **DeleteProductCommand** sınıfı içerisinde **DeleteProductCommandHandler** isimli bir sınıf daha yer alır. Bu sınıf içerisine request ve response değeri olmak üzere iki parametre alan **IRequestHandler** arabiriminde geçerlenir ve bu arabirim de **mediatR** kütüphanesine ait bir arabirimdir. **IRequestHandler** arabirimi request değeri olarak **IRequest** arabiriminde türeyen bir parametre alırken response değeri olarak **TResponse** türünde parametre alır ve response olarak **TResponse** türünde bir sonuç döner.

**Şekil 54** üzerinde gösterilen aspect ifadeleri cache silme ve loglama işlemlerini yapmaktadırlar \[Bkz. [aspectler]\].

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image55.png" style="width:6.3in;height:0.54653in" />

Şekil 54

**Şekil 55** üzerinde gösterilen fonksiyonda şu adımlar uygulanır:

-   **Request**’ten gelen ve silinmek istenen **Product** nesnesinin **ProductId** bilgisi ile daha önce veri tabanında kayıtlı olan ve **ProductId**’leri aynı olan **Product** nesnesi eşleştirilir ve bir değişkene atanır.

-   Değişken bir **Product** nesnesidir ve bu yüzden **Product** nesnesi yaratmaya gerek duyulmadan bu değişkene karşılık gelen **Product** nesnesi veritabanı üzerinden silinir.

-   Son olarak da kullanıcıya “**Ürün başarıyla silindi**” mesajı döndürülür.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image56.png" style="width:6.3in;height:0.97153in" />

Şekil 55

**Şekil 56** üzerinde ise **DeleteProductCommand** sınıfı gösterilmektedir.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image57.png" style="width:6.3in;height:3.57986in" />

Şekil 56

##### QUERIES KLASÖRÜ

**Products** klasörü içerisinde bulunan **Queries** klasörü içerisinde **GetProduct**, **GetProductByCategoryId** ve **GetProducts** olmak üzere üç klasör bulunmaktadır ve bu klasörler farklı okuma işlemlerini yapmaktadır. **GetProduct** klasörü içerisinde tek bir ürün için okuma işlemini yapılırken, **GetProducts** klasörü içerisinde birden fazla ürün için okuma işlemi yapılır. **GetProductByCategoryId** klasörü içerisinde ise **CategoryId** bilgisine göre ürünlerin okuma ve listeleme işlemi yapılmaktadır.

###### GET PRODUCT KLASÖRÜ

**GetProduct** klasörü içerisinde **GetProductQuery** sınıfı bulunmaktadır ve içerisine generic bir arabirim parametresi alan **IRequest** arabiriminde geçerlenir. **IRequest** arabirimi **mediatR** kütüphanesine ait bir arabirimdir ve **TResponse** türünde bir sonuç döndürür. **TResponse** değeri generic bir sınıf parametresi alan **IDataResult** arabirimi türünden parametre olarak verilen nesne türünden dönüş yapmaktadır. Kod içerisinde **Product** nesnesi okunacağı için **IDataResult** arabirimi parametre olarak **Product** nesnesini almaktadır. Bunun sonucu olarak da **Product** nesnesi dönmektedir. Ayrıca **GetProductQuery** sınıfı içerisinde **GetProductQueryHandler** isimli bir sınıf daha yer alır. Bu sınıf içerisine request ve response değeri olmak üzere iki parametre alan **IRequestHandler** arabiriminde geçerlenir ve bu arabirim de **mediatR** kütüphanesine ait bir arabirimdir. **IRequestHandler** arabirimi request değeri olarak **IRequest** arabiriminde türeyen bir parametre alırken response değeri olarak **TResponse** türünde parametre alır ve response olarak **TResponse** türünde bir sonuç döner. Fakat yukarıdaki sınıf içerisine **TRequest** olarak verilen **IDataResult&lt;Product&gt;** parametresinden response değeri olarak **Product** nesnesi döner.

**Şekil 57** üzerinde gösterilen fonksiyonda şu adımlar uygulanır:

-   **Request**’ten gelen ve okunmak istenen **Product** nesnesinin **ProductId** bilgisinin daha önce veri tabanında kayıtlı olan herhangi bir kategorinin **Id** bilgisi ile aynı olup olmadığına bakılarak nesne bulunur ve sonuç bir değişkene atanır.

-   Değişken bir **Product** nesnesidir ve sonuç olarak ekranda istenen ürün bilgisi döndürülür.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image58.png" style="width:6.3in;height:0.83889in" />

Şekil 57

**Şekil 58** üzerinde ise **GetProductQuery** sınıfı gösterilmektedir.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image59.png" style="width:6.3in;height:3.15833in" />

Şekil 58

###### GET PRODUCT BY CATEGORY ID KLASÖRÜ

**GetProductByCategoryId** klasörü içerisinde **GetProductByCategoryIdQuery** sınıfı bulunmaktadır ve içerisine generic bir arabirim parametresi alan **IRequest** arabiriminde geçerlenir. **IRequest** arabirimi **mediatR** kütüphanesine ait bir arabirimdir ve **TResponse** türünde bir sonuç döndürür. **GetProductByCategoryIdQuery** sınıfında aynı kategori içerisinde bulunan ürünler (ürün listesi) döneceği için **IRequest** içerisine **IDataResult** arabirim parametresini almıştır. **IDataResult** arabirimi listelerin üst sınıfı olan **IEnumerable** arabirimini içerisine parametre olarak almıştır ve **IEnumerable** arabirimine parametre olarak verilen **Product** sınıfı sayesinde **IReguest** arabirimi dönüş tipini **TRequest** türünde **Product** listesi olarak yapmaktadır. Ayrıca **GetProductByCategoryIdQuery** sınıfı içerisinde **GetProductByCategoryIdQueryHandler** isimli bir sınıf daha yer alır. Bu sınıf içerisine request ve response değeri olmak üzere iki parametre alan **IRequestHandler** arabiriminde geçerlenir ve bu arabirim de **mediatR** kütüphanesine ait bir arabirimdir. **IRequestHandler** arabirimi request değeri olarak **IRequest** arabiriminde geçerleyen bir parametre alırken response değeri olarak **TResponse** türünde parametre alır ve response olarak **TResponse** türünde bir sonuç döner. Geriye dönüş değeri **GetPoductByCategoryIdQuery** sınıfından dönüş yapan aynı kategori içerisinde yer alan ürün listesidir.

**Şekil 59** üzerinde gösterilen aspect ifadesi loglama işlemini yapmaktadır \[Bkz. [aspectler]\].

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image60.png" style="width:6.3in;height:0.35625in" />

Şekil 59

**Şekil 60** üzerinde gösterilen fonksiyonda şu adımlar uygulanır:

-   Request’ten gelen **Category** nesnesinin **CategoryId** bilgisi ile daha önce veri tabanında kayıtlı olan ürünlerin **CategoryId** bilgisi eşleştirilir ve bu eşleşen ürünler bir değişkenine atanır.

<!-- -->

-   Değişken bir **Product** listesi’dir ve sonuç olarak ekrana aynı **Category** içerisinde yer alan ürünler listesi döndürülür.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image61.png" style="width:6.3in;height:0.67361in" />

Şekil 60

**Şekil 61** üzerinde ise **GetProductByCategoryIdQuery** sınıfı gösterilmektedir.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image62.png" style="width:6.3in;height:2.99514in" />

Şekil 61

###### GET PRODUCTS KLASÖRÜ

**GetProducts** klasörü içerisinde **GetProductsQuery** sınıfı bulunmaktadır ve içerisine generic bir arabirim parametresi alan **IRequest** arabiriminde geçerlenir. **IRequest** arabirimi **mediatR** kütüphanesine ait bir arabirimdir ve **TResponse** türünde bir sonuç döndürür. **GetProductsQuery** sınıfında ürün listesi döneceği için **IRequest** içerisine **IDataResult** arabirim parametresini almıştır. **IDataResult** arabirimi listelerin üst sınıfı olan **IEnumerable** arabirimini içerisine parametre olarak almıştır ve **IEnumerable** arabirimine parametre olarak verilen **Product** sınıfı sayesinde **IRequest** arabirimi dönüş tipini **TRequest** türünde ürün listesi olarak yapmaktadır. Ayrıca **GetProductsQuery** sınıf içerisinde **GetProductsQueryHandler** isimli bir sınıf daha yer alır. Bu sınıf içerisine request ve response değeri olmak üzere iki parametre alan **IRequestHandler** arabiriminde türer ve bu arabirim de **mediatR** kütüphanesine ait bir arabirimdir. **IRequestHandler** arabirimi request değeri olarak IRequest arabiriminde geçerleyen bir parametre alırken response değeri olarak **TResponse** türünde parametre alır ve response olarak **TResponse** türünde bir result döner. Geri dönüş değeri **GetPoductsQuery** sınıfından dönüş yapan ürün listesidir.

**Şekil 62** üzerinde gösterilen aspect ifadeleri cache’leme ve loglama işlemlerini yapmaktadırlar \[Bkz. [aspectler]\].

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image63.png" style="width:6.3in;height:0.50417in" />

Şekil 62

**Şekil 63** üzerinde gösterilen fonksiyon product listesini döndürür.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image64.png" style="width:6.3in;height:0.58194in" />

Şekil 63

**Şekil 64** üzerinde ise **GetProductsQuery** sınıfı gösterilmektedir

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image65.png" style="width:6.3in;height:2.79375in" />

Şekil 64

### VALIDATIONRULES KLASÖRÜ

Uygulama çatısı içerisinde yer alan “**ValidationRules**” klasörü altında doğrulama kuralları yer alır. Doğrulama kuralları, kullanıcının bir kayda girdiği verilerin, kullanıcının kaydı kaydetmeden önce belirttiğimiz standartları karşıladığını doğrulama işlemidir. Doğrulama kuralı, bir veya daha fazla alandaki verileri değerlendiren ve "Doğru" veya "Yanlış" değerini döndüren bir formül veya ifade içerebilir. Doğrulama kuralları, kural geçersiz bir değer nedeniyle "Doğru" değerini döndürdüğünde kullanıcıya görüntülenecek bir hata iletisi de içerir. Diğer bir deyişle eğer belirtilen standartlara ya da kriterlere uyulmazsa bu durumları kullanıcıya bildirir \[Bkz. 12\].

**ValidationRules** klasörü altında “**FluentValidation**” \[Bkz. 13\] klasörü vardır ve bu klasör adı aynı zamanda doğrulama kuralları tanımlanırken kullanılan kütüphanenin de adıdır.

**FluentValidation** altında **CategoryValidator** ve **ProductValidator** dosyaları yer almaktadır. **CategoryValidator** dosyasında **Category** nesnesine ait doğrulama kuralları yer alırken **ProductValidator** dosyasında ise **Product** nesnesine ait doğrulama kuralları yer almaktadır.

**CategoryValidator** dosyasının içerisinde iki sınıf yer almaktadır. Bunlar **CreateCategoryValidator** ve **UpdateCategoryValidator** sınıflarıdır ve bu sınıflar uygulamanın ihtiyacına göre genişletilebilir. İki sınıf da **AbstractValidator** sınıfından türemiştir. Bu sınıf içerisine parametre olarak generic bir sınıf değeri almaktadır. **CreateCategoryValidator** sınıfı **AbstractValidator** sınıftan türerken içerisine **CreateCategoryCommand** sınıfını alır.

**UpdateCategoryValidator** sınıfı da **AbstractValidator** sınıftan türerken içerisine **UpdateCategoryCommand** sınıfını alır.

-   **CreateCategoryValidator** sınıfında tanımlanan doğrulama kuralı **Category** yaratılırken “**CategoryName**” bilgisinin boş olmaması ve uzunluğunun en az 2 en fazla 30 karakter olması örnek olarak tanımlanmıştır.

-   **UpdateCategoryValidator** sınıfında tanımlanan doğrulama kuralı ise **Category** güncellenirken “**CategoryName**” bilgisinin boş olmaması ve uzunluğunun en az 2 en fazla 30 karakter olması örnek olarak tanımlanmıştır.

**Şekil 65** üzerinde **CategoryValidator** dosyasında yer alan **CreateCategoryValidator** ve **UpdateCategoryValidator** sınıflarının ekran görüntüsü verilmiştir.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image66.png" style="width:6.3in;height:3.58819in" />

Şekil 65

**ProductValidator** dosyasının içerisinde iki sınıf yer almaktadır. Bunlar **CreateProductValidator** ve **UpdateProductValidator** sınıflarıdır ve bu sınıflar uygulamanın ihtiyacına göre genişletilebilir. İki sınıf da **AbstractValidator** sınıfından türemiştir ve bu sınıf içerisine parametre olarak generic bir sınıf değeri almaktadır.

**CreateProductValidator** sınıfı **AbstractValidator** sınıftan türerken içerisine **CreateProductCommand** sınıfını alır.

**UpdateProductValidator** sınıfı da **AbstractValidator** sınıftan türerken içerisine **UpdateProductCommand** sınıfını almaktadır. **CreateProductValidator** sınıfında tanımlanan doğrulama kuralları product yaratılırken;

-   “**ProductName**” bilgisinin boş olmaması, uzunluğunun en az 2 en fazla 30 karakter olması ve “A” harfi ile başlaması,

-   “**UnitPrice**” bilgisinin boş olmaması, 1 ya da 1’den büyük olması, 10 ya da 10’dan büyük ise **CategoryId** bilgisinin 1 olması,

Kuralları örnek olarak tanımlanmıştır. **UpdateProductValidator** sınıfında tanımlanan doğrulama kuralları ise product güncellenirken;

-   “**ProductName**” bilgisinin boş olmaması, uzunluğunun en az 2 en fazla 30 karakter olması ve “A” harfi ile başlaması,

-   “**UnitPrice**” bilgisinin boş olmaması, 1 ya da 1’den büyük olması, 10 ya da 10’dan büyük ise **CategoryId** bilgisinin 1 olması,

Kuralları örnek olarak tanımlanmıştır. **Şekil 66** üzerinde **ProductValidator** dosyasında yer alan **CreateProductValidator** ve **UpdateProductValidator** sınıflarının ekran görüntüsü verilmiştir.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image67.png" style="width:5.91667in;height:3.68813in" />

Şekil 66

WEB API
-------

Web API, bir web teknolojisidir ve Application Programming Arabirim (API – Uygulama Geliştirme Ara yüzü) anlamına gelir. Uygulama geliştiren firma/şahıs tarafından yapıya özel tasarlanmış ve belirli veri yahut işlemlere kontrollü bir şekilde erişim izni verilmiş yapılar ortaya kondu. API sayesinde yazılım geliştiricileri, ellerindeki verileri yahut işlevsellikleri istedikleri sınırlılıkta dış dünyayla paylaşabilmekte ve bu paylaşım sürecinde tüm kontrolleri ellerinde tutabilmektedirler. Dolayısı ile bu paylaşım neticesinde farklı uygulamalar yahut platformlar her şeyden bağımsız bir şekilde verilerden yahut işlevsellikten istifade edebilir.

Son yıllarda internete erişim olanağı çok farklı platformlar tarafından sağlandığı için dolayısıyla kullanıcıların ihtiyaçlarını sadece web siteleri karşılayamaz olmuştur. Bu platformlar bilgisayarlarla birlikte tabletler ve özellikle birbirinden farklı yetenekler sergileyen mobil telefonlardır. Haliyle uygulama geliştiricileri platformdan bağımsız bir şekilde kullanıcılara ulaşabilmek için uygulamadan da bağımsız API geliştirmeye yönelmektedirler. Geliştirilen bu API’ler tüm platform ve uygulamaların okuyup, anlamlandırabileceği XML veya JSON gibi veri tiplerini kullanarak hizmet sunmakta ve bu şekilde tüm bağımlılıklardan kendilerini arındırarak geliştiricilerin amaçları doğrultusunda son kullanıcılara hizmet verebilmektedirler. \[Bkz. 18\]

**WebAPI** katmanı içerisinde **Controller** klasörü ve iki sınıf mevcuttur. Bu sınıflar **program.cs** ve **startup.cs** sınıflarıdır.

### 2.4.1. CONTROLLERS

Controller klasörü **WebAPI** üzerinde çalışan, yapılacak olan iş kurallarının kullanıcıya açıldığı yerdir.

**Controller** klasörü içerisinde üç adet örnek **Controller** sınıfı bulundurur. Bu sınıflar **AuthController**, **CategoriesController** ve **ProductsController** isimlerine sahiptir.

#### AUTHCONTROLLER SINIFI

Bu sınıf içerisinde kullanıcıya ait işlemler olan **login** ve **register** işlemleri erişime açılmaktadır ve **Controller** sınıfından türemektedir. **Login** ve **register** işlemlerinin yapılırken **MediatR** kütüphanesi kullanılmıştır.

Sınıf üzerinde yer alan “\[\]” ifadeleri aşağıdaki **Şekil 67** ve **Şekil 68** üzerinde açıklanmaktadır.

<span id="ApiController" class="anchor"></span>**Şekil 67** üzerinde yer alan **“\[ApiController\]”** ifadesi **API**’ye özgü aşağıdaki maddelerde verilen davranışları etkinleştirmek üzere bir denetleyici sınıfına uygulanır:

-   [Öznitelik Yönlendirme Gereksinimi]

-   [Otomatik HTTP 400 Yanıtları]

-   [Bağlama kaynak parametresi çıkarımı]

-   [Multipart/form-veri isteği çıkarımı]

-   [Hata durum kodları için sorun ayrıntıları][] \[Bkz. 19\]

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image68.png" style="width:5.625in;height:0.32292in" />

Şekil 67

**\[Route\]** ifadesi ise bir denetleyicinin veya eylemin URL modelini belirtir. **Şekil 68** üzerinde yazılan ifade içerisine verilen bu **(“api/\[controller\]”)** metin bazlı ifadesi ise **AuthController** sınıfındaki işlemlere **api/Auth** yolu ile ulaşılabildiği anlamına gelmektedir.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image69.png" style="width:5.17708in;height:0.36458in" />

Şekil 68

**Login** ve **register** işlemleri yapılırken iş katmanı altında bu fonksiyonların yazıldığı sınıflar fonksiyonlara parametre olarak verilmiştir. Ayrıca parametrenin yanında **\[FromBody\]** ifadesi yer almaktadır. Bu ifade bir HTTP isteğinin gövdesinden özelliklerini doldurmak için kullanılır. Bu durum **Şekil 69** üzerinde gösterilmektedir.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image70.png" style="width:6.3in;height:0.25903in" />

Şekil 69

**Şekil 70** üzerinde gösterilen fonksiyonda sisteme **Login** olabilmek için şu işlemler uygulanmaktadır:

-   Fonksiyonun başında yer alan **\[HttpPost(“login”)\]** ifadesi fonksiyonun post işlemi yapacağının ve **Şekil 68** üzerinde verilen URL bilgisine ek olarak **/login** ifadesi de geldiğini göstermektedir. Böylece bu fonksiyonu çalıştırmak için kullanılacak son URL “**api/Auth/login**” halini almıştır.

-   Fonksiyona ise **login** işleminin fonksiyonunu barındıran **LoginUserQuery** sınıfı parametre olarak verilmiştir.

-   **MediatR** kütüphanesinde **loginModel** parametresi fonksiyona gönderilmiş ve sonuç bir **result** değişkenine atanmıştır.

-   **result** değişkeni eğer başarılı ise dönüş değeri olarak **Ok** fonksiyonuna **login** fonksiyonu veri içerdiği için **result** değişkeninin **Data** değeri verilmiştir.

-   **result** değişkeni başarılı değilse mesaj değeri **BadRequest** fonksiyonuna verilir.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image71.png" style="width:6.3in;height:1.77917in" />

Şekil 70

**Şekil 71** üzerinde gösterilen fonksiyonda sisteme kayıt(register) olabilmek için şu işlemler uygulanmaktadır:

-   Fonksiyonun başında yer alan **\[HttpPost(“register”)\]** ifadesi fonksiyonun post işlemi yapacağının ve Şekil 68 üzerinde verilen URL bilgisine ek olarak **/register** ifadesi de geldiğini göstermektedir. Böylece bu fonksiyonu çalıştırmak için kullanılacak son URL “**api/Auth/register**” halini almıştır.

-   Fonksiyona ise **register** işleminin fonksiyonunu barındıran **RegisterUser.Command** sınıfı parametre olarak verilmiştir.

-   **MediatR** kütüphanesinde **createUser** parametresi fonksiyona gönderilmiş ve sonuç bir **result** değişkenine atanmıştır.

-   **result** değişkeni eğer başarılı ise dönüş değeri olarak **Ok** fonksiyonuna **login** fonksiyonu veri içermediği, sadece mesaj içerdiği için **result** değişkeninin mesaj değeri verilmiştir.

-   **result** değişkeni başarılı değilse **BadRequest** fonksiyonuna yine mesaj değeri verilir.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image72.png" style="width:6.3in;height:1.42222in" />

Şekil 71

**Şekil 72** ve **Şekil 73** üzerinde ise **AuthController** sınıfı gösterilmektedir.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image73.png" style="width:6.3in;height:3.10417in" />

Şekil 72

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image74.png" style="width:6.3in;height:3.47778in" />

Şekil 73

#### CATEGORIESCONTROLLER SINIFI

Bu sınıf içerisinde kategoriye ait işlemler erişime açılmaktadır ve **Controller** sınıfından türemektedir. Bu işlemler kategori listesinin görüntülenmesi, kategori ekleme, kategori silme, kategori güncelleme olmak üzere dört adettir ve bu işlemler yapılırken **MediatR** kütüphanesi kullanılmıştır.

Sınıf üzerinde yer alan “**\[\]**” ifadeleri aşağıdaki **Şekil 74** ve **Şekil 75** üzerinde açıklanmaktadır.

**Şekil 74** üzerinde gösterilen ifade **Şekil 67** üzerinde açıklanmaktadır \[Bkz. [ApiController]\].

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image75.png" style="width:6.3in;height:0.26875in" />

Şekil 74

**\[Route\]** ifadesi ise bir denetleyicinin veya eylemin URL modelini belirtir. **Şekil 75** üzerinde yazılan ifade içerisine verilen bu (“**api/\[controller\]**”) metin bazlı ifadesi ise **CategoriesController** sınıfındaki işlemlere **api/Categories** yolu ile ulaşılabildiği anlamına gelmektedir.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image76.png" style="width:5.77083in;height:0.29167in" />

Şekil 75

Sınıf içerisinde bütün kategorileri getirme işlemi hariç diğer işlemler yapılırken iş katmanı altında bu fonksiyonların yazıldığı sınıflar fonksiyonlara parametre olarak verilmiştir. Ayrıca parametrenin yanında **\[FromBody\]** ifadesi yer almaktadır. Bu ifade bir HTTP isteğinin gövdesinden özelliklerini doldurmak için kullanılır. Bu durum **Şekil 76** üzerinde gösterilmektedir.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image77.png" style="width:6.3in;height:0.30208in" />

Şekil 76

Bütün kategori listesini ekranda göstermek için ise veri tabanından okuma yapmak gerekir bunun için **get** metodu kullanılır. Herhangi bir parametreyi fonksiyona vermek yerine **MediatR** kütüphanesinin **Send** fonksiyonunda kategori listesini getiren fonksiyonunun yazıldığı sınıfın nesnesini gönderilir. **Şekil 77** üzerinde de bu durum gösterilmektedir.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image78.png" style="width:6.3in;height:0.80278in" />

Şekil 77

**Şekil 78** üzerinde gösterilen fonksiyonda kategori listesini görebilmek için şu işlemler uygulanmaktadır:

-   Fonksiyonun başında yer alan **\[HttpGet(“getall”)\]** ifadesi fonksiyonun **get** işlemi yapacağının ve **Şekil 75** üzerinde verilen URL bilgisine ek olarak **/getall** ifadesi de geldiğini göstermektedir. Böylece bu fonksiyonu çalıştırmak için kullanılacak son URL “**api/Categories/ getall**” halini almıştır.

-   Fonksiyona ise bütün kategorileri liste halinde getiren fonksiyonu barındıran **GetCategoriesQuery** sınıfından bir nesne yaratılarak **MediatR** kütüphanesinin **Send** fonksiyonuna parametre olarak verilmiştir ve sonuç **result** değişkenine atanmıştır.

-   **result** değişkeni eğer başarılı ise dönüş değeri olarak **Ok** fonksiyonuna bütün kategorileri liste halinde getiren fonksiyon veri içerdiği için **result** değişkeninin **Data** değeri verilmiştir.

-   **result** değişkeni başarılı değilse mesaj değeri **BadRequest** fonksiyonuna verilir.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image79.png" style="width:6.3in;height:2.01042in" />

Şekil 78

**Şekil 79** üzerinde gösterilen fonksiyonda kategori yaratmak için şu işlemler uygulanmaktadır:

-   Fonksiyonun başında yer alan **\[HttpPost(“add”)\]** ifadesi fonksiyonun **post** işlemi yapacağının ve **Şekil 75** üzerinde verilen URL bilgisine ek olarak /**add** ifadesi de geldiğini göstermektedir. Böylece bu fonksiyonu çalıştırmak için kullanılacak son URL “**api/Categories/add**” halini almıştır.

-   Fonksiyona ise kategori yaratma işleminin fonksiyonunu barındıran **CreateCategoryCommand** sınıfı parametre olarak verilmiştir.

-   **MediatR** kütüphanesinde **createCategory** parametresi fonksiyona gönderilmiş ve sonuç bir **result** değişkenine atanmıştır.

-   **result** değişkeni eğer başarılı ise dönüş değeri olarak **Ok** fonksiyonuna kategori yaratma fonksiyonu veri içermediği, sadece mesaj içerdiği için **result** değişkeninin mesaj değeri verilmiştir.

-   **result** değişkeni başarılı değilse **BadRequest** fonksiyonuna yine mesaj değeri verilir.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image80.png" style="width:6.3in;height:1.60486in" />

Şekil 79

**Şekil 80** üzerinde gösterilen fonksiyonda kategoriyi güncellemek için şu işlemler uygulanmaktadır:

-   Fonksiyonun başında yer alan **\[HttpPut(“update”)\]** ifadesi fonksiyonun put işlemi yapacağının ve Şekil 75 üzerinde verilen URL bilgisine ek olarak /**update** ifadesi de geldiğini göstermektedir. Böylece bu fonksiyonu çalıştırmak için kullanılacak son URL “**api/ Categories/update**” halini almıştır.

-   Fonksiyona ise kategori güncelleme işleminin fonksiyonunu barındıran **UpdateCategoryCommand** sınıfı parametre olarak verilmiştir.

-   **MediatR** kütüphanesinde **updateCategory** parametresi fonksiyona gönderilmiş ve sonuç bir **result** değişkenine atanmıştır.

-   **result** değişkeni eğer başarılı ise dönüş değeri olarak **Ok** fonksiyonuna kategori güncelleme fonksiyonu veri içermediği, sadece mesaj içerdiği için **result** değişkeninin mesaj değeri verilmiştir.

-   **result** değişkeni başarılı değilse **BadRequest** fonksiyonuna yine mesaj değeri verilir.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image81.png" style="width:6.3in;height:1.51736in" />

Şekil 80

**Şekil 81** üzerinde gösterilen fonksiyonda kategoriyi silmek için şu işlemler uygulanmaktadır:

-   Fonksiyonun başında yer alan **\[HttpDelete(“delete”)\]** ifadesi fonksiyonun delete işlemi yapacağının ve **Şekil 75** üzerinde verilen URL bilgisine ek olarak /**delete** ifadesi de geldiğini göstermektedir. Böylece bu fonksiyonu çalıştırmak için kullanılacak son URL “**api/ Categories/delete**” halini almıştır.

-   Fonksiyona ise kategori silme işleminin fonksiyonunu barındıran **DeleteCategoryCommand** sınıfı parametre olarak verilmiştir.

-   **MediatR** kütüphanesinde **deleteCategory** parametresi fonksiyona gönderilmiş ve sonuç bir **result** değişkenine atanmıştır.

-   **result** değişkeni eğer başarılı ise dönüş değeri olarak **Ok** fonksiyonuna kategori silme fonksiyonu veri içermediği, sadece mesaj içerdiği için **result** değişkeninin mesaj değeri verilmiştir.

-   **result** değişkeni başarılı değilse **BadRequest** fonksiyonuna yine mesaj değeri verilir.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image82.png" style="width:6.3in;height:1.65417in" />

Şekil 81

**Şekil 82, Şekil 83** ve **Şekil 84** üzerinde **CategoriesController** sınıfı gösterilmiştir.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image83.png" style="width:6.3in;height:3.09097in" />

Şekil 82

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image84.png" style="width:6.3in;height:3.26042in" />

Şekil 83

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image85.png" style="width:6.3in;height:3.78125in" />

Şekil 84

#### PRODUCTSCONTROLLER SINIFI

Bu sınıf içerisinde ürüne ait işlemler erişime açılmaktadır ve **Controller** sınıfından türemektedir. Bu işlemler ürün listesinin görüntülenmesi, ürün ekleme, ürün silme, ürün güncelleme, ürün **Id** bilgisine göre ürün görüntüleme, aynı kategoride bulunan ürünleri görüntüleme olmak üzere altı adettir ve bu işlemler yapılırken **MediatR** kütüphanesi kullanılmıştır.

Sınıf üzerinde yer alan “**\[\]**” ifadeleri aşağıdaki **Şekil 85** ve **Şekil 86** üzerinde açıklanmaktadır.

**Şekil 85** üzerinde gösterilen ifade **Şekil 67** üzerinde açıklanmaktadır \[Bkz. [ApiController]\].

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image75.png" style="width:6.3in;height:0.26875in" />

Şekil 85

**\[Route\]** ifadesi ise bir denetleyicinin veya eylemin URL modelini belirtir. **Şekil 86** üzerinde yazılan ifade içerisine verilen bu **(“api/\[controller\]”)** string yazısı ise **ProductsController** sınıfındaki işlemlere **api/Products** yolu ile ulaşılabildiği anlamına gelmektedir.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image76.png" style="width:5.77083in;height:0.29167in" />

Şekil 86

Sınıf içerisinde bütün ürünleri getirme, aynı kategorideki ürünleri görüntüleme ve ürün id bilgisine göre ürünü görüntüleme işlemleri hariç diğer işlemler yapılırken iş katmanı altında bu fonksiyonların yazıldığı sınıflar fonksiyonlara parametre olarak verilmiştir. Ayrıca parametrenin yanında **\[FromBody\]** ifadesi yer almaktadır. Bu ifade bir HTTP isteğinin gövdesinden özelliklerini doldurmak için kullanılır. Bu durum **Şekil 87** üzerinde gösterilmektedir.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image86.png" style="width:6.3in;height:0.37986in" />

Şekil 87

Bütün ürün listesini ekranda göstermek için ise veri tabanından okuma yapmak gerekir bunun için **get** metodu kullanılır. Herhangi bir parametreyi fonksiyona vermek yerine **MediatR** kütüphanesinin **Send** fonksiyonunda ürün listesi getirme fonksiyonunun yazıldığı sınıfın nesnesini göndermeyi tercih etmişiz. **Şekil 88** üzerinde de bu durum gösterilmektedir.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image87.png" style="width:6.3in;height:0.70347in" />

Şekil 88

Aynı kategoride yer alan ürünleri listeleme ile **productId** bilgisinden ürünü görüntüleme işlemleri birbirine çok benzemektedir. Bu işlemlerde fonksiyona **int** türünde bir parametre verilmiş ve daha sonra bu parametre **MediatR** kütüphanesinin **Send** fonksiyonunda ilgili fonksiyonunun yazıldığı sınıfın nesnesinde nesne alanına atanarak parametre olarak verilmiştir. **Şekil 89** ve **Şekil 90** üzerinde de bu durum gösterilmektedir.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image88.png" style="width:6.3in;height:0.57639in" />

Şekil 89

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image89.png" style="width:6.3in;height:0.5375in" />

Şekil 90

**Şekil 91** üzerinde gösterilen fonksiyonda ürün listesini görebilmek için şu işlemler uygulanmaktadır:

-   Fonksiyonun başında yer alan **\[HttpGet(“getall”)\]** ifadesi fonksiyonun **get** işlemi yapacağının ve **Şekil 86** üzerinde verilen URL bilgisine ek olarak /**getall** ifadesi de geldiğini göstermektedir. Böylece bu fonksiyonu çalıştırmak için kullanılacak son URL “**api/Products / getall**” halini almıştır.

-   Fonksiyona ise bütün ürünleri liste halinde getiren fonksiyonu barındıran **GetProductsQuery** sınıfından bir nesne yaratılarak **MediatR** kütüphanesinin **Send** fonksiyonuna parametre olarak verilmiştir ve sonuç **result** değişkenine atanmıştır.

-   **result** değişkeni eğer başarılı ise dönüş değeri olarak **Ok** fonksiyonuna bütün kategorileri liste halinde getiren fonksiyon veri içerdiği için **result** değişkeninin **Data** değeri verilmiştir.

-   **result** değişkeni başarılı değilse mesaj değeri **BadRequest** fonksiyonuna verilir.

-   

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image90.png" style="width:6.3in;height:2.00903in" />

Şekil 91

**Şekil 92** üzerinde gösterilen fonksiyonda aynı kategoride bulunan ürün listesini görebilmek için şu işlemler uygulanmaktadır:

-   Fonksiyonun başında yer alan **\[HttpGet(“getlistbycategory”)\]** ifadesi fonksiyonun **get** işlemi yapacağının ve **Şekil 86** üzerinde verilen URL bilgisine ek olarak /**getlistbycategory** ifadesi de geldiğini göstermektedir. Böylece bu fonksiyonu çalıştırmak için kullanılacak son URL “**api/Products/getlistbycategory**” halini almıştır.

-   Fonksiyona parametre olarak **int** türünde **categoryId** adlı bir değişken atanmıştır.

-   Aynı kategoride bulunan ürünleri liste halinde getiren fonksiyonu barındıran **GetProductByCategoryIdQuery** sınıfından bir nesne yaratılarak **MediatR** kütüphanesinin **Send** fonksiyonuna parametre olarak verilirken nesnenin **CategoryId** alanına fonksiyona verilen **categoryId** parametre değeri atanmıştır ve sonuç değeri de **result** değişkenine atanmıştır.

-   **result** değişkeni eğer başarılı ise dönüş değeri olarak **Ok** fonksiyonuna aynı kategoride bulunan ürünleri liste halinde getiren fonksiyon veri içerdiği için **result** değişkeninin Data değeri verilmiştir.

-   **result** değişkeni başarılı değilse mesaj değeri **BadRequest** fonksiyonuna verilir.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image91.png" style="width:6.3in;height:1.73958in" />

Şekil 92

**Şekil 93** üzerinde gösterilen fonksiyonda **productId** bilgisinden ürünü görüntüleme işlemi için şu işlemler uygulanmaktadır:

-   Fonksiyonun başında yer alan **\[HttpGet(“getbyid”)\]** ifadesi fonksiyonun **get** işlemi yapacağının ve **Şekil 86** üzerinde verilen URL bilgisine ek olarak /**getbyid** ifadesi de geldiğini göstermektedir. Böylece bu fonksiyonu çalıştırmak için kullanılacak son URL “**api/Products/ getbyid**” halini almıştır.

-   Fonksiyona parametre olarak **int** türünde **productId** adlı bir değişken atanmıştır.

-   **ProductId** bilgisinden ürünü görüntüleme işlemi yapan fonksiyonu barındıran **GetProductQuery** sınıfından bir nesne yaratılarak **MediatR** kütüphanesinin **Send** fonksiyonuna parametre olarak verilirken nesnenin **ProductId** alanına fonksiyona verilen **ProductId** parametre değeri atanmıştır ve sonuç değeri de **result** değişkenine atanmıştır.

-   **result** değişkeni eğer başarılı ise dönüş değeri olarak **Ok** fonksiyonuna **ProductId** bilgisinden ürünü görüntüleme fonksiyonu veri içerdiği için **result** değişkeninin **Data** değeri verilmiştir.

-   **result** değişkeni başarılı değilse mesaj değeri **BadRequest** fonksiyonuna verilir.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image92.png" style="width:6.3in;height:1.82014in" />

Şekil 93

**Şekil 94** üzerinde gösterilen fonksiyonda ürün yaratmak için şu işlemler uygulanmaktadır:

-   Fonksiyonun başında yer alan **\[HttpPost(“add”)\]** ifadesi fonksiyonun post işlemi yapacağının ve **Şekil 86** üzerinde verilen URL bilgisine ek olarak /**add** ifadesi de geldiğini göstermektedir. Böylece bu fonksiyonu çalıştırmak için kullanılacak son URL “**api/Products/add**” halini almıştır.

-   Fonksiyona ise ürün yaratma işleminin fonksiyonunu barındıran **CreateProductCommand** sınıfı parametre olarak verilmiştir.

-   **MediatR** kütüphanesinde **createProduct** parametresi fonksiyona gönderilmiş ve sonuç bir **result** değişkenine atanmıştır.

-   **result** değişkeni eğer başarılı ise dönüş değeri olarak **Ok** fonksiyonuna ürün yaratma fonksiyonu veri içermediği, sadece mesaj içerdiği için **result** değişkeninin mesaj değeri verilmiştir.

-   **result** değişkeni başarılı değilse **BadRequest** fonksiyonuna yine mesaj değeri verilir.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image93.png" style="width:6.3in;height:1.67222in" />

Şekil 94

**Şekil 95** üzerinde gösterilen fonksiyonda ürün güncellemek için şu işlemler uygulanmaktadır:

-   Fonksiyonun başında yer alan **\[HttpPut(“update”)\]** ifadesi fonksiyonun put işlemi yapacağının ve **Şekil 86** üzerinde verilen URL bilgisine ek olarak /**update** ifadesi de geldiğini göstermektedir. Böylece bu fonksiyonu çalıştırmak için kullanılacak son URL “**api/Products/update**” halini almıştır.

-   Fonksiyona ise ürün güncelleme işleminin fonksiyonunu barındıran **UpdateProductCommand** sınıfı parametre olarak verilmiştir.

-   **MediatR** kütüphanesinde **updateProduct** parametresi fonksiyona gönderilmiş ve sonuç bir **result** değişkenine atanmıştır.

-   **result** değişkeni eğer başarılı ise dönüş değeri olarak **Ok** fonksiyonuna ürün güncelleme fonksiyonu veri içermediği, sadece mesaj içerdiği için **result** değişkeninin mesaj değeri verilmiştir.

-   **result** değişkeni başarılı değilse **BadRequest** fonksiyonuna yine mesaj değeri verilir.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image94.png" style="width:6.3in;height:1.59236in" />

Şekil 95

**Şekil 96** üzerinde gösterilen fonksiyonda ürünü silmek için şu işlemler uygulanmaktadır:

-   Fonksiyonun başında yer alan **\[HttpDelete(“delete”)\]** ifadesi fonksiyonun delete işlemi yapacağının ve **Şekil 86** üzerinde verilen URL bilgisine ek olarak /**delete** ifadesi de geldiğini göstermektedir. Böylece bu fonksiyonu çalıştırmak için kullanılacak son URL “**api/Products/delete**” halini almıştır.

-   Fonksiyona ise ürün silme işleminin fonksiyonunu barındıran **DeleteProductCommand** sınıfı parametre olarak verilmiştir.

-   **MediatR** kütüphanesinde deleteProduct parametresi fonksiyona gönderilmiş ve sonuç bir **result** değişkenine atanmıştır.

-   **result** değişkeni eğer başarılı ise dönüş değeri olarak **Ok** fonksiyonuna ürün silme fonksiyonu veri içermediği, sadece mesaj içerdiği için **result** değişkeninin mesaj değeri verilmiştir.

-   **result** değişkeni başarılı değilse **BadRequest** fonksiyonuna yine mesaj değeri verilir.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image95.png" style="width:6.3in;height:1.53194in" />

Şekil 96

**Şekil 97, Şekil 98, Şekil 99** ve **Şekil 100** üzerinde **ProductsController** sınıfı gösterilmiştir.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image96.png" style="width:6.3in;height:4.03125in" />

Şekil 97

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image97.png" style="width:6.3in;height:4.24444in" />

Şekil 98

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image98.png" style="width:6.3in;height:4.29514in" />

Şekil 99

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image99.png" style="width:6.3in;height:4.35903in" />

Şekil 100

### 2.4.2. PROGRAM.CS SINIFI

**Şekil 101** DI Frameworkünün WebAPI katmanında tanımladığı yerdir.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image100.png" style="width:5.45833in;height:4.06427in" />

Şekil 101

### 2.4.3. STARTUP.CS SINIFI

Web API katmanında ASP.NET Core uygulamaları, kuralına göre **Startup** adlı bir **Startup** sınıfını kullanır. **Startup** sınıfı:

İsteğe bağlı olarak, uygulamanın hizmetlerini yapılandırmak için bir **ConfigureServices** yöntemi içerir. Hizmet, uygulama işlevselliği sağlayan yeniden kullanılabilir bir bileşendir. Hizmetler **ConfigureServices** kaydedilir ve bağımlılık ekleme (DI) veya **ApplicationServices** aracılığıyla uygulama genelinde tüketilebilir.

Uygulamanın istek işleme ardışık düzenini oluşturmak için bir **Configure** yöntemi içerir.

**ConfigureServices** ve **Configure** uygulama başlatıldığında ASP.NET Core çalışma zamanı tarafından çağrılır.

-   **\*\***CORS

-   Authentication

-   DependencyResolvers

-   Swagger

Çözümleri buradan eklenir ve gerekli ayarlamalar yapılır.

**Swagger** Tabanlı Yardım Sayfasının Eklenmesi burada incelenecektir.

**Swagger** altyapısını baz alan **Swashbuckle** isimli **NuGet** paketini kullanarak etkileyici görünüme sahip yardım sayfaları oluşturabiliriz. Böylece API'nin versiyonu, ne tür operasyonlar içerdiği, nasıl kullanıldığı hakkında bilgiler verebilir hatta o an örnek test verileri ile denemeler yaptırtabilinir.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image101.png" style="width:6.3in;height:0.64722in" />

Şekil 102

**\*\*Dipçe:** Farklı Merkezler Arası Kaynak Paylaşımı (Yaygın olarak bilinen adıyla -Cross-Origin Resource Sharing ([CORS]) ) ek [HTTP] başlıkları (header) kullanarak tarayıcıyla iletişime geçer ve farklı merkezler arasında gerçekleşen kaynak paylaşımı sırasında kaynak talep eden tarafın, kaynak sağlayan tarafça istenen izinlere sahip olup olmadığını tarayıcıya bildirir. Bunu kısaca şöyle açıklayabiliriz, veri isteğinde bulunan taraf ile veri sağlayan taraflar arasında alan adı, protokol veya port farkı varsa tarafların farklı merkezlerde yer aldığı kabul edilmektedir.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image102.png" style="width:6.3in;height:6.30694in" />

Şekil 103

KULLANILAN TEKNOLOJİLER
=======================

Bu başlık altında Sennedjem Framework Uygulaması yazılırken kullanılan teknolojiler açıklanmaktadır. Böylece bu teknolojiler hakkında bilgi sahibi olabilirsiniz.

AUTOFAC
-------

Aslında Autofac en kaba tabiri ile .Net Framework için geliştirilmiş olan bir Inversion of Control (**IOC**) container’dır. IoC ise bir yazılım tasarım prensibidir ve basit tabiriyle nesnelerin uygulama boyunca ki yaşam döngüsünden sorumludur. Uygulama içerisinde kullanılan objelerin instance (örnek)'larının yönetimi sağlar ve bağımlılığı en aza indirgemeyi amaçlar.

Yani belirlenen koşullarda, herbir request için singelton(tekil) şekilde ilgili nesne örneğinin bizim adımıza üretilmesidir. Bu bize kolaylık ve kodda gözle görülür bir sadelik getirir.

Container program içerisinde request edilen nesneleri abstraction'lara bağlı tutarak otomatik olarak oluşturan ve bağımlılıklarını inject eden bir framework diyebiliriz. Oluşturmuş olduğu bu nesneleri kendi içerisinde yönetimini yaparak tekrardan ihtiyaç duyulduğunda yeni bir instance oluşturmak yerine mevcut olan nesneyi atar. IoC daha kolay test edilebilir loose coupling dediğimiz gevşek bağlı ve reusable bir yazılım desene oluşturmamızı sağlar.

Basitçe işleyişini anlatmak gerekirse; soyut tiplerin hangi somut tipler tarafından register edildiği bilgisini tutar. Uygulama içerisinde container'dan abstract bir nesne talebinde bulursunuz ve size register bilgisinde tanımlı olan concrete type'ın instance'ını oluşturup verir. Bir tür object factory olarak düşünebilirsiniz \[Dokümantasyonunu incelemek için: Bkz.23\].

ENTITY FRAMEWORK
----------------

Entity Framework, Microsoft tarafından desteklenen .NET uygulamaları için açık kaynaklı bir [ORM (Object Reletional Mapping) çerçevesidir]. Geliştiricilerin, bu verilerin depolandığı temel veritabanı tablolarına ve sütunlarına odaklanmadan, alana özgü sınıfların nesnelerini kullanarak verilerle çalışmasını sağlar. Entity Framework ile, geliştiriciler verilerle uğraşırken daha yüksek bir soyutlama düzeyinde çalışabilir ve geleneksel uygulamalara kıyasla daha az kodla veri odaklı uygulamalar oluşturabilir ve koruyabilir. Geliştiricilerin genellikle yazması gereken veri erişim kodlarının çoğuna olan ihtiyacı ortadan kaldırır.

**Şekil 104** üzerinde Entity Framework ürününün uygulama üzerinde yer aldığı katman gösterilmektedir.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image103.png" style="width:4.07116in;height:2.69167in" />

Şekil 104

Entity Framework business entities (domain classes) ve database arasındadır. Business entities özelliklerinde saklanan verileri kaydeder ve ayrıca database’den veri alır ve otomatik olarak business entities nesnelerine dönüştürür.

Entity Framework API'sı (EF6 ve EF Core), etki alanı (varlık) sınıflarını veritabanı şemasına eşleme, LINQ sorgularını SQL'e dönüştürme ve yürütme, yaşamları boyunca varlıklarda meydana gelen değişiklikleri izleme ve değişiklikleri veritabanına kaydetme becerisini içerir. **Şekil 105** EF’nin nasıl çalıştığına dair genel bir bakış görülmektedir.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image104.png" style="width:6.3in;height:1.62153in" />

Şekil 105

**EF’nin Avantajları:**

-   OOP olarak kod geliştirmemize olanak tanır.

-   Hiçbir SQL bilgisi olmayan bir kimse veritabanı işlemlerini EF ile gerçekleştirebilir.

-   Herhangi bir veritabanına bağımlılık yoktur. Oracle, MS SQL ile kullanılabilir.

-   Code First sayesinde projenizi veritabanınızı taşıma gereği duymadan istediğiniz yerde oluşturabilirsiniz. Buda projelerinize büyük bir esneklik sağlamaktadır.

-   Yazılım geliştirme zamanını azaltır.

-   Yazılım geliştirme maliyetini azaltır.

**EF’nin Dezavantajları:**

-   En büyük sorunu performanstır. Ado.Net gibi hızlı bir performansı yoktur.

-   Veritabanından veri alış-verişi yapılacağı zaman kontrol bizde değil Entity Frameworktedir. Yani arka planda veritabanı işlemleri için kendisi sorgular oluşturmaktadır. Basit bir veri işlemi için karmaşık bir sorgu gönderebilmektedir.

-   Syntax’ı yeni kullanacak kişiler için karmaşık gelebilmektedir.

-   Schema’da herhangi bir değişiklik yapıldığı zaman EF çalışmayacaktır. Sizin bu Schema’yı solution’da güncellemeniz gerekmektedir.

\[Dokümantasyonunu incelemek için: Bkz.28\]

NPGSQL
------

.NET platformu için en yaygın O/R (nesne ilişkisel) eşleyicisi [Entity Framework'tür]. En sık veritabanı olarak Microsoft SQL Server ile birlikte kullanılır. Ancak Entity Framework’un mimarisi, onu diğer veritabanlarıyla da kullanmanıza izin verir. Popüler ve güvenilir bir açık kaynak kodlu SQL veritabanı [PostgreSQL'dir].

PostgreSQL veritabanına .NET tarafından erişebilmek için [Npgsql] adında bir provider geliştirilmiştir. Bu provider aracılığı ile veri tabanına sorgular atmak mümkündür. Ancak günümüzde ORM araçlarının yaygınlaşmasıyla birlikte provider kullanarak veri tabanına erişim yerine ORM araçları tercih edilmektedir. Microsoft .NET tarafında kullanılan ORM aracı Entity Framework‘tür.

Entity Framework kullanarak PostgreSQL veritabanına erişmek için [Npgsql] paketlerini Nuget üzerinden indirmek gerekmektedir. İndirme işlemi için **Şekil 106** üzerindeki komutlar bize yardımcı olacaktır \[Bkz. 30\]\[Dokümantasyonunu incelemek için: Bkz.31-32-33\].

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image105.png" style="width:6.3in;height:0.92639in" />

Şekil 106

FLUENT VALIDATION
-----------------

Validation (doğrulama) bir nesnenin format olarak uyumluluğu anlamına gelmektedir. Bir web uygulamasında veya mobil bir uygulamada kullanıcıdan almış olduğumuz bilgilerin doğru bir formatta girildiğini validation işlemleri ile kontrol edebiliriz. Örneğin bir metin kutusunun boş bırakılmaması veya e-posta adresinin kurallara uygun girilmesi gibi kontroller yapılabilir.

Validation işlemleri için **Data Annotations** kullanılabilir. Fakat bu yöntem ile validation yapıldığı zaman model sayısı arttığında daha karmaşık ve yönetimi zor bir yapı oluşmaktadır. Fluent Validation, basit fluent yazım tarzı ve kompleks validationlar için kullanışlı olması nedeniyle **en çok tercih edilen .NET validation kütüphanesi** olarak karşımıza çıkmaktadır. Fluent Validation ile hem server-side hem de client-side doğrulamalar yapabiliriz \[Bkz.34\] \[Dokümantasyonunu incelemek için: Bkz.35\].

SWAGGER
-------

Swagger Rest API geliştirmek için gerekli bir sözleşme standardı ve bu çerçevede işlev gören yardımcı araçlar sunan bir teknolojidir. Swagger sunduğu standart ve araçlarla API tasarım, geliştirme, dokümantasyon ve test aşamasında kolaylık sağlamaktadır.

İki bilgisayar sistemini haberleştirirken sıklıkla Rest API’lerinden faydalanılır. Sık kullanılır fakat kendisi bir standart olmadığı için, herkesin üzerinde anlaştığı standart bir servis sözleşmesi biçimi yok ve bu durum haberleşme açısından iyi bir durum değildir. Fakat Swagger [OpenAPI] standardını kullanarak, API’lerimizi hem insanların hem de makinelerin anlayacağı formatta, ortak bir dilde paylaşabiliriz. İnsanlar Open API sözleşmelerinize bakınca servis içeriğinin ne olduğunu anlayabilir. Bunun yanında makineler için sözleşme kurallarına uyan *client* veya *server* kodu üretebiliriz. 40 üzeri dil ve uygulama platformunu destekleyen Swagger, günümüz API geliştiriminde iyi bir platform tercihi olarak karşımıza çıkmaktadır.

API geliştirmede diğer bir önemli ihtiyaç ise dokümantasyon ihtiyacıdır. Servislerinizi diğer geliştiricilere özel veya herkese açık olarak paylaştığınızda, API metotlarının ne iş gördüğü ve nasıl çalıştığı ile ilgili anlaşılır bir dokümanınız olmalıdır. API dokümanlarını el emeğiyle yazmak hem zor hem de güncel tutması imkansızdır. Bir biçimde bu dokümanların otomatik olarak üretilmesi gerekir. Swagger’in diğer bir özelliği YAML veya JSON biçiminde tutulan servis sözleşmelerinden otomatik olarak dokümantasyon oluşturabiliyor olmasıdır \[Bkz.36\].

Swagger araçları şunları içerir:

-   Swagger Editor: OpenAPI özelliklerini yazabileceğiniz tarayıcı tabanlı editör.

-   Swagger UI: OpenAPI özelliklerini etkileşimli API belgesi olarak sunar.

-   Swagger Codegen: Bir OpenAPI spesifikasyonundan sunucu taslakları ve istemci kütüphaneleri oluşturur \[Bkz.37\].

    1.  ### SWASHBUCKLE

Projemize swagger eklemek için open source olarak geliştirilen [**Swashbuckle**] adındaki kütüphaneyi projemizde Nuget Package Manager Console kullanarak indirip kuracağız.

**Şekil 107** üzerinde gösterilen komut ile kütüphanenin indirilmesi sağlanır.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image106.png" style="width:6.3in;height:0.44236in" />

Şekil 107

Swashbuckle sizin oluşturduğunuz ASP.NET Web API projesi içerisinde olan Controller sınıfları üzerinden Swagger tanımını oluşturabiliyor. Aynı zamanda API’ınızı kullanabileceğiniz Swagger UI arayüzünü de ekleyebiliyor. Böylece yazdığınız server tarafındaki endpointleri kullanabilecek client projesini Swagger tanımı aracılığıyla otomatik olarak oluşturabiliyorsunuz \[Bkz.38\].

JWT
---

Web projelerimizi geliştirirken kullanıcı kimliklendirme/yetkilendirme işlemi oldukça önemlidir. Uygulamamızı yetkisiz kişilerden korumak ve yalnızca yetkili kullanıcıların erişimi için çeşitli yöntemler kullanırız. Bu çözümlerden birisi de token kullanmaktır. İşte bu noktada çeşitli standartlar bulunmaktadır \[Bkz. 4040\].

JSON Web Token (JWT), iletişim içinde olan iki taraf arasındaki veri alışverişinin JSON objesi (token) kullanılarak güvenli bir şekilde yapılmasını tanımlayan bir [RFC7519] endüstri standardıdır. Haberleşen iki veya daha fazla sistem (Web, Mobile, IOT, Cloud vb.) arasında kullanıcı doğrulama, kullanıcı tanıma, veri bütünlüğünü ve bilgi güvenliğini koruma gibi noktalarda kullanılmaktadır.

JWT avantajları şu şekilde sıralanabilir:

-   JSON kullanması

-   URL üzerinde taşınabilmesi

-   Web çerezleri kullanma zorunluluğu olmaması

-   CSRF ataklarına karşı daha kapalı olması

-   Hızlı doğrulama yapılabilmesi

-   Kolay ölçeklenebilir olması

-   Web uygulamaları açısından http *session* gerekmemesi, *stateless* kullanıma uygun olması

-   Veri bütünlüğünü sağlaması \[Bkz.41\]

JWT genellikle aşağıdaki durumlarda kullanılır:

-   **Yetkilendirme**: Bu JWT’yi kullanmak için en yaygın senaryodur. Kullanıcı bir kez oturum açtığında, bunu takip eden her istek JWT’yi içerecek ve sistem kullanıcıya bu tokenle izin verilen route’lara, servislere ve metodlara erişime izin verecektir.

-   **Bilgi Alışverişi:** JSON Web Token, taraflar arasındaki bilgi alışverişinin güvenli bir şekilde yapılmasının iyi bir yoludur. JWT’ler imzalanabildiği için örneğin, public/private anahtar çiftleri kullanarak gönderenlerin onlar olduğuna emin olabilirsiniz.

**JWT kimlik doğrulama mekanizması;**

JWT (Json Web Token) ile kimlik doğrulama mekanizmasında kullanıcının kimliği doğrulandıktan sonra, kullanıcıya geri gönderilmek üzere sunucu tarafından bir JWT anahtarı oluşturulur.

Yani client tarafı işlemlerini yapabilmesi için JWT anahtarını bir sonraki http isteğinin header kısmında bulundurmalıdır. Web API sunucusu da bu token’ın geçerliliğini kontrol ederek yetkilendirme işlemini gerçekleştirmektedir. Bu yetkilendirme işleminin başarılı olması sonucunda ilgili bilgiler elde edilmektedir.

**Şekil 108** üzerinde istemci-sunucu arasındaki token ile işlem gerçekleştirilmesi gösterilmektedir \[Bkz.42\].

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image107.png" style="width:5.25in;height:4.30729in" />

Şekil 108

NLOG
----

Loglama işlemi projeler için vazgeçilmez olmazsa olmaz işlemlerin başında gelir. Yaptığımız birçok işlemin kaydının tutulması projede oluşabilecek tersliklerin çözümünde büyük kolaylık sağlamaktadır. Projelerin belli kritik yerlerinde loglama yapmak gerekmektedir.

**NLog**, .NET platformları için oluşturulmuş rahatça loglama yapmamıza yaran bir loglama paketidir. Ücretsizdir. Nlog sayesinde evetviewer, database, txt uzantılı dosyalara rahatça kayıtları tutabilmekteyiz. NLog ile bir hata oluştuğu durumda yapabileceklerinizden bahsetmek gerekirse; mail atabilirsiniz,dosyaya yazabilirsiniz, veritabanına ekleyebilirsiniz , console’a çıktı alabilirsiniz ve daha bir çok sağlayıcı ile kullanabilirsiniz.

**Şekil 109** üzerinde NLog kütüphanesinin kurulumunu sağlayan komut verilmektedir. Bu komut NuGet paket yöneticisine yazılmalıdır \[Bkz.43\].

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image108.png" style="width:6.3in;height:0.65208in" />

Şekil 109

LOG4NET
-------

Loglama araçlarından birisi olan **log4Net b**asit bir **dll** kütüphanesidir. Java’da bulunan loglama aracı Log4J'nin .NET uyarlamasıdır. NLog ile aynı işlemi yaparlar ve log4net üç önemli unsurun yerine getirilmesini beklemektedir. **Şekil 110** üzerinde bu adımlar gösterilmektedir.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image109.png" style="width:4.875in;height:2.50208in" />

Şekil 110

**Log4Net** ürününü indirdiğimizde beraberinde oldukça büyük bir **XML** konfigurasyon dosyası da gelmektedir. Bu dosya içerisinde, yapılacak konfigurasyon ayarlarına ait tüm detaylı bilgiler yer alır. **Log4Net’**de diğer pek çok loglama aracında olduğu gibi, loglanacak bilginin seviyelendirilmesini önerir. Bu anlamda **Fatal, Error, Warn, Info, Debug, All** ve **Off** gibi çeşitli seviyeler sunar. **Şekil 111** üzerinde bu seviyeler açıklanmaktadır \[Bkz.44-45\]

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image110.png" style="width:6.3in;height:3.15347in" />

Şekil 111

RABBITMQ
--------

RabbitMQ **mesaj kuyruğu** (message queue) sistemidir. Yazdığımız programımız üzerinden yapılacak asenkron (asynchronous) işlemleri sıraya koyup, bunları sırayla kuyruktan çekip gerçekleyerek ilerleyen ölçeklenebilir ve performanslı bir sistemdir.

Uygulamalarımızda her zaman yapılacak işlerin hemen yapılmasına gerek duymayabiliriz. Bu gibi durumlarda RabbitMQ (veya benzeri yapıları) kullanarak, anında yapılmasına ihtiyaç duyulmayan işler bir kuyruk yapısına alınır. Sonrasında kuyrukta bulunan işler asenkron olarak alınarak işleme koyulur. Bu şekilde uygulamamızın trafiğini de boş yere bekletmemiş oluruz.

RabbitMQ ile ilgili bilmemiz gereken üç önemli terim var. Bunlar;

-   **Producer**: Mesajı gönderecek olan kaynak.

-   **Queue:** Mesajların sıraya alındığı kuyruk yapısı. Burada kuyruk yapısı FIFO (First In First Out) mantığı ile çalışır. Yani kuyruğa ilk giren ilk çıkar.

-   **Consumer: **Mesajı alacak olan, yani kuyruğu dinleyen yer.

Bu üç terim **Şekil 112** üzerinde gösterildiği gibi bir etkileşim halindedir \[Bkz.46\].

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image111.png" style="width:4.60833in;height:2.262in" />

Şekil 112

REDIS
-----

Remote Dictionary Server ifadesinin kısaltması olan Redis; kendisini daha çok veri yapısı sunucusu *(as a data structure server)* olarak konumlandırıyor. Redis aslen verileri bellekte tutan, açık kaynaklı bir NoSQL veri tabanıdır. Redis aslında sadece basit bir key-value sunucusu değildir. Onu diğer alternatiflerinden arasından en önemli farklardan birisi Redis’in yüksek seviye veri yapılarını saklama ve kullanma yeteneğidir.

Redis’in in memory bir veritabanı olduğundan bahsettik. Bu demek oluyorki redis verilerinizi RAM bellek üzerinde saklamaktır. Ancak isteğinize bağlı olarak verileri belirli zaman aralıklarıyla disk’e kaydedebilir. Bu sayede veri tutarlılığını da sağlamış oluyorsunuz. Redis’in verilerinizi bellekte tutmasının diğer bir avantajı okuma ve yazma işlemlerini mili saniyelere kadar düşürebilmesidir.

Redis aşağıdaki durumlarda kullanılabilir:

-   **Caching**: Temel mantığımız arka uçtaki veri tabanımızın veya uygulamamızın yükünü hafifleterek verilere ön bellekten daha maliyetsiz ve hızlı olarak ulaşmaktır. Redis ile örnek ön belleğe alma işlemlerinden bazılarını aşağıda listeledik;

<!-- -->

-   Veritabanı sorgusu sonuçlarını ön belleğe alma,

-   Kalıcı oturumları ön belleğe alma,

-   Web sayfasını ön belleğe alma

-   Resimler, dosyalar ve meta veriler gibi sık kullanılan nesneleri ön belleğe alma,

**Şekil 113** üzerinde caching mekanizması gösterilmektedir.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image112.png" style="width:4.43333in;height:1.70111in" />

Şekil 113

-   **Session Store:** Uygulamalarımızda gerek oturum bilgileri için gerekse de başka verilerimizi tutmak için sessionları oldukça yoğun kullanıyoruz. Bu noktada da Redis oturumlarımızı saklamak için iyi ve popüler bir alternatif olarak karşımıza çıkıyor. Redis ile kullanıcı profilleri, kimlik bilgileri, kullanıcıya özgü veriler vb. gibi session verilerini mili saniyelere varan hızlarda okuyabilmenize olanak sağlar. Ayrıca uygulama sunucularımızı bir yük dengeleyici arkasında alıp çokladığımızda da karşımıza çıkan session problemini, oturumları rediste tutarak çözebiliriz.

**Şekil 114** üzerinde session store mekanizması gösterilmektedir.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image113.png" style="width:4.36667in;height:1.90659in" />

Şekil 114

-   **Pub/Sub:** Redis 2.0'dan sürümünden itibaren Pub/Sub mesajlaşma paradigmasını desteklemektedir.

-   **Queues:** Projemizde ki bazı işlemler fazla zaman alırlar. Genelde bu tarz işleri bir kuyruğa atıp arka planda çalışmasını isteyebiliriz. Zaten halihazırda popüler birçok web framework’üne de kuyruklar entegre edilmiş haldedir. Özellikle iş kuyrukları için tercih edebileceğimiz birçok farklı alternatifimiz vardır (RabbitMQ,Amazon SQS vb). Bu tarz bir kuyruk sisteminde de kuyruktaki veriye hızlı ulaşım gibi nedenlerle redis tercih edilebilir \[Bkz.47\].

    1.  MEDIATR
        -------

[**MediatR**], açık kaynak kodlu bir proje ve [arabulucu tasarım (mediator pattern) modelinin] bir uygulamasıdır. Aracı tasarım deseni, bir nesne kümesinin nasıl iletişim kurduğunu denetler ve bu nesneler arasında yönetmeniz gereken bağımlılıkların sayısını azaltmaya yardımcı olur. Arabulucu tasarım düzeninde, nesneler birbirleriyle doğrudan iletişim kurmazlar, ancak arabulucu aracılığıyla iletişim kurarlar \[Bkz.48\].

MVC eylemleri, görünümü doldurmak için ihtiyaç duydukları veriler (sorgular) veya veritabanını güncelleştiren eylemler (komutlar) gerçekleştirmek için **Mediatr** kullanır.

**Mediatr**, bir sorgu veya komut mesajıyla uğraşmaktan sorumlu işleyiciler kavramına sahiptir. Bir işleyici, komut veya sorgu için gereken girdiyi içerecek belirli bir iletiyi işleyecek şekilde ayarlanmıştır. Bir sorgu mesajı genellikle sadece birkaç özelliğe, belki de sorgulanacak nesnenin kimliğine ihtiyaç duyar. Bir komut iletisi, modelin işleyici tarafından güncellenmesi gereken tüm özelliklerine sahip daha eksiksiz bir nesne içerebilir \[Bkz.49\].

MICROSOFT
---------

ASP.NET’de serverdan gelen yanıtları önbelleğe alarak bir istemcinin veya proxy 'nin bir Web sunucusunda yaptığı istek sayısını azaltır. Yanıt önbelleği ayrıca, Web sunucusunun yanıt oluşturmak için gerçekleştirdiği iş miktarını azaltır. Yanıt önbelleğe alma, istemci, ara sunucu ve ara yazılımının yanıtları nasıl önbellekte istediğinizi belirten üstbilgiler tarafından denetlenir.

Sennedjem framework’unde de önbelleğe alma işlemi Microsoft’a ait “Microsoft.Extensions.Caching.Memory” sınıfı kullanılmıştır.

ARKA PLANDA KULLANILAN PATTERNLER
=================================

Sennedjem framework’u yazılırken aşağıda bahsedilen yazılım metotlarından ya da patternlerinden faydalanılmıştır.

SOLID Prensipleri
-----------------

SOLID nesne yönelimli programlamada yazılan kodların daha anlaşılabilir, daha esnek, daha bakım yapılabilir ve daha test edilebilir olmasını sağlayan prensipler bütünüdür.

Solid prensipleri şu gibi durumlarda büyük önem kazanmaktadır:

-   **<span class="underline">Rijitlik:</span>** Bazı projelerde değişiklik yapmak çok zor hale gelebilir. Her bir değişiklik, çok yüksek efor ve dikkat gerektirecek hale gelebilir. Yapılan değişikler projenin her yerine temas edebilir ve bu da projenin tamamının değiştirilmesi demektir. Bazı durumlarda bu tip değişiklikler projenin kendisinden daha fazla zaman almaktadır.

-   **<span class="underline">Kırılganlık:</span>** Rijitlik ile aynı anlamda kullanılabilmektedir. Fakat rijitlikten farklı olarak, yapılan bir değişikliğin projenin diğer taraflarına nasıl bir etkisi olacağı bilinmediği zaman kullanılır. Yapılan değişiklikler projedeki diğer alanların hata almasına neden olabilir.

-   **<span class="underline">Yeniden kullanılabilirlik:</span>** İç içe geçmiş ve karmaşık kodlar birbirlerine çok bağımlıdır. Bu bağımlıklardan dolayı kodlar yeniden kullanıma açık değildir. Yeniden kullanım sayesinde eforlar düşer kod okunabilirliği artar, bakım yapılması kolaylaşır.

Yukarıdaki anlatılan problemlere çözüm olması için SOLID prensipleri oluşturulmuştur. Kısacası SOLID; projenin mimari tarafına çözümler üretmek için uygulanmaktadır.

### SINGLE RESPONSIBILITY PRENSİBİ

Oluşturulan bir sınıf sadece tek bir görev ile ilgilenmelidir yani sınıfların sadece bir görevi ve/veya sorumluluğu olmalıdır. Bir sınıf sadece bir işlemle ilgilenmelidir.

Örneğin; kullanıcı sınıfı sadece kullanıcıya ait temel özellikleri barındırmalıdır. Kullanıcı sınıfının veritabanına eklenmesi ayrı bir sınıfın görevidir. Bunun için UserDb sınıfı olmalıdır. Kullanıcının veritabanı işlemleri bu sınıfa aittir. Ayrıca kullanıcı db’ye eklendikten sonra veya eklenme anından oluşabilecek hataların yazıldığı tüm log işlemleri LogDb sınıfında tutulmalıdır. User sınıfı tek bir görev için kullanılmalıdır. O da Kullanıcıya ait bilgilerin tutulması olabilir.

### OPEN / CLOSED PRENSİBİ

Classlar gelişime açık değişmeye kapalı olmalıdır. Sınıflar genişletilebilir, ancak değiştirilemez olmalıdır. Detaylandıracak olursak, bir sınıfa yeni bir alan eklenebilmelidir. Fakat mevcut alanlar değiştirilmemelidir. Mevcut alanları kullanan başka sınıflar olabilir. Yapılan değişiklik, diğer sınıfları etkileyebilir.

Örneğin; User sınıfına ait kullanıcı tipini tuttuğumuz bir alan olsun. Bu kullanıcı tipine göre şifre kuralları belirlenmek istensin. Kullanıcı eğer mail ile kayıt olduysa, 8 karakterli bir şifre kuralı kullanılsın. Eğer Facebook veya google ile kayıt olmuşsa şifre kuralı olmasın. Bunu GetPasswordRule metodu bu kullanıcı tipine göre şekillensin. Fakat ileriki bir zamanda anonim olarak yorum yapmış kullanıcılar da veritabanına kayıt olsun isteyebiliriz. Bu tip kullanıcıların da şifreye ihtiyacı olmayacaktır. Bu sebeple facebook, google kullanıcılarının bulunduğu GetPasswordRule metodu içindeki if’e bir ekleme yapıp anonim kullanıcıların eklenmesi gerekmektedir. Bu ise mevcut metodumuz içinde değişiklik yapmamıza neden olacaktır. İleride bu değişiklilerin ne gibi bir sonucu olacağını öngöremeyiz. Bu sebeple bir sınıfı veya metodu değiştirmek istenmeyen sonuçlara neden olabilir. Çözümü ise, her kullanıcı tipi için ayrı bir sınıf oluşturmak gerekmektedir. Bu kullanıcı tipleri User sınıfını base class olarak kullanır. Her kullanıcı tipinin ayrı sınıfı olduğundan, bu kullanıcılara ayrı ayrı GetPasswordRule metodu koyulabilir.

### LISKOV SUBSTITUTION PRENSİBİ

Türetilmiş sınıflar, kendi temel sınıflarıyla değiştirilebilmelidir. Alt sınıflardan oluşan nesnelerin üst sınıfın nesneleri ile yer değiştirdikleri zaman, aynı davranışı sergilemesini beklemektir. Bir base class’tan türetilmiş nesnelerin bu base class’a ait tüm özellikleri kendi taşıması beklenir.

Örneklendirecek olursak Bird sınıfı oluşturalım. Bu bird sınıfına ait Fly() metodumuz olsun. Bu bird sınıfından türeyen Eagle Sınıfı Fly() metodunu sıkıntısızca kullanabilir. Fakat Penguin sınıfı oluşturduğumuzda, penguenler uçamadığı için Bird sınıfından türetilmemesi gerekir. Bunun yerine uçabilen kuşlar için ayrı bir base class oluşturulmalıdır. Bu base class yine Bird class’ından türetilebilir. Bu sayede iki adet base class’ımız olacak: Uçabilen kuşlar ve kuşlar için olmak üzere. Kartal uçabilen kuşları kendine base class olarak kullanacak, penguen ise sadece kuşlar base class’ını kullanacaktır. Burada unutulmaması gereken, uçabilen kuşların base class’ıda kuşlar sınıfıdır.

### INTERFACE SEGREGATION PRENSİBİ

Interface yani arayüzler olabildiğince küçük tutulmalıdır. Bu prensip sayesinde büyük interface’ler daha küçük parçalara bölünmektedir. Daha alt seviye sınıflar sadece kendi işlerine yarayan metodları kullanmalıdırlar. Eğer büyük arayüzlerden türetilirlerse, ihtiyaçları olmayan ve kullanmayacakları pek çok işlemi de kullanmak zorunda kalırlar.

### DEPENDENCY INVERSION PRENSİBİ

Bağımlılıkların azaltılması demektir. Sınıflar abstract(soyut) sınıflara bağı olmalı. Asla düz bir sınıf üzerinde işlem yapılmamalıdır. Bütün bağımlıklar soyutlamalar üzerinden yürütülmelidir. Bu soyutlmalar abstract metodlar veya interface’ler ile oluşturulabilir.

Örneğin, bir kullanıcı ve bu kullanıcıyı db’ye kaydeden iki sınıfımız olsun People ve PeopleDb adında, bu iki sınıf birbirine bağlı olduğu için sadece belli şartları sağlayan People sınıfı ile işlem yapmamız gerekecektir. Ama Admin’i db’ye kaydetmek istersek PeopleDb sınıfı People sınıfına bağlı olduğu içinbu işlemi gerçekleştiremeyeceğiz. Onun yerine People sınıfını bir interface’den türeterek, bu bağımlılıkları soyutlaştırabiliriz. Bu Sayede Employee ve Admin sınıflarımız bu interface üzerinden PeopleDb sınıfıyla işleme girebilir.

#### DEPENDENCY INJECTION

Yazılım projelerinde daima class lar ile çalışırız. Nesnelerimizi class lar içerisinde tanımlarız ve bunları bazı yerlerde **New**’leyerek kullanırız. Eğer bir class’ınızı bir yerde **New**’leyerek kullanıyorsanız bilin ki siz o class’ınıza bağımlısınız. Projede bir değişklik yapmak istediniz ve o **New’**leyerek kullandığınız classınız vardı ya onu değilde yerine daha iyi yazdığınız bir classı kullanmak istediniz. Komple projedeki kod yapınızı değiştirmeniz gerekecek ki buda solid prensiplerine aykırıdır. Solid’in bir prensibi derki eğer projeye yeni bir şey ekleyecekseniz ekleyeceğiniz bu şey diğer kodlarınızı etkilememelidir. Bağımlılıkları ortadan kaldırmayı **Dependency Injection** (DI) denilen teknik ile gerçekleştiriyoruz. DI’yı üç farklı şekilde kullanabiliyoruz. Bunlar; **Constructor Injection, Method Injection, Property Injection** ‘dır \[Bkz.20\].

ASPECT ORIENTED PROGRAMMING (AOP)
---------------------------------

Aspect Oriented Programming (AOP) ya da Cepheye Yönelik Programlama kod geliştiricilere matematiksel işlemler ve kural dışı durumlar gibi içinden çıkılamaz şekilde karışık işleri en iyi şekilde ayırma imkânı sağlayan bir modeldir.

Nesneye Yönelimli Programlama’nın ihtiyaçları doğrultusunda gelişen AOP, OOP (Object Oriented Programming)’nin yerini almak için değil, tamaksine OOP’nin eksik kaldığı noktaları tamamlamak için gelişmiştir

AOP birbiriyle kesişen ilgilerin (**Cross-Cutting Concerns**) ayrılması üzerinedir. Uygulama genelinde kullanılacak olan yapıları (logging, exception hand., cache,vb.) core tarafta yazdığımız koddan ayırarak bir çeşit ayrı küçük programcıklar şeklinde yazıp projede kullanmayı hedefler diyebiliriz.

Aspect-Oriented Programming’in Sağladıkları şunlardır:

-   İçi içe yazılmış ve sürekli tekrar eden kodlardan kurtulabiliyoruz,

-   Daha temiz ve anlaşılır kodlar yazabiliyoruz,

-   Yazmış olduğumuz kodları daha abstract hale getirerek modülerliğini arttırıyoruz,

-   Bakım ve geliştirme maliyetlerini azaltıyoruz,

-   Uygulamamızı daha yönetilebilir ve daha esnek hale getirebiliyoruz.

    1.  ### CROSS CUTTING CONCERNS (CCC)

Her projede, belli miktarda kod parçası, birden çok sınıf içinde veya modüller içerisinde kullanılmaktadır. Örneğin, Log tutmak için gereken kodlar, neredeyse tüm sınıflarda aynen kullanılmaktadır.

Bu tarz kodlardan dolayı, yazılan kodların re-usability (yeniden kullanılabilirlik), maintainability (bakımı) ve scalability (ölçeklenebilirlik) gibi özellikleri azalmaktadır. Örneğin, bir sınıf yarattıktan sonra o sınıfı, loglamanın ihtiyaç duyulmadığı yerde kullanmak istediğimizde, bu sınıfı değiştirmemiz gerekecektir. Benzer şekilde, loglama ile ilgili kodlar değiştiği zaman, bu kodları hangi sınıflarda kullandıysak, hepsini değiştirmemiz gerekecektir.

Bir sınıfın, sadece ana fonksiyonları gerçekleştirmesi gerekir. Loglama, validation, transaction gibi işlemler, sınıfın fonksiyonlarından değildir! Aspect Oriented Programlama loglama, validation, transaction gibi birçok sınıf tarafından ortak kullanılan cross cutting concerns özelliğe sahip işlemlerin, yazmış olduğumuz sınıflara eklenmeden kullanılmasını sağlamak için yol, yöntem sağlar. Burada asıl amaç benzer davranışlarla ilgilenen uygulama parçalarını ayrı modüller olarak ele almaktır. Böylece okuma, yönetim kolaylaşacak ve uygulama esneklik kazanacaktır.

**Şekil 115** üzerinde de gösterildiği gibi loglama, exception handling, security, caching, transaction bunların hepsi katman bağımsız parçalar, modüller, her katmanda birbirlerinden bağımsız şekilde kullanılabilirler.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image114.png" style="width:6.3in;height:4.49167in" />

Şekil 115

MODEL VİEW CONTROLLER PATTERN(MVC)
----------------------------------

MVC, Yazılım Mühendisliği’nde önemli bir yere sahip architectural patterns (yazılım mimari desenleri)’ın bir parçasıdır. MVC deseni, üç katmandan oluşmaktadır ve katmanları birbirinden bağımsız (birbirini etkilemeden) olarak çalışmaktadır. Bu sebeple çoğunlukla büyük çaplı projelerde projelerin yönetiminin ve kontrolünün daha rahat sağlanabilmesi için tercih edilmektedir. MVC ile geliştirilen projelerde projenin detaylarına göre birçok kişi eş zamanlı olarak kolaylıkla çalışabilmektedir.

### MODEL

Model, MVC’de projenin iş mantığının (business logic) oluşturulduğu bölümdür. İş mantığıyla beraber doğrulama (validation) ve veri erişim (data access) işlemleri de bu bölümde gerçekleştirilmektedir.

Model tek katmandan oluşabileceği gibi kendi içinde birden fazla katmandan da oluşabilir. İç yapılandırma projenin büyüklüğü ile yazılım geliştiricinin planlamasına kalmış bir durumdur. Eğer proje büyük çaplı ise modeli birden çok katmana ayırmak projenin yönetimi açısından faydalı olacaktır.

### VIEW

View, MVC’de projenin arayüzlerinin oluşturulduğu bölümdür. Bu bölümde projenin kullanıcılara sunulacak olan HTML dosyaları yer almaktadır. Projenin geliştirildiği yazılım dillerine göre dosya uzantıları da değişebilmektedir. Projelerin büyüklüğüne göre dikkat edilmesi gereken bir nokta ise, klasörlemedir. Eğer bir web projesi geliştiriyorsanız, projenin View’larının yer aldığı klasörlerinin hiyerarşisi, ilerleyen dönemlerde karmaşıklığa sebep olmaması için dikkatli yapılmalıdır.

View’ın bir görevi de kullanıcılardan alınan istekleri controller’a iletmektir.

### CONTROLLER

Controller, MVC’de projenin iç süreçlerini kontrol eden bölümdür. Bu bölümde View ile Model arasındaki bağlantı kurulur. Kullanıcılardan gelen istekler (request) Controller’larda değerlendirilir, isteğin detayına göre hangi işlemlerin yapılacağı ve kullanıcıya hangi View’ın döneceği (response) belirtilir.

### MVC YAŞAM DÖNGÜSÜ

**Şekil 116** üzerinde de gösterildiği gibi MVC’nin yaşam döngüsünü (çalışma prensibini) detaylıca resmedilmiştir.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image115.png" style="width:6.3in;height:0.7875in" />

Şekil 116

-   **HTTP Request:** Sizin her ASP.NET MVC uygulamasını görüntülemek istemeniz bir request(istek) tir.Bu istediğinizi HTTP üzerinden IIS tarafından alınır. Her yaptığınız istek Server tarafından bir yanıtla son bulması gerekir.

-   **Routing:** ASP.NET MVC uygulamasını her istek yaptığınızda, yaptığınız yanıt UrlRoutingModule HTTP Module tarafından durdurulur. UrlRoutingModule bir isteği durdurduğu zaman, gelen istek RouteTable’dan hangi Controller tarafından üstleneceğine karar verilir.

-   **Controller:** RouteTable’dan gelen route bilgisine göre Controller hangi Action’ı çalıştıracaksa o View çalıştırılır. View, Controller tarafından render edilmez. Controller tarafından geriye ViewResult döndürülür.

-   **ViewResult:** ViewResult, View’i render etmek için aktif View Engine’i çağırır.

-   **ViewEngine :** Bir CSHTML dosyayı oluşturduğunuzda içerisindeki script ve markuplar, Razor View Engin tarafından bazı ASP.NET API’lerini sayfalarınızı HTML’e çevirmek için kullanır.

-   **View:** View Engine tarafından HTML’e çevirilen kodlar kullanıcıya sunulur.

-   **Response:** HTTP üzerinden View kullanıcıya gösterilir.

    1.  OBJECT RELATIONAL MAPPING (ORM)
        -------------------------------

İlişkisel veri tabanı (RDBMS) ile nesneye yönelik programlanın (OO) arasında bir tür köprü özelliği gören ve ilişkisel veri tabanındaki bilgilerimizi yönetmek için, nesne modellerimizi kullandığımız bir tekniktir/metottur. *Basitçe* nesnelerimizi ilişkisel veri tabanındaki tablomuza bağlayan ve veri alış-verişini bizim için yapan bir tekniktir/metottur diyebiliriz*.* ORM tekniği belli bir programlama diline bağlı değildir ve her OO dilinde yazılabilir/kullanılabilir. Günümüzde kullanılan programlama dillerinde yazılmış birçok ORM kütüphaneleri vardır. Bunlara ORM araçları denir.

ORM araçlarının avantajları;

-   Nesneye yönelik programlama metodu sunuyor.

-   Yazılan kodun veri tabanı çeşitliliği ile bağımlılığı yoktur.

-   SQL/JDBC bilmemize ya da yazmamıza gerek olmadan çok kısa bir zamanda ve de çok az bir kod ile veri tabanına bağlı uygulama yazılabilir.

-   ORM araçlarının çoğu açık kaynak kodludur.

-   ORM araçları birçok kolaylık sağlar ve içinde bulundurduğu pek çok destek yardımı ile sık görülen sorunlara çözümler sunar. (polymorphism, caching, transaksiyon vs)

-   Çok daha iyi test edilebilir bir kod yazmamızı sağlar.

Özetleyecek olursak ORM araçları (Entity Framework, Nhibernate) veri tabanınızın uygulama tarafındaki nesne karşılığını yöneten framework olarak ele alabiliriz. Sennedjem framework’u üzerinde ORM teknolojisi için Entity Framework kullanılmıştır. Entity Framework mimarisinde temelde üç adet yaklaşım mevcuttur.

-   Code First

-   Database First

-   Model First

    1.  ### CODE FIRST YAKLAŞIMI

Sennedjem framework projesinde Code First yaklaşımı benimsenmiştir. Code First yaklaşımı veritabanı ile programlama dili arasında bağ kuran bir tekniktir. Projemizde veritabanı işlemlerinizi mümkün mertebe Visual Studio tarafında kod yazarak gerçekleştirmemizi sağlayan bir yaklaşımdır. Bu yaklaşım sayesinde veritabanı arayüzü ile yazılımcı arasında ilişki minimize edilmektedir. Code First yapısında programlama dilindeki “class” yapıları veritabanındaki “tablo” yapılarına, “property” yapıları ise veritabanındaki “kolon” yapılarına denk gelmektedir. Ayrıca Attribute’lar sayesinde veritabanı yapılarına Validationlar uygulanabilmekte ve kolonlara belirli şartlar veyahut kısıtlamalar koyulabilmektedir. En önemlisi ise projemizdeki modelin oto kontrolünü elimizde hissetmenize ve tam hakimiyetle istediğiniz gibi kullanmamıza olanak tanıyor.

DATA TRANSFER OBJECT (DTO)
--------------------------

Veri tablosundan veriyi aldınız ve ilgili modelle maplediniz. İlgili modelin veri tablosundan aldığı bilgiyle maplenebilmesi için veri tablosu kolonlarıyla, modelin propertyleri isim ve tip olarak eşleşmeli. Ancak siz bu veriyi modeldeki gibi direkt olarak programınızda kullanmak istemiyor olabilirsiniz. Örneğin veri tabanından çekilen veride isim, soyisim ayrı propertylerdedir. Sizin tek property olarak kullanmanız gerekir ya da iki farklı veri tablosundan maplediğiniz iki modelden gelen propertyleri harmanlayarak bir model oluşturmanız gerekebilir. İşte veri tabanından mapplenen modelleri uygulama içerisinde kullanacağınız modelle aktardığınızda bu modeller data transfe object(veri aktaım objesi) olarak adlandırılır. Adından anlaşılacağı üzere bu objeler katmanlar, birimler arasında sadece veri aktarımı için kullanılırlar.

REPOSITORY PATTERN
------------------

Nesneye yönelimli programlamanın amaçlarından biride benzer kodları tekrar tekrar yazmak yerine bir yere yazıp onu kullanmaktır. Yani benzer kodları tekrar yazmaktan bizi kurtararak hem projemizin kodunun anlaşılır olması ve zamandan tasarruf etmemize neden olur.

Repository temel olarak veritabanı sorgulama işlemlerinin bir merkezden yapılmasını sağlayarak iş katmanına bu işlerin taşınmasını önler bu şekilde sorgu ve kod tekrarına engel olmuş olur. Yani asıl amaç veri işlem ve sorgulamaların tekrarlardan kaçınılarak merkezi bir yapıya çekilmesidir. Bu sayede veritabanı işlemlerimizi tekrar ve tekrar iş katmanı içinde yazmak durumunun da kalmaktan uzak dururuz.

Repository tasarım kalıbının ilk ve en önemli amacı budur, bunun yanında yukarıdaki tanıma ek olarak repository tasarım kalıbı, programınızda asıl işi yapan bölümler ile veriye erişen bölümlerin birbirinden soyutlanması mantığını da getirmiştir. Yani veri katmanı ve bu katmanı kullanan iş katmanı arasında bir arabirim olarak yer alır ve bu iki katman arasında soyutlama görevi de üstlenir.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image116.png" style="width:5.42338in;height:3.86667in" />

Şekil 117

**Şekil 117** repository kullanımının ve araya katmanlar koymanın bize nasıl modüler bir yapı sunduğunu ortaya koymaktadır. En soldaki kısım repository kullanılmadığı durumlarda doğrudan veritabanına dbcontext aracılığı ile erişilmesini göstermekte. Sağdaki kısımda ise Unit Of Work pattern kullanılarak katmanlarla ayrılan EF ve Controller bölümlerinin arasına istenildiği anda gerçek repository değil bir moc repository yerleştirme sayesinde test edilebilirliğin artması görülebilmektedir.

Repository tanım gereği objeler içeren bir collection yapısındadır. Bu objeler memory’de tutulur ve objelere erişmek için collection nesnesinde kullandığımız bazı ortak metodları kullanırız.

Unit of work, bir transaction tarafından etkilenen nesnelerin listesini tutar ve değişikliklerin yazılması ile eşzamanlılık sorunlarının çözümünü koordine eder.

COMMAND QUERY RESPONSIBILITY SEGREGATION
----------------------------------------

Command Query Repository Segregation (CQRS- Komut ve Sorgu Sorumluluklarının Ayrışması) pattern’inin altındaki ana fikir;

-   **Bir method objenin durumunu değiştirmelidir ya da geriye bir sonuç dönmelidir fakat her ikisini birden değil’**dir.

**CQS (Command Query Seperation) göre metotlar ikiye ayrılmalıdır:**

-   **Commands:** Objenin veya sistemin durumunu değiştirir.

-   **Queries:** Sadece sonucu geriye döner herhangi bir objenin veya sistemin durumunu değiştirmez.

Bakıldığında CQS bize method’ların ne yapıp ne yapmadığını anlamamızı sağlıyor. Bu durumda eğer bir dönüş değeri varsa nesnenin durumunu değiştiremez. Eğer nesnenin durumunu değiştiriyorsa, dönüş değeri void olmalıdır. Böylelikle nesneleri daha kolay ele alabilmemizi ve kodumuzun daha readable (okunabilir), structured (yapılandırılmış) ve reusable (tekrar kullanılabilir) olmasını sağlıyor.

**CQRS** ise **CQS‘**in bir uzantısı olarak kabul edilir. **CQRS**‘in tanımı **CQS** ile aynıdır fakat ikisi tamamen ayrı patternlerdir. Aralarındaki temel farklılık ise **CQRS** içinde nesneler, **Commands** ve **Queries** olmak üzere **iki farklı nesne** olarak application level’ında ele alınırlar.

Aşağıda verilen durumlarda CQRS kullanılabilir:

-   Geniş ve birçok katılımcının olduğu verilerde çok kullanıcılı sistemlerde, kompleks ve her zaman değişen iş kurallarının olduğu durumlarda kullanılabilir.

-   CQRS ile read ve write işlemleri üzerinde harika performanslar elde edilebilir, bu işlemler optimize edilerek istenirse farklı veritabanlarına da bölünebilir.

-   CQRS altyapısal işlemlerde bizi karmaşık domain logic işlemlerinden kurtulmamızı sağlar.

-   CQRS geliştirme aşamalarını da farklı takımlara bölebilmemizi sağlar ve böylelikle her takım domain logic üzerinde çalışabilir hale gelir.

**Şekil 118** üzerinde klasik N-Layer mimarisinin diyagramını gösterirken **Şekil 119** üzerinde ise klasik N-katmanlı yapımızı geliştirmek için yapımızı CQS olarak değiştirmek istersek, business logic kısmındaki tiplerimizi ***Command*** ve **Query** tipleri olarak basitçe ayırmamız gerektiği gösterilmektedir.

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image117.png" style="width:6.3in;height:2.51319in" />

Şekil 118

<img src="https://github.com/keremvaris/Sennedjem/blob/master/media/image118.png" style="width:6.3in;height:2.57222in" />

Şekil 119

REFERANSLAR
===========

1.  <https://www.udemy.com/user/engindemiro/>

2.  <https://docs.microsoft.com/tr-tr/aspnet/web-api/overview/data/using-web-api-with-entity-framework/part-5>

3.  <https://www.bayramucuncu.com/repository-pattern-nedir/>

4.  <https://lbozan.blogspot.com/2016/04/entity-framework-nedir-acklamalar.html>

5.  <https://medium.com/kodcular/katmanl%C4%B1-mimari-9fb34ef8c376>

6.  <https://www.bayramucuncu.com/entityframework-6-ve-postgresql-kullanimi/>

7.  <https://medium.com/bulutfon-blog/nuget-nedir-e359991a44e6>

8.  <https://wmaraci.com/nedir/postgresql>

9.  <https://www.gokhan-gokalp.com/kodlama-yaparken-dikkat-edilmesi-gereken-bazi-performans-ve-optimizasyon-teknikleri/>

10. <https://medium.com/@sezertanriverdi/aspect-oriented-programming-aop-k%C4%B1sa-bak%C4%B1%C5%9F-e1f13193de4b>

11. <https://medium.com/pirilab/soli%CC%87d-prensipleri-2-ec74fdf46964>

12. <https://help.salesforce.com/articleView?id=fields_defining_field_validation_rules.htm&type=5>

13. <https://fluentvalidation.net/>

14. <https://docs.microsoft.com/tr-tr/ef/#pivot=entityfmwk&panel=entityfmwk1>

15. <https://www.npgsql.org/doc/index.html>

16. <https://autofaccn.readthedocs.io/en/latest/>

17. <https://github.com/jbogard/MediatR/wiki>

18. <https://www.gencayyildiz.com/blog/asp-net-mvc-web-api-nedir-nasil-olusturulur/>

19. <https://docs.microsoft.com/tr-tr/aspnet/core/web-api/?view=aspnetcore-3.1>

20. <https://www.muratoner.net/csharp/dependency-injection-nedir-neden-kullaniriz>

21. <https://medium.com/@enginunal/repository-ve-unit-of-work-tasar%C4%B1m-kal%C4%B1b%C4%B1-ve-uygulanmas%C4%B1-9d471d617a9d>

22. <https://www.gokhan-gokalp.com/cqrs-command-query-responsibility-segregation-nedir/>

23. <https://autofaccn.readthedocs.io/en/latest/>

24. <http://www.canertosuner.com/post/ioc-container-nedir-ne-ise-yarar>

25. <http://www.borakasmer.com/autofac-ile-asp-net-mvcde-dependency-injection/>

26. <https://www.entityframeworktutorial.net/what-is-entityframework.aspx>

27. <https://medium.com/t%C3%BCrkiye/entity-framework-nedir-bff3943bec72>

28. <https://docs.microsoft.com/tr-tr/ef/ef6/>

29. <https://schneide.blog/2017/09/26/using-postgresql-with-entity-framework/>

30. <https://www.bayramucuncu.com/entityframework-6-ve-postgresql-kullanimi/>

31. <https://www.npgsql.org/doc/index.html>

32. <https://www.npgsql.org/efcore/index.html>

33. <https://www.npgsql.org/ef6/index.html>

34. <https://firatsevindik.com/net-fluent-validation/>

35. <https://docs.fluentvalidation.net/en/latest/>

36. <https://kodedu.com/2018/10/swagger-nedir-neden-kullanilir/>

37. <http://koraypeker.com/2019/02/09/api-dokumantasyon-onemi-ve-swagger/>

38. <https://peakup.org/blog/swashbuckle-web-api-swagger-openapi-tanimi/>

39. <https://docs.microsoft.com/tr-tr/aspnet/core/tutorials/getting-started-with-swashbuckle?view=aspnetcore-3.1&tabs=visual-studio>

40. <https://medium.com/@tugrulbayrak/jwt-json-web-tokens-nedir-nasil-calisir-5ca6ebc1584a>

41. <https://kodedu.com/2017/03/jwt-json-web-tokens-nedir-ne-ise-yarar/>

42. <https://medium.com/bili%C5%9Fim-hareketi/json-web-tokens-jwt-nedir-4d10c7e692f4>

43. <https://berkarat.com/nlog-kullanimi/>

44. <https://www.buraksenyurt.com/post/Log4Nete28099-i-Tanc4b1yalc4b1m>

45. <http://sinanbir.com/net-nlog-kullanimi-error-logging/>

46. <https://medium.com/@havva.gercek/net-ile-rabbitmq-kullan%C4%B1m%C4%B1-7183678a098b>

47. <https://medium.com/kodcular/redis-nedir-b9f4dad5ce69>

48. <https://www.infoworld.com/article/3393974/how-to-use-mediatr-in-aspnet-core.html>

49. <https://www.stevejgordon.co.uk/cqrs-using-mediatr-asp-net-core>

  [1. GİRİŞ 3]: #gi̇ri̇ş
  [1.1. AMAÇ 3]: #amaç
  [1.2. KAPSAM 3]: #kapsam
  [2. FRAMEWORK KATMANLARI ve FONKSİYON TANITIMLARI 4]: #framework-katmanlari-ve-fonksi̇yon-tanitimlari
  [2.1. ENTITIES KATMANI 4]: #entities-katmani
  [2.1.1. CONCRETE KLASÖRÜ 4]: #concrete-klasörü
  [2.1.2. DTOS KLASÖRÜ 6]: #dtos-klasörü
  [2.2. DATA ACCESS KATMANI 8]: #data-access-katmani
  [2.2.1. ABSTRACT KLASÖRÜ 8]: #abstract-klasörü
  [2.2.2. CONCRETE KLASÖRÜ 9]: #concrete-klasörü-1
  [2.2.3. MIGRATIONS KLASÖRÜ 14]: #migrations-klasörü
  [2.3. BUSINESS KATMANI 15]: #business-katmani
  [2.3.1. BUSINESS ASPECTS KLASÖRÜ 15]: #business-aspects-klasörü
  [2.3.2. CONSTANTS KLASÖRÜ 17]: #constants-klasörü
  [2.3.3. DEPENDENCY RESOLVERS KLASÖRÜ 18]: #dependency-resolvers-klasörü
  [2.3.4. HANDLERS KLASÖRÜ 20]: #handlers-klasörü
  [2.3.5. VALIDATIONRULES KLASÖRÜ 40]: #validationrules-klasörü
  [2.4. WEB API 43]: #web-api
  [2.4.1. CONTROLLERS 43]: #controllers
  [2.4.2. PROGRAM.CS SINIFI 58]: #program.cs-sinifi
  [2.4.3. STARTUP.CS SINIFI 59]: #startup.cs-sinifi
  [3. KULLANILAN TEKNOLOJİLER 61]: #kullanilan-teknoloji̇ler
  [3.1. AUTOFAC 61]: #autofac
  [3.2. ENTITY FRAMEWORK 61]: #entity-framework
  [3.3. NPGSQL 63]: #npgsql
  [3.4. FLUENT VALIDATION 63]: #fluent-validation
  [3.5. SWAGGER 64]: #swagger
  [3.5.1. SWASHBUCKLE 64]: #swashbuckle
  [3.6. JWT 65]: #jwt
  [3.7. NLOG 66]: #nlog
  [3.8. LOG4NET 67]: #log4net
  [3.9. RABBITMQ 68]: #rabbitmq
  [3.10. REDIS 68]: #redis
  [3.11. MEDIATR 70]: #mediatr
  [3.12. MICROSOFT 70]: #microsoft
  [4. ARKA PLANDA KULLANILAN PATTERNLER 71]: #arka-planda-kullanilan-patternler
  [4.1. SOLID Prensipleri 71]: #solid-prensipleri
  [4.1.1. SINGLE RESPONSIBILITY PRENSİBİ 71]: #single-responsibility-prensi̇bi̇
  [4.1.2. OPEN / CLOSED PRENSİBİ 71]: #open-closed-prensi̇bi̇
  [4.1.3. LISKOV SUBSTITUTION PRENSİBİ 72]: #liskov-substitution-prensi̇bi̇
  [4.1.4. INTERFACE SEGREGATION PRENSİBİ 72]: #interface-segregation-prensi̇bi̇
  [4.1.5. DEPENDENCY INVERSION PRENSİBİ 72]: #dependency-inversion-prensi̇bi̇
  [4.2. ASPECT ORIENTED PROGRAMMING (AOP) 73]: #aspect-oriented-programming-aop
  [4.2.1. CROSS CUTTING CONCERNS (CCC) 73]: #cross-cutting-concerns-ccc
  [4.3. MODEL VİEW CONTROLLER PATTERN(MVC) 74]: #model-vi̇ew-controller-patternmvc
  [4.3.1. MODEL 75]: #model
  [4.3.2. VIEW 75]: #view
  [4.3.3. CONTROLLER 75]: #controller
  [4.3.4. MVC YAŞAM DÖNGÜSÜ 75]: #mvc-yaşam-döngüsü
  [4.4. OBJECT RELATIONAL MAPPING (ORM) 76]: #object-relational-mapping-orm
  [4.4.1. CODE FIRST YAKLAŞIMI 76]: #code-first-yaklaşimi
  [4.5. DATA TRANSFER OBJECT (DTO) 76]: #data-transfer-object-dto
  [4.6. REPOSITORY PATTERN 77]: #repository-pattern
  [4.7. COMMAND QUERY RESPONSIBILITY SEGREGATION 78]: #command-query-responsibility-segregation
  [5. REFERANSLAR 80]: #referanslar
  [aspectler]: #aspectler
  [Öznitelik Yönlendirme Gereksinimi]: https://docs.microsoft.com/tr-tr/aspnet/core/web-api/?view=aspnetcore-3.1#attribute-routing-requirement
  [Otomatik HTTP 400 Yanıtları]: https://docs.microsoft.com/tr-tr/aspnet/core/web-api/?view=aspnetcore-3.1#automatic-http-400-responses
  [Bağlama kaynak parametresi çıkarımı]: https://docs.microsoft.com/tr-tr/aspnet/core/web-api/?view=aspnetcore-3.1#binding-source-parameter-inference
  [Multipart/form-veri isteği çıkarımı]: https://docs.microsoft.com/tr-tr/aspnet/core/web-api/?view=aspnetcore-3.1#multipartform-data-request-inference
  [Hata durum kodları için sorun ayrıntıları]: https://docs.microsoft.com/tr-tr/aspnet/core/web-api/?view=aspnetcore-3.1#problem-details-for-error-status-codes
  [ApiController]: #ApiController
  [CORS]: https://developer.mozilla.org/en-US/docs/Glossary/CORS
  [HTTP]: https://developer.mozilla.org/tr/docs/Glossary/HTTP
  [ORM (Object Reletional Mapping) çerçevesidir]: https://en.wikipedia.org/wiki/Object-relational_mapping
  [Entity Framework'tür]: https://msdn.microsoft.com/en-us/library/aa937723(v=vs.113).aspx
  [PostgreSQL'dir]: https://www.postgresql.org/
  [Npgsql]: http://npgsql.projects.pgfoundry.org/
  [OpenAPI]: https://swagger.io/specification/
  [**Swashbuckle**]: https://www.nuget.org/packages/Swashbuckle/
  [RFC7519]: https://tools.ietf.org/html/rfc7519
  [**MediatR**]: https://github.com/jbogard/MediatR
  [arabulucu tasarım (mediator pattern) modelinin]: https://www.dofactory.com/net/mediator-design-pattern

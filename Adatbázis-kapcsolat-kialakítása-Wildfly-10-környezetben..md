# Az alkalmazás összekötése MySQL adatbázissal.

JNDI neve: java:/boozePalMySQL
A Wildfly-ban mielőtt használni szeretnéd be kell állítani egy datasource-t illetve hozzá kell adni a MySQL drivert a standalone.xml-hez.
A MySQL connectort be kell másolnod a modules\system\layers\base\com\mysql\main mappába amelyhez csatolni kell egy module.xml fájlt aminek a következőket kell tartalmaznia:
```
 <module xmlns="urn:jboss:module:1.3" name="com.mysql">
         <resources>
         <resource-root path="mysql-connector-java-5.1.38.jar"/>
     </resources>
      <dependencies>
       <module name="javax.api"/>
    </dependencies>
 </module>
```
Ezután a standalone.xml-ben a datasource hozzáadása.
DataSource:
```
 <datasource jta="true" jndi-name="java:/boozePalMySQL" pool-name="boozePalMySQL" enabled="true" use-ccm="true">
    <connection-url>jdbc:mysql://localhost:3306/boozepal</connection-url>
    <driver-class>com.mysql.jdbc.Driver</driver-class>
    <driver>mysql</driver>
    <security>
       <user-name></user-name>
       <password></password>
    </security>
    <validation>
    <valid-connection-checker class-name="org.jboss.jca.adapters.jdbc.extensions.mysql.MySQLValidConnectionChecker"/>
    <background-validation>true</background-validation>
    <exception-sorter class-name="org.jboss.jca.adapters.jdbc.extensions.mysql.MySQLExceptionSorter"/>
     </validation>
</datasource>
```
<drivers> tagen belül pedig miután a MySQL driver hozzá van adva a Wildfly modules mappájában a megfelelő helyre (modules\system\layers\base\com\mysql\main):
```
<driver name="mysql" module="com.mysql">
   <xa-datasource-class>com.mysql.jdbc.jdbc2.optional.MysqlXADataSource</xa-datasource-class>
</driver>
```
Az alkalmazás alapból a MySQL-es data source-t fogja használni, a Spring Data JPA tesztekhez pedig egy In memory H2 db-t.
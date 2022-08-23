# 《一本小小的MyBatis源码分析书》读书笔记

## Chapter 1 MyBatis入门

### MyBatis是什么

MyBatis的前身是iBatis，iBatis是Apache软件基金会下的一个开源项目，2010年该项目从Apache基金会迁出，并改名为MyBatis。

MyBatis是一种半自动化的Java持久层框架，它通过注解或XML的方式将对象和SQL关联起来。之所以是半自动的，是与Hibernate等一些可自动生成SQL的ORM框架相比，MyBatis需要用户自己维护SQL。虽然维护SQL的工作比较繁琐，但也有好处，比如我们可以控制SQL的执行逻辑，对语句进行性能优化，而不用像ORM框架那样对底层执行sql不能自由控制。

### 为什么使用MyBatis

为什么使用MyBatis，最好的解释就是比较一下不同的数据库访问方式的差异，大家就能发现各种方式的优缺点，从而能根据不同场景选择不同的访问方式。

#### 准备工作

在mysql中创建名为"mybatis_demo"的数据库，并创建一个名为article的表：

```mysql
CREATE DATABASE IF NOT EXISTS mybatis_demo DEFAULT CHARSET utf8mb4 COLLATE utf8mb4_general_ci;
CREATE TABLE IF NOT EXISTS mybatis_demo.`article` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `title` varchar(100) DEFAULT NULL,
  `author` varchar(100) DEFAULT NULL,
  `content` text,
  `create_time` datetime DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=2 DEFAULT CHARSET=utf8mb4;

-- 插入数据
INSERT INTO mybatis_demo.article
(id, title, author, content, create_time)
VALUES(1, 'title1', 'phenix', 'demo...', '2022-08-15 01:02:00.000');
```

创建maven项目，pom依赖如下：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.phenix</groupId>
    <artifactId>MybatisLearn</artifactId>
    <version>1.0-SNAPSHOT</version>

    <properties>
        <maven.compiler.source>8</maven.compiler.source>
        <maven.compiler.target>8</maven.compiler.target>
        <spring.version>5.3.20</spring.version>
    </properties>

    <dependencies>

        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <version>RELEASE</version>
            <scope>compile</scope>
        </dependency>

        <dependency>
            <groupId>org.apache.commons</groupId>
            <artifactId>commons-lang3</artifactId>
            <version>3.12.0</version>
        </dependency>

        <dependency>
            <groupId>mysql</groupId>
            <artifactId>mysql-connector-java</artifactId>
            <version>8.0.27</version>
        </dependency>

        <dependency>
            <groupId>org.mybatis</groupId>
            <artifactId>mybatis</artifactId>
            <version>3.5.6</version>
        </dependency>

        <dependency>
            <groupId>junit</groupId>
            <artifactId>junit</artifactId>
            <version>RELEASE</version>
            <scope>test</scope>
        </dependency>

        <!-- spring jdbc start -->
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-core</artifactId>
            <version>${spring.version}</version>
        </dependency>
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-jdbc</artifactId>
            <version>${spring.version}</version>
        </dependency>
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-tx</artifactId>
            <version>${spring.version}</version>
        </dependency>
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-test</artifactId>
            <version>${spring.version}</version>
        </dependency>
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-context</artifactId>
            <version>${spring.version}</version>
        </dependency>
        <!-- spring jdbc end -->

        <!-- 添加hibernate的依赖 start -->
        <!-- 添加Hibernate依赖，需要使用5.2及以上版本，否则不支持LocalDateTime -->
        <dependency>
            <groupId>org.hibernate</groupId>
            <artifactId>hibernate-core</artifactId>
            <version>5.5.4.Final</version>
        </dependency>
        <!-- 添加C3P0依赖，用于手动配置Hibernate的连接池-->
<!--        <dependency>-->
<!--            <groupId>org.hibernate</groupId>-->
<!--            <artifactId>hibernate-c3p0</artifactId>-->
<!--            <version>5.2.16.Final</version>-->
<!--        </dependency>-->
        <!-- 5.1及以下版本支持LocalDateTime的依赖 -->
        <!--        <dependency>-->
        <!--            <groupId>org.hibernate</groupId>-->
        <!--            <artifactId>hibernate-java8</artifactId>-->
        <!--            <version>5.1.2.Final</version>-->
        <!--        </dependency>-->
        <!-- 添加hibernate的依赖 end -->
    </dependencies>
</project>
```

java代码中，为article创建对象Article：

```java
@Data
@NoArgsConstructor
@AllArgsConstructor
@Builder
@ToString
public class Article {
    private Integer id;
    private String title;
    private String author;
    private String content;
    private LocalDateTime createTime;
}
```

#### 使用MyBatis访问数据库

+ 创建mybatis-access-1目录，新增mybaits-config.xml，该文件配置了数据库、SQL脚本相关信息：

```xml
<?xml version="1.0" encoding="utf-8"?>
<!DOCTYPE configuration PUBLIC "-//mybatis.org//DTD Config 3.0//EN"
        "http://mybatis.org/dtd/mybatis-3-config.dtd">
<configuration>
    <!-- 数据库连接信息配置在jdbc.properties -->
    <properties resource="jdbc.properties"/>
    <typeAliases>
        <typeAlias alias="Article"
                   type="com.phenix.learn.mybatis.model.Article"/>
        <!--        <typeAlias alias="Author" type="xyz.coolblog.model.AuthorDO"/>-->
    </typeAliases>
    <environments default="development">
        <environment id="development">
            <transactionManager type="JDBC"/>
            <dataSource type="POOLED">
                <property name="driver" value="${jdbc.driver}"/>
                <property name="url" value="${jdbc.url}"/>
                <property name="username" value="${jdbc.username}"/>
                <property name="password" value="${jdbc.password}"/>
            </dataSource>
        </environment>
    </environments>
    <mappers>
        <!-- sql文件扫描路径 -->
        <mapper resource="mybatis-access-1/ArticleMapper.xml"/>
    </mappers>
</configuration>
```

+ jdbc.properties配置了数据库连接信息

```properties
jdbc.driver=com.mysql.cj.jdbc.Driver
jdbc.url=jdbc:mysql://localhost:3306/mybatis_demo?useUnicode=true
jdbc.username=root
jdbc.password=******
```

+ java代码加入一个ArticleDao接口

```java
public interface ArticleDao {
    List<Article> findByAuthorAndCreateTime(@Param("author") String author,
        @Param("createTime") String createTime);
}
```

+ 创建ArticleDao接口对应的ArticleMapper.xml，放在mybatis-access-1目录下

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.phenix.learn.mybatis.dao.ArticleDao">
    <select id="findByAuthorAndCreateTime" resultType="com.phenix.learn.mybatis.model.Article">
        SELECT
            `id`, `title`, `author`, `content`, `create_time` as createTime
        FROM
            `article`
        WHERE
            `author` = #{author} AND `create_time` > #{createTime}
    </select>
</mapper>
```

+ 到此，mybatis相关的配置和sql语句都已经写完，下面就来访问数据库

```java
public class MybatisTest {
    private SqlSessionFactory sqlSessionFactory;

    @Before
    public void before() throws IOException {
        String resource = "mybatis-access-1/mybatis-config.xml";
        InputStream inputStream = Resources.getResourceAsStream(resource);
        sqlSessionFactory = new
                SqlSessionFactoryBuilder().build(inputStream);
        inputStream.close();
    }

    @Test
    public void testMyBatisAccessDb(){
        SqlSession session = sqlSessionFactory.openSession();
        try {
            ArticleDao articleDao = session.getMapper(ArticleDao.class);
            List<Article> articles = articleDao.
                    findByAuthorAndCreateTime("phenix", "2022-08-10");
            System.out.println(articles.toString());
        } finally {
            session.commit();
            session.close();
        }
    }
}
```

#### 使用JDBC访问数据库

jdbc访问数据库，首先建立数据库连接，然后执行sql语句，再获取sql语句处理结果

```java
public class JDBCTest {
    @Test
    public void testJdbcAccessDb() {
        String connUrl = "jdbc:mysql://localhost:3306/mybatis_demo?useUnicode=true&characterEncoding=utf8&useSSL=false&user=root&password=******";
        try {
            //1、导入驱动jar包
            //2、注册驱动
            Class.forName("com.mysql.cj.jdbc.Driver");
            Connection conn = DriverManager.getConnection(connUrl);
            String author = "phenix";
            String date = "2022-08-10";
            String sql = String.format(Locale.ENGLISH, "SELECT" +
                " `id`, `title`, `author`, `content`, `create_time` FROM `article` WHERE" +
                " `author` = '%s' AND `create_time` > '%s'", author, date);
            Statement stm = conn.createStatement();
            ResultSet resultSet = stm.executeQuery(sql);
            List<Article> articles = new ArrayList<>(resultSet.getRow());
            while (resultSet.next()) {
                Timestamp createTimestamp = resultSet.getTimestamp("create_time");
                Article article = Article.builder().id(resultSet.getInt("id"))
                .author(resultSet.getString("author"))
                .content(resultSet.getString("content"))
                .title(resultSet.getString("title"))
                    // ZoneId.of("UTC+8")
                .createTime(createTimestamp != null ? LocalDateTime.ofInstant(createTimestamp.toInstant(), ZoneId.systemDefault()) : null)
                .build();
                articles.add(article);
            }
            articles.forEach(System.out::println);
        } catch (SQLException | ClassNotFoundException ex) {
            ex.printStackTrace();
        }
    }


    @Test
    public void testJdbcByPreparedStatement() {
        String connUrl = "jdbc:mysql://localhost:3306/mybatis_demo?useUnicode=true&characterEncoding=utf8&useSSL=false&user=root&password=******";
        try {
            //1、导入驱动jar包
            //2、注册驱动
            Class.forName("com.mysql.cj.jdbc.Driver");
            Connection conn = DriverManager.getConnection(connUrl);
            String sql = "SELECT  `id`, `title`, `author`, `content`, `create_time` FROM `article`" +
                " WHERE `author` = ? AND `create_time` > ?";
            PreparedStatement ps = conn.prepareStatement(sql);
            ps.setString(1, "phenix");
            ps.setString(2, "2022-08-10");
            ResultSet resultSet = ps.executeQuery();
            List<Article> articles = new ArrayList<>(resultSet.getRow());
            while (resultSet.next()) {
                Timestamp createTimestamp = resultSet.getTimestamp("create_time");
                Article article = Article.builder().id(resultSet.getInt("id"))
                    .author(resultSet.getString("author"))
                    .content(resultSet.getString("content"))
                    .title(resultSet.getString("title"))
                    // ZoneId.of("UTC+8")
                    .createTime(createTimestamp != null ? LocalDateTime.ofInstant(createTimestamp.toInstant(), ZoneId.systemDefault()) : null)
                    .build();
                articles.add(article);
            }
            articles.forEach(System.out::println);
        } catch (SQLException | ClassNotFoundException ex) {
            ex.printStackTrace();
        }
    }
}
```

从上面的代码可以看出JDBC访问数据库的几个问题：

1、手动加载数据库驱动；

2、SQL语句采用拼接的方式，容易发生错误（当然可以使用PreparedStatement的占位符方式防止这个问题）；

3、SQL语句写在java代码中，如果需要修改SQL，则需要重新编译java文件，再打包部署；同时，SQL和JAVA代码混合在一起，维护成本高；

4、用户需要手动处理SQL执行结果、受检异常、释放数据库连接资源。

JDBC的使用问题确实不少，但如果项目比较小，还是可以使用JDBC的，没必要如MyBatis一般搞一堆配置。

**MyBatis VS JDBC**
        与 JDBC 相比， MyBatis 缺点比较明显，它的配置比较多，特别是 SQL 映射文件。如果一个大型项目中有几十上百个 Dao 接口，就需要有同等数量的 SQL 映射文件，这些映射文件需要用户自行维护。不过与 JDBC 相比，维护映射文件不是什么大问题。不然如果把同等数量的 SQL 像 JDBC 那样写在代码中，那维护的代价才叫大， 出错的可能性也会增大。除了配置文件的问题，大家会发现使用 MyBatis 访问数据库好像过程也很繁琐啊。它的步骤大致如下：

1. 读取配置文件
2. 创建 SqlSessionFactoryBuilder 对象
3. 通过 SqlSessionFactoryBuilder 对象创建 SqlSessionFactory
4. 通过 SqlSessionFactory 创建 SqlSession
5. 为 Dao 接口生成代理类
6. 调用接口方法访问数据库 

​        如果每次执行一个 SQL 要简历如上几步步骤，那和 JDBC 比较起来，也就没什优势了。好在，事实并非如此。 SqlSessionFactoryBuilder 和 SqlSessionFactory 以及 SqlSession 等对象的作用域和生命周期是不一样的，这一点在 MyBatis 官方文档中有所说明。SqlSessionFactoryBuilder 对 象 用 于 构 建 SqlSessionFactory ， 只 要 构 建 好 ，SqlSessionFactoryBuilder 对象就可以丢弃了。 SqlSessionFactory 是一个工厂类，一旦被创建就应该在应用运行期间一直存在，不应该丢弃或重建。 SqlSession 不是线程安全的，所以不应被多线程共享。官方推荐的使用方式是有按需创建，用完即销毁。因此，以上步骤中，第
1、 2 和第 3 步只需执行一次。第 4 和第 5 步需要进行多次创建。至于第 6 步，这一步是必须的。 相比之下， MyBatis 访问数据库的步骤要比 JDBC 简练不少。 同时，使用 MyBatis 无需处理受检异常，比如 SQLException。另外，把 SQL 写在配置文件中，进行集中管理，利于维护。同时将 SQL 从代码中剥离，在提高代码的可读性的同时，也避免了拼接 SQL 可能会导致的错误。除了上面所说这些， MyBatis 会将查询结果映射为相应的对象，无需用户自行处理 ResultSet。

​        总的来说， MyBatis 在易用性上要比 JDBC 好太多。不过这里拿 MyBatis 和 JDBC 进行对比并不太合适。JDBC作为 Java 平台的数据库访问规范，它仅提供一种访问数据库的能力。至于使用者觉得 JDBC 流程繁琐，还要自行处理异常等问题，这些还真不怪 JDBC。比如SQLException 这个异常， JDBC 没法处理，也不应该处理，抛给调用者处理也是理所应当。至于繁杂的步骤，这仅是从使用者的角度考虑的，从 JDBC 的角度来说，这里的每个步骤对于完成一个数据访问请求来说都是必须的。至于 MyBatis，它是构建在 JDBC 技术之上的，对访问数据库的操作进行了简化，方便用户使用。综上所述， JDBC 可看做是一种基础服务，MyBatis 则是构建在基础服务之上的框架，它们的目标是不同的。  

#### 使用SpringJDBC访问数据库

SpringJDBC是对JDBC一层比较薄的封装，提升了不少易用性。

resource目录的下新增spring-jdbc-access/spring-jdbc-config.xml，内容如下：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:context="http://www.springframework.org/schema/context"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
          http://www.springframework.org/schema/beans/spring-beans.xsd
          http://www.springframework.org/schema/context
          http://www.springframework.org/schema/context/spring-context-4.2.xsd"
       default-lazy-init="true">
    <beans>
        <!--
        Spring容器采用反射扫描的发现机制，在探测到Spring容器中有一个org.springframework.beans.config.PropertyPlaceholderConfigurer的Bean
        就会停止对剩余PropertyPlaceholderConfigurer的扫描，换句话说，即Spring容器仅允许最多定义一个PropertyPlaceholderConfigurer或
        <content:property-placeholder>,其余的会被Spring忽略;
        由于Spring容器只能有一个PropertyPlaceholderConfigurer，如果有多个属性文件，这时就看谁先谁后了，先的保留 ，后的忽略。
        参考文档：https://blog.csdn.net/a3060858469/article/details/80791202
        -->
        <!-- 路径简单写法可以是：location="classpath*:**/jdbc.properties" -->
        <context:property-placeholder location="classpath:chapter01/jdbc.properties"/>
        <bean id="dataSource"
              class="org.springframework.jdbc.datasource.DriverManagerDataSource">
            <property name="driverClassName" value="${jdbc.driver}"/>
            <property name="url" value="${jdbc.url}"/>
            <property name="username" value="${jdbc.username}"/>
            <property name="password" value="${jdbc.password}"/>
        </bean>
        <bean id="jdbcTemplate"
              class="org.springframework.jdbc.core.JdbcTemplate">
            <property name="dataSource" ref="dataSource"/>
        </bean>
    </beans>
</beans>
```

通过JdbcTemplate访问数据库

```java
@RunWith(SpringJUnit4ClassRunner.class)
@ContextConfiguration("classpath:spring-jdbc-access/spring-jdbc-config.xml")
public class SpringJdbcTest {
    @Autowired
    private JdbcTemplate jdbcTemplate;

    @Test
    public void testSpringJdbc() {
        String author = "phenix";
        String date = "2022-08-10";
        String sql = String.format(Locale.ENGLISH, "SELECT" +
                " `id`, `title`, `author`, `content`, `create_time` FROM `article` WHERE" +
                " `author` = '%s' AND `create_time` > '%s'", author, date);
        List<Article> articles = jdbcTemplate.query(sql, (rs, rowNum) -> {
            Timestamp createTimestamp = rs.getTimestamp("create_time");
            LocalDateTime createTime = createTimestamp != null ?
                    LocalDateTime.ofInstant(createTimestamp.toInstant(), ZoneId.systemDefault()) : null;
            return Article.builder().id(rs.getInt("id"))
                    .author(rs.getString("author"))
                    .content(rs.getString("content"))
                    .title(rs.getString("title"))
                    .createTime(createTime).build();
        });
        articles.forEach(System.out::println);
    }
}
```

从上面的代码，可以发现JDBC的优缺点

优点：无需手动加载驱动、获取数据库连接、已经创建Statement等操作；

缺点：SQL依然写在代码之中，复杂的结果，如返回多条数据，用户依然要处理ResultSet。

#### 使用Hibernate访问数据库

创建resource\hibernate-access\hibernate-config.xml，配置数据库等信息

```xml
<?xml version="1.0" encoding="utf-8"?>
<!DOCTYPE hibernate-configuration PUBLIC
        "-//Hibernate/Hibernate Configuration DTD 3.0//EN"
        "http://hibernate.sourceforge.net/hibernate-configuration-3.0.dtd">
<hibernate-configuration>
    <session-factory>
        <property name="hibernate.connection.driver_class">
            com.mysql.cj.jdbc.Driver
        </property>
        <property name="hibernate.connection.url">
            jdbc:mysql://localhost:3306/mybatis_demo?useUnicode=true
        </property>
        <property name="hibernate.connection.username">root</property>
        <property name="hibernate.connection.password">******</property>
        <property name="hibernate.dialect">
            org.hibernate.dialect.MySQL5Dialect
        </property>
        <property name="hibernate.show_sql">true</property>
        <mapping resource="chapter01/hibernate-mapping/article.hbm.xml" />
    </session-factory>
</hibernate-configuration>
```

创建resource\hibernate-access\hibernate-mapping\article.hbm.xml，做对象与列映射

```xml
<?xml version="1.0" encoding="utf-8"?>
<!DOCTYPE hibernate-mapping PUBLIC "-//Hibernate/Hibernate Mapping DTD 3.0//EN"
        "http://hibernate.sourceforge.net/hibernate-mapping-3.0.dtd">

<hibernate-mapping>
    <class name="com.phenix.learn.mybatis.chapter01.model.Article" table="article">
        <id name="id" column="id" type="java.lang.Integer">
            <generator class="native"/>
        </id>
        <property name="title" column="title"  type="java.lang.String" length="100"/>
        <property name="author" column="author"  type="java.lang.String" length="100"/>
        <property name="content" column="content"  type="java.lang.String" />
        <property name="createTime" column="create_time"  type="java.time.LocalDateTime"/>
    </class>
</hibernate-mapping>
```

创建HibernateTest.java，测试hibernate访问数据库

```java
public class HibernateTest {
    private SessionFactory sessionFactory;

    @Before
    public void before() {
        Configuration configuration = new Configuration();
        configuration.configure("hibernate-access/hibernate-config.xml");
        sessionFactory = configuration.buildSessionFactory();
    }

    @After
    public void after() {
        sessionFactory.close();
    }

    @Test
    public void testOrm() {
        System.out.println("-------- ORM Query --------");
        Session session = null;
        try {
            session = sessionFactory.openSession();
            int id = 1;
            Article article = session.get(Article.class, id);
            System.out.println("ORM Query Result:");
            System.out.println(article);
        } finally {
            if (Objects.nonNull(session)) {
                session.close();
            }
        }
    }

    @Test
    public void testHql() {
        System.out.println("-------- HQL Query --------");
        Session session = null;
        try {
            session = sessionFactory.openSession();
            String hql = "from Article where author = :author and create_time > :createTime";
            Query query = session.createQuery(hql);
            query.setParameter("author", "phenix");
            query.setParameter("createTime", "2022-08-10");
            System.out.println(query.getQueryString());
            List articles = query.list();
            if (articles != null && articles.size() > 0) {
                articles.forEach(System.out::println);
            }
        } finally {
            if (Objects.nonNull(session)) {
                session.close();
            }
        }
    }

    @Test
    public void testJpaCriteria() {
        System.out.println("-------- JPA Query --------");
        Session session = null;
        try {
            session = sessionFactory.openSession();
            CriteriaBuilder criteriaBuilder = session.getCriteriaBuilder();

            CriteriaQuery<Article> criteriaQuery = criteriaBuilder.createQuery(Article.class);
            Root<Article> article = criteriaQuery.from(Article.class);
            Predicate greaterThan = criteriaBuilder.greaterThan(
                    article.get("createTime"),  LocalDateTime.parse("2022-08-10T00:00:00"));
            Predicate equal = criteriaBuilder
                    .equal(article.get("author"), "phenix");
            criteriaQuery.select(article).where(equal, greaterThan);

            Query<Article> query = session.createQuery(criteriaQuery);
            List<Article> articles = query.getResultList();
            System.out.println("JPA Criteria Query Result: ");
            articles.forEach(System.out::println);
        } finally {
            if (Objects.nonNull(session)) {
                session.close();
            }
        }
    }

    @Test
    public void testSave() {
        System.out.println("-------- ORM Save --------");
        Session session = null;
        try {
            session = sessionFactory.openSession();
            session.beginTransaction();
            Article article = Article.builder().author("author001")
                    .title("author001").content("author001").createTime(LocalDateTime.now()).build();
            session.save(article);
            session.getTransaction().commit();
            System.out.println("ORM Save Result: ");
            System.out.println(article);
            System.out.println();
        } finally {
            if (Objects.nonNull(session)) {
                session.close();
            }
        }
    }
}
```

**MyBatis与Hibernate的区别**

​        1、从映射关系上来说， Hibernate 是把实体类（ POJO）和表进行了关联，是一种完整的ORM(O/Rmapping)框架；而 MyBatis 则是将数据访问接口（ Dao）与 SQL 进行了关联，本质上算是一种 SQL 映射。

​        2、从使用的角度来说，使用 Hibernate 通常不需要写 SQL，让框架自动生成就即可。但 MyBatis 则不行，再简单的数据库访问操作都需要有与之对应的 SQL。  另一方面，由于 Hibernate 可自动生成 SQL，所以进行数据库移植时，代价要小一点。而由于使用 MyBatis 需要手写 SQL， 加之 SQL 方言的存在。这就导致在进行数据库移植时， 出现SQL 无法正常使用的情况，此时需要根据 SQL 方言修改 SQL。

**如何选择Hibernate和MyBatis**

​        Hibernate 可自动生成 SQL，降低使用成本。但同时也要意识到，这样做也是有代价的，会损失灵活性。比如，如果当我们需要手动优化 SQL 时， 会发现很难改变 Hibernate 自动生成的 SQL。因此对于 Hibernate 来说，它适用于一些需求比较稳定，变化比较小的项目，譬如 OA、 CRM 等  

​        与 Hibernate 相反， MyBatis 需要手动维护 SQL，这会增加使用成本。但同时，使用者可灵活控制 SQL 的行为，这为改动和优化 SQL 提供了便利性。所以 MyBatis 适合应用在一些需要快速迭代，需求变化大的项目中，这也就是为什么 MyBatis 在互联网公司中使用的比较广泛的原因。除此之外， MyBatis 还提供了插件机制，使用者可以按需定制插件。这也是MyBatis 灵活性的一个体现。

### 如何使用MyBatis

#### 单独使用MyBatis

数据库创建表author和article_v2表，一个author有多条article，一条article对应一个author。

```mysql
CREATE TABLE IF NOT EXISTS `article_v2` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `title` varchar(100) DEFAULT NULL,
  `author_id` int(11) DEFAULT 0,
  `type` int(11) default 0,
  `content` text,
  `create_time` datetime DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=2 DEFAULT CHARSET=utf8mb4;

INSERT INTO mybatis_demo.article_v2
(id, title, author_id, `type`, content, create_time)
VALUES(1, 'mybatis指南', 1, 4, '这是一本mybatis的使用指南', '2022-08-15 00:00:10.000');
INSERT INTO mybatis_demo.article_v2
(id, title, author_id, `type`, content, create_time)
VALUES(2, 'Dubbo使用指南', 2, 2, '这是一本Dubbo使用指南', '2022-08-15 00:01:10.000');
INSERT INTO mybatis_demo.article_v2
(id, title, author_id, `type`, content, create_time)
VALUES(3, 'JAVA核心编程', 1, 1, '这是一本java大师级的书', '2022-08-15 00:02:10.000');
INSERT INTO mybatis_demo.article_v2
(id, title, author_id, `type`, content, create_time)
VALUES(4, 'Spring5编程', 2, 3, '这是一本Spring5的编程', '2022-08-15 00:03:10.000');


CREATE TABLE IF NOT EXISTS `author` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `name` varchar(100) DEFAULT NULL,
  `age` int(11) DEFAULT 0,
  `sex` int(11) DEFAULT 0,
  `email` varchar(100) DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=2 DEFAULT CHARSET=utf8mb4;

INSERT INTO mybatis_demo.author
(id, name, age, sex, email)
VALUES(1, '德鲁伊', 40, 0, 'deluyi@163.com');
INSERT INTO mybatis_demo.author
(id, name, age, sex, email)
VALUES(2, '鲁大师', 30, 1, 'ludashi@163.com');
```

加入对象、dao文件和mapper文件

ArticleV2Ao.java

```java
@Getter
@Setter
@ToString
public class ArticleV2Ao {
    private Integer id;
    private String title;
    private ArticleTypeEnum type;
    private AuthorAo author;
    private String content;
    private LocalDateTime createTime;
}
```

AuthorAo.java

```java
@Getter
@Setter
@ToString
public class AuthorAo {
    private Integer id;
    private String name;
    private Integer age;
    private SexEnum sex;
    private String email;
    private List<ArticleV2Ao> articles;
}
```

ArticleV2Dao.java

```java
public interface ArticleV2Dao {
    ArticleV2Ao findOne(@Param("id") int id);
}
```

mybatis-access-2/dao/ArticleV2Mapper.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.phenix.learn.mybatis.dao.ArticleV2Dao">
    <resultMap id="authorResult" type="Author">
        <id property="id" column="author_id"/>
        <result property="name" column="name"/>
        <result property="age" column="age"/>
        <result property="sex" column="sex"
                typeHandler="org.apache.ibatis.type.EnumOrdinalTypeHandler"/>
        <result property="email" column="email"/>
    </resultMap>

    <resultMap id="articleResult" type="Article">
        <id property="id" column="id" />
        <result property="type" column="type"
                typeHandler="com.phenix.learn.mybatis.handler.ArticleTypeHandler"/>
        <result property="title" column="title"/>
        <result property="content" column="content"/>
        <result property="createTime" column="create_time"/>
        <association property="author" javaType="Author" resultMap="authorResult" />
    </resultMap>

    <select id="findOne" resultMap="articleResult">
        select
            ar.id,
            ar.author_id,
            ar.title,
            ar.type,
            ar.content,
            ar.create_time,
            au.name,
            au.age,
            au.sex,
            au.email
        from
            article_v2 ar,
            author au
        where
            ar.author_id = au.id
          and ar.id = ${id}
    </select>

</mapper>
```

AuthorDao.java

```java
public interface AuthorDao {
    AuthorAo findOne(@Param("id") int id);
}
```

mybatis-access-2/dao/AuthorMapper.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.phenix.learn.mybatis.dao.AuthorDao">
    <resultMap id="articleResult" type="Article">
        <id property="id" column="article_id"/>
        <result property="title" column="title"/>
        <result property="type" column="type"
                typeHandler="com.phenix.learn.mybatis.handler.ArticleTypeHandler"/>
        <result property="content" column="content"/>
        <result property="createTime" column="create_time"/>
    </resultMap>
    <resultMap id="authorResult" type="Author">
        <id property="id" column="id"/>
        <result property="name" column="name"/>
        <result property="age" column="age"/>
        <result property="sex" column="sex"
                typeHandler="org.apache.ibatis.type.EnumOrdinalTypeHandler"/>
        <result property="email" column="email"/>
        <collection property="articles" resultMap="articleResult"/>
    </resultMap>

    <select id="findOne" resultMap="authorResult">
        select au.id,
               au.name,
               au.age,
               au.sex,
               au.email,
               ar.id as article_id,
               ar.title,
               ar.type,
               ar.content,
               ar.create_time
        from author au,
             article_v2 ar
        where au.id = ar.author_id
          and au.id = ${id}
    </select>
</mapper>
```

ArticleTypeEnum.java

```java
@Getter
public enum ArticleTypeEnum {
    NONE(0, ""),
    JAVA(1, "Java"),
    DUBBO(2, "Dubbo"),
    SPRING(3, "Spring"),
    MYBATIS(4, "MyBatis");

    private final int code;
    private final String type;

    ArticleTypeEnum(int code, String type) {
        this.code = code;
        this.type = type;
    }

    public static ArticleTypeEnum find(int code) {
        return Arrays.stream(ArticleTypeEnum.values()).filter(e -> e.getCode() == code).findFirst().orElse(ArticleTypeEnum.NONE);
    }
}
```

SexEnum.java

```java
@Getter
public enum SexEnum {
    MALE(0),
    FEMALE(1);

    private final int sex;

    SexEnum(int sex) {
        this.sex = sex;
    }
}

```

这里注意，对于Author对象的sex使用了MyBatis自带的枚举转换器；对于Article的type字段，使用了自定义的类型处理器ArticleTypeHandler,其代码如下：

```java
public class ArticleTypeHandler extends BaseTypeHandler<ArticleTypeEnum> {
    @Override
    public void setNonNullParameter(PreparedStatement preparedStatement, int i, ArticleTypeEnum articleTypeEnum, JdbcType jdbcType) throws SQLException {
        // 获取枚举的 code 值，并设置到 PreparedStatement 中
        preparedStatement.setInt(i, articleTypeEnum.getCode());
    }

    @Override
    public ArticleTypeEnum getNullableResult(ResultSet resultSet, String columnName) throws SQLException {
        // 从ResultSet中获取code
        int code = resultSet.getInt(columnName);
        return ArticleTypeEnum.find(code);
    }

    @Override
    public ArticleTypeEnum getNullableResult(ResultSet resultSet, int columnIndex) throws SQLException {
        int code = resultSet.getInt(columnIndex);
        return ArticleTypeEnum.find(code);
    }

    @Override
    public ArticleTypeEnum getNullableResult(CallableStatement cs, int columnIndex) throws SQLException {
        int code = cs.getInt(columnIndex);
        return ArticleTypeEnum.find(code);
    }
}
```

新增mybatis的配置文件mybatis-access-2/mybatis-config.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<!DOCTYPE configuration PUBLIC "-//mybatis.org//DTD Config 3.0//EN"
        "http://mybatis.org/dtd/mybatis-3-config.dtd">
<configuration>
    <properties resource="jdbc.properties"/>
    <typeAliases>
        <typeAlias alias="Article"
                   type="com.phenix.learn.mybatis.model.ArticleV2Ao"/>
        <typeAlias alias="Author" type="com.phenix.learn.mybatis.model.AuthorAo"/>
    </typeAliases>

    <typeHandlers>
        <typeHandler handler="com.phenix.learn.mybatis.handler.ArticleTypeHandler"
                     javaType="com.phenix.learn.mybatis.enums.ArticleTypeEnum"/>
    </typeHandlers>

    <environments default="development">
        <environment id="development">
            <transactionManager type="JDBC"/>
            <dataSource type="POOLED">
                <property name="driver" value="${jdbc.driver}"/>
                <property name="url" value="${jdbc.url}"/>
                <property name="username" value="${jdbc.username}"/>
                <property name="password" value="${jdbc.password}"/>
            </dataSource>
        </environment>
    </environments>
    <mappers>
        <mapper resource="mybatis-access-2/dao/ArticleV2Mapper.xml"/>
        <mapper resource="mybatis-access-2/dao/AuthorMapper.xml"/>
    </mappers>
</configuration>
```

下面通过一个表格简单解释配置中出现的一些标签。  

| 标签名称         | 用途                                                                                                    |
| ------------ | ----------------------------------------------------------------------------------------------------- |
| properties   | 用于配置全局属性，这样在配置文件中，可以通过占位符 ${} 进行属性值配置                                                                 |
| typeAliases  | 用于定义别名。如上所示，这里把 xyz.coolblog.model.ArticleDO 的别名定义为 Article，这 样在 SQL 映射文件中，就可以直接使用别名，而不用每次都输入长长的全限定类名 |
| typeHandlers | 用于定义全局的类型处理器，如果这里配置了， SQL 映射文件中就不需要再次进行配置。 前面为了讲解需要，我在 SQL 映射文件中也配置了 ArticleTypeHandler，其实是多余的        |
| environments | 用于配置事务，以及数据源                                                                                          |
| mappers      | 用于配置 SQL 映射文件的位置信息                                                                                    |

最后，加入MybatisTest2.java进行测试

```java
public class MybatisTest2 {
    private SqlSessionFactory sqlSessionFactory;

    @Before
    public void before() throws IOException {
        String resource = "mybatis-access-2/mybatis-config.xml";
        InputStream inputStream = Resources.getResourceAsStream(resource);
        sqlSessionFactory = new
                SqlSessionFactoryBuilder().build(inputStream);
        inputStream.close();
    }

    @Test
    public void testQueryArticle() {
        SqlSession session = sqlSessionFactory.openSession();
        try {
            ArticleV2Dao articleV2Dao = session.getMapper(ArticleV2Dao.class);
            ArticleV2Ao article = articleV2Dao.findOne(1);
            System.out.println(article.toString());
        } finally {
            session.close();
        }
    }

    @Test
    public void testQueryAuthor() {
        SqlSession session = sqlSessionFactory.openSession();
        try {
            AuthorDao authorDao = session.getMapper(AuthorDao.class);
            AuthorAo authorAo = authorDao.findOne(1);
            System.out.println(authorAo.toString());
        } finally {
            session.close();
        }
    }
}
```

<font color='red'>注意：</font>对象如果使用了lombok.Builder，会导致报错，参考连接[Mybatis异常分析之 org.apache.ibatis.executor.result.ResultMapException_蜗牛乌龟一起走的博客-CSDN博客](https://blog.csdn.net/qq_29897369/article/details/123266471)。

#### 在Spring中使用MyBatis

spring与mybatis是两个框架，将他们整合使用需要依赖spring-mybatis

pom加入：

```xml
<!-- spring mybatis start -->
<dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-beans</artifactId>
    <version>${spring.version}</version>
</dependency>

<dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-context</artifactId>
    <version>${spring.version}</version>
</dependency>
<dependency>
    <groupId>org.mybatis</groupId>
    <artifactId>mybatis-spring</artifactId>
    <version>2.0.6</version>
</dependency>
<!-- spring mybatis end -->
```

resource目录创建spring-mybatis用于存储配置信息。

加入spring-mybatis/application-mybatis.xml 

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:context="http://www.springframework.org/schema/context"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
          http://www.springframework.org/schema/beans/spring-beans.xsd
          http://www.springframework.org/schema/context
          http://www.springframework.org/schema/context/spring-context-4.2.xsd"
       default-lazy-init="true">
    <context:property-placeholder location="classpath:jdbc.properties"/>
    <!-- 配置数据源 -->
    <bean id="dataSource"
          class="org.apache.ibatis.datasource.pooled.PooledDataSource">
        <property name="driver" value="${jdbc.driver}"/>
        <property name="url" value="${jdbc.url}"/>
        <property name="username" value="${jdbc.username}"/>
        <property name="password" value="${jdbc.password}"/>
    </bean>

    <!-- 配置 SqlSessionFactory -->
    <bean id="sqlSessionFactory"
          class="org.mybatis.spring.SqlSessionFactoryBean">
        <property name="configLocation"
                  value="classpath:spring-mybatis/mybatis-config.xml"/>
        <!-- 给 SqlSessionFactory 配置数据源，这里引用上面的数据源配置 -->
        <property name="dataSource" ref="dataSource"/>
        <property name="mapperLocations" value="mybatis-access-2/dao/*.xml"/>
    </bean>

    <!-- 配置 MapperScannerConfigurer -->
    <bean class="org.mybatis.spring.mapper.MapperScannerConfigurer">
        <!-- 配置 Dao接口所在包 -->
        <property name="basePackage" value="com.phenix.learn.mybatis.dao" />
    </bean>
</beans>
```

加入spring-mybatis/mybatis-config.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<!DOCTYPE configuration PUBLIC "-//mybatis.org//DTD Config 3.0//EN"
        "http://mybatis.org/dtd/mybatis-3-config.dtd">
<configuration>
    <settings>
        <setting name="cacheEnabled" value="true"/>
    </settings>
    <typeAliases>
        <typeAlias alias="Article"
                   type="com.phenix.learn.mybatis.model.ArticleV2Ao"/>
        <typeAlias alias="Author" type="com.phenix.learn.mybatis.model.AuthorAo"/>
    </typeAliases>

    <typeHandlers>
        <typeHandler handler="com.phenix.learn.mybatis.handler.ArticleTypeHandler"
                     javaType="com.phenix.learn.mybatis.enums.ArticleTypeEnum"/>
    </typeHandlers>

</configuration>
```

配置已经完成，下面写一点测试代码，创建java文件SpringWithMyBatisTest.java，代码如下：

```java
@RunWith(SpringJUnit4ClassRunner.class)
@ContextConfiguration("classpath:spring-mybatis/application-mybatis.xml")
public class SpringWithMyBatisTest implements ApplicationContextAware {
    private ApplicationContext applicationContext;
    /** 自动注入 AuthorDao，无需再通过 SqlSession 获取 */
    @Autowired
    private AuthorDao authorDao;

    @Autowired
    private ArticleV2Dao articleDao;

    @Before
    public void printBeanInfo() {
        ListableBeanFactory lbf = applicationContext;
        String[] beanNames = lbf.getBeanDefinitionNames();
        Arrays.sort(beanNames);
        System.out.println("\n--------------☆ bean name ☆-------------");
        Arrays.asList(beanNames).subList(0, 5).forEach(System.out::println);
        AuthorDao authorDao =
                (AuthorDao) applicationContext.getBean("authorDao");
        ArticleV2Dao articleDao =
                (ArticleV2Dao) applicationContext.getBean("articleV2Dao");
        System.out.println("\n-----------☆ bean class info ☆------------");
        System.out.println("AuthorDao Class: " + authorDao.getClass());
        System.out.println("ArticleDao Class: " + articleDao.getClass());
        System.out.println("\n-------xxxx--------xxxx-------xxx--------\n");
    }

    @Test
    public void testOne2One() {
        ArticleV2Ao article = articleDao.findOne(1);
        AuthorAo author = article.getAuthor();
        article.setAuthor(null);
        System.out.println("\nauthor info:");
        System.out.println(author);
        System.out.println("\narticles info:");
        System.out.println(article);
    }

    @Override
    public void setApplicationContext(ApplicationContext applicationContext) throws BeansException {
        this.applicationContext = applicationContext;
    }
}
```

输出内容如下：

```text
--------------☆ bean name ☆-------------
articleDao
articleV2Dao
authorDao
dataSource
org.mybatis.spring.mapper.MapperScannerConfigurer#0

-----------☆ bean class info ☆------------
AuthorDao Class: class com.sun.proxy.$Proxy19
ArticleDao Class: class com.sun.proxy.$Proxy20

-------xxxx--------xxxx-------xxx--------


author info:
AuthorAo(id=1, name=德鲁伊, age=40, sex=MAN, email=deluyi@163.com, articles=null)

articles info:
ArticleV2Ao(id=1, title=MyBatis指南, type=MYBATIS, author=null, content=这是一本mybatis的使用指南, createTime=2022-08-15T00:00:10)
```

## Chapter2 配置文件解析过程

本章对MyBatis解析配置文件的过程进行分析。

### 配置文件解析过程分析

我们在使用 MyBatis 时，第一步要做的事情一般是根据配置文件构建 SqlSessionFactory对象。 相关代码大致如下：  

```java
String resource = "mybatis-config.xml";
InputStream inputStream = Resources.getResourceAsStream(resource);
SqlSessionFactory sqlSessionFactory = new SqlSessionFactoryBuilder().build(inputStream);
```

在上面代码中， 我们首先会使用 MyBatis 提供的工具类 Resources 加载配置文件，得到一个输入流。然后再通过 SqlSessionFactoryBuilder 对象的 build 方法构建 SqlSessionFactory对象。 这里的 build 方法是我们分析配置文件解析过程的入口方法。 下面我们来看一下这个方法的代码:

```java
// org.apache.ibatis.session.SqlSessionFactoryBuilder.java  
public SqlSessionFactory build(InputStream inputStream) {
    return this.build((InputStream)inputStream, (String)null, (Properties)null);
}

public SqlSessionFactory build(InputStream inputStream, String environment, Properties properties) {
    SqlSessionFactory var5;
    try {
        XMLConfigBuilder parser = new XMLConfigBuilder(inputStream, environment, properties);
        var5 = this.build(parser.parse());
    } catch (Exception var14) {
        throw ExceptionFactory.wrapException("Error building SqlSession.", var14);
    } finally {
        ErrorContext.instance().reset();
        try {
            inputStream.close();
        } catch (IOException var13) {
        }
    }
    return var5;
}

public SqlSessionFactory build(Configuration config) {
    return new DefaultSqlSessionFactory(config);
}
```

从上面的代码中，我们大致可以猜出 MyBatis 配置文件是通过 XMLConfigBuilder 进行解析的。不过目前这里还没有非常明确的解析逻辑，所以我们继续往下看。这次来看一下XMLConfigBuilder 的 parse 方法，如下：  

```java
public Configuration parse() {
    if (this.parsed) {
        throw new BuilderException("Each XMLConfigBuilder can only be used once.");
    } else {
        this.parsed = true;
        this.parseConfiguration(this.parser.evalNode("/configuration"));
        return this.configuration;
    }
}

private void parseConfiguration(XNode root) {
    try {
        this.propertiesElement(root.evalNode("properties"));
        Properties settings = this.settingsAsProperties(root.evalNode("settings"));
        this.loadCustomVfs(settings);
        this.loadCustomLogImpl(settings);
        this.typeAliasesElement(root.evalNode("typeAliases"));
        this.pluginElement(root.evalNode("plugins"));
        this.objectFactoryElement(root.evalNode("objectFactory"));
        this.objectWrapperFactoryElement(root.evalNode("objectWrapperFactory"));
        this.reflectorFactoryElement(root.evalNode("reflectorFactory"));
        this.settingsElement(settings);
        this.environmentsElement(root.evalNode("environments"));
        this.databaseIdProviderElement(root.evalNode("databaseIdProvider"));
        this.typeHandlerElement(root.evalNode("typeHandlers"));
        this.mapperElement(root.evalNode("mappers"));
    } catch (Exception var3) {
        throw new BuilderException("Error parsing SQL Mapper Configuration. Cause: " + var3, var3);
    }
}
```

从上面的代码中，首先找到了XPath为"/configuration"的节点，并对改节点的子节点进行解析，包括properties，settings，typeAliases等等，每一个子节点都有一个对应的解析方法。接下来，我们就来看看几个常用的节点解析的逻辑。

#### 解析\<properties\>节点

\<properties\>节点的解析工作由 propertiesElement 这个方法完成的， 在分析方法的源码前，我们先来看一下\<properties\>节点是如何配置的。如下：

```xml
<properties resource="jdbc.properties">
    <property name="jdbc.username" value="coolblog"/>
    <property name="hello" value="world"/>
</properties>  
```

该xml中的properties节点包括了一个resource属性、两个子节点，我们参考这个配置，来分析propertiesElement方法的逻辑：

```java
// XMLConfigBuilder.java
private void propertiesElement(XNode context) throws Exception {
    if (context != null) {
        // 解析子节点为Properties对象
        Properties defaults = context.getChildrenAsProperties();
        // 获取properties节点的resource和url属性
        String resource = context.getStringAttribute("resource");
        String url = context.getStringAttribute("url");
        // resource和url属性二选一，否则抛异常
        if (resource != null && url != null) {
            throw new BuilderException("The properties element cannot specify both a URL and a resource based property file reference.  Please specify one or the other.");
        }
		// resource或url放入Properties对象中
        if (resource != null) {
            // 解析指定路径的属性文件
            defaults.putAll(Resources.getResourceAsProperties(resource));
        } else if (url != null) {
            // 解析指定url的属性文件
            defaults.putAll(Resources.getUrlAsProperties(url));
        }

        Properties vars = this.configuration.getVariables();
        if (vars != null) {
            defaults.putAll(vars);
        }

        // 将解析的值设置到XPathParser和configuration中
        this.parser.setVariables(defaults);
        this.configuration.setVariables(defaults);
    }
}

// XNode.java
public Properties getChildrenAsProperties() {
    Properties properties = new Properties();
    Iterator var2 = this.getChildren().iterator();
	// 获取所有 property 节点的 name 和 value 属性
    while(var2.hasNext()) {
        XNode child = (XNode)var2.next();
        String name = child.getStringAttribute("name");
        String value = child.getStringAttribute("value");
        if (name != null && value != null) {
            properties.setProperty(name, value);
        }
    }

    return properties;
}

// XNode.java
public List<XNode> getChildren() {
    // 将链表格式的子节点数据转换为List格式，并返回
    List<XNode> children = new ArrayList();
    NodeList nodeList = this.node.getChildNodes();
    if (nodeList != null) {
        int i = 0;

        for(int n = nodeList.getLength(); i < n; ++i) {
            Node node = nodeList.item(i);
            if (node.getNodeType() == 1) {
                children.add(new XNode(this.xpathParser, node, this.variables));
            }
        }
    }

    return children;
}
```

从代码可知，首先解析properties的子节点和属性信息，子节点解析结果赋值给defaults对象；然后解析resource或url属性信息对应的文件，并将解析结果放到defaults对象（**属性对应文件如果和子节点出现相同name，那么属性中相同name的值会覆盖相应子节点的值，这会导致同名属性覆盖的问题  **）；将解析结果defaults对象赋值给parser和configuration。

#### 解析\<settings\>节点

\<settings>相关配置是 MyBatis 中非常重要的配置，这些配置用于调整 MyBatis 运行时的行为。 settings 配置繁多，在对这些配置不熟悉的情况下，保持默认配置即可。关于\<settings>相关配置， MyBatis 官网上进行了比较详细的描述，大家可以去了解一下。在本节中，暂时还用不到这些配置，所以即使不了解这些配置也没什么关系。下面先来看一个比较简单的配置，如下：

```xml
<settings>
    <setting name="cacheEnabled" value="true"/>
    <setting name="lazyLoadingEnabled" value="true"/>
    <setting name="autoMappingBehavior" value="PARTIAL"/>
</settings>
```

接下来，对照上面的配置，来分析相关源码  

```java
// XMLConfigBuilder    
private Properties settingsAsProperties(XNode context) {
    if (context == null) {
        return new Properties();
    } else {
        // 获取 settings 子节点中的内容
        Properties props = context.getChildrenAsProperties();
        // 创建 Configuration 类的“元信息”对象
        MetaClass metaConfig = MetaClass.forClass(Configuration.class, this.localReflectorFactory);
        Iterator var4 = props.keySet().iterator();
        // 检测 Configuration 中是否存在相关属性，不存在则抛出异常
        Object key;
        do {
            if (!var4.hasNext()) {
                return props;
            }

            key = var4.next();
        } while(metaConfig.hasSetter(String.valueOf(key)));

        throw new BuilderException("The setting " + key + " is not known.  Make sure you spelled it correctly (case sensitive).");
    }
}
```

如上， settingsAsProperties 方法看起来并不复杂，不过这是一个假象。在上面的代码中出现了一个陌生的类 MetaClass，这个类是用来做什么的呢？答案是用来解析目标类的一些元信息，比如类的成员变量， getter/setter 方法等。关于这个类的逻辑，待会我会详细解析。接下来，简单总结一下上面代码的逻辑。
1. 解析 settings 子节点的内容，并将解析结果转成 Properties 对象

2. 为 Configuration 创建元信息对象

3. 通过 MetaClass 检测 Configuration 中是否存在某个属性的 setter 方法，不存在则抛异常

4. 若通过 MetaClass 的检测，则返回 Properties 对象，方法逻辑结束

下面，我们重点关注一下第 2 步和第 3 步的流程。这两步流程对应的代码较为复杂，需要一点耐心阅读  

**元信息对象创建过程**
元信息类MetaClass的构造方法为私有类型，所以不能直接创建，必须使用其提供的forClass 方法进行创建。它的创建逻辑如下：  

```java
public class MetaClass {
    private final ReflectorFactory reflectorFactory;
    private final Reflector reflector;

    private MetaClass(Class<?> type, ReflectorFactory reflectorFactory) {
        this.reflectorFactory = reflectorFactory;
        this.reflector = reflectorFactory.findForClass(type);
    }

    public static MetaClass forClass(Class<?> type, ReflectorFactory reflectorFactory) {
        return new MetaClass(type, reflectorFactory);
    }
	// 省略其他方法
}
```
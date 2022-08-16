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
CREATE TABLE IF NOT EXISTS `article` (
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

+ 创建mybaits-config.xml，该文件配置了数据库、SQL脚本相关信息：

```xml
<?xml version="1.0" encoding="utf-8"?>
<!DOCTYPE configuration PUBLIC "-//mybatis.org//DTD Config 3.0//EN"
        "http://mybatis.org/dtd/mybatis-3-config.dtd">
<configuration>
    <!-- 数据库连接信息配置在jdbc.properties -->
    <properties resource="chapter01/jdbc.properties"/>
    <typeAliases>
        <typeAlias alias="Article"
                   type="com.phenix.learn.mybatis.chapter01.model.Article"/>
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
        <mapper resource="chapter01/dao/ArticleMapper.xml"/>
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



+ 创建ArticleDao接口对应的ArticleMapper.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.phenix.learn.mybatis.chapter01.dao.ArticleDao">
    <select id="findByAuthorAndCreateTime" resultType="com.phenix.learn.mybatis.chapter01.model.Article">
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
        String resource = "chapter01/mybatis-config.xml";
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

resource目录的chapter01目录下新增spring-jdbc-config.xml，内容如下：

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
@ContextConfiguration("classpath:chapter01/spring-jdbc-config.xml")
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

创建resource\chapter01\hibernate-config.xml，配置数据库等信息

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

创建resource\chapter01\hibernate-mapping\article.hbm.xml，做对象与列映射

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
        configuration.configure("chapter01/hibernate-config.xml");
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

​		1、从映射关系上来说， Hibernate 是把实体类（ POJO）和表进行了关联，是一种完整的ORM(O/Rmapping)框架；而 MyBatis 则是将数据访问接口（ Dao）与 SQL 进行了关联，本质上算是一种 SQL 映射。

​		2、从使用的角度来说，使用 Hibernate 通常不需要写 SQL，让框架自动生成就即可。但 MyBatis 则不行，再简单的数据库访问操作都需要有与之对应的 SQL。  另一方面，由于 Hibernate 可自动生成 SQL，所以进行数据库移植时，代价要小一点。而由于使用 MyBatis 需要手写 SQL， 加之 SQL 方言的存在。这就导致在进行数据库移植时， 出现SQL 无法正常使用的情况，此时需要根据 SQL 方言修改 SQL。

**如何选择Hibernate和MyBatis**

​		Hibernate 可自动生成 SQL，降低使用成本。但同时也要意识到，这样做也是有代价的，会损失灵活性。比如，如果当我们需要手动优化 SQL 时， 会发现很难改变 Hibernate 自动生成的 SQL。因此对于 Hibernate 来说，它适用于一些需求比较稳定，变化比较小的项目，譬如 OA、 CRM 等  

​		与 Hibernate 相反， MyBatis 需要手动维护 SQL，这会增加使用成本。但同时，使用者可灵活控制 SQL 的行为，这为改动和优化 SQL 提供了便利性。所以 MyBatis 适合应用在一些需要快速迭代，需求变化大的项目中，这也就是为什么 MyBatis 在互联网公司中使用的比较广泛的原因。除此之外， MyBatis 还提供了插件机制，使用者可以按需定制插件。这也是MyBatis 灵活性的一个体现。



### 如何使用MyBatis










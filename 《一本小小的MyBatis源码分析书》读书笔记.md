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
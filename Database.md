package smoothiet;

import java.sql.*;

public class Database {

    private String asd;

    public Database(String asd) {
        this.asd = asd;
    }

    public static Connection getConnection() throws Exception {
        String dbUrl = System.getenv("JDBC_DATABASE_URL");
        if (dbUrl != null && dbUrl.length() > 0) {
            return DriverManager.getConnection(dbUrl);
        }

        return DriverManager.getConnection("jdbc:sqlite:smoothiet.db");
    }
}

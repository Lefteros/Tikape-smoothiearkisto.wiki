package smoothiet;

import java.util.*;
import java.sql.*;

public interface Dao<T, K> {

    T findOne(K key) throws Exception;

    List<T> findAll() throws Exception;

    T saveOrUpdate(T object) throws Exception;

    void delete(K key) throws Exception;

}

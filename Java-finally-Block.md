* Java finally block is a block that is used to execute important code such as closing connection, stream etc.
* Java finally block is always executed whether an exception is handled or not.
* Java finally block follows try or catch block.
* Finally block in java can be used to put "cleanup" code such as closing a file, closing connection etc.
* For each try block there can be zero or more catch blocks, but only one finally block.
* The finally block will not be executed if program exits(either by calling System.exit() or by causing a fatal error that causes the process to abort).

### finally Block Example 1
Example 1: In this example, we have used FileInputStream to read the simple.txt file. After reading file the resource FileInputStream should be closed by using finally block.

```java
public class FileInputStreamExample {
	public static void main(String[] args) {

		FileInputStream fis = null;
		try {
			File file = new File("sample.txt");
			fis = new FileInputStream(file);
			int content;
			while ((content = fis.read()) != -1) {
				// convert to char and display it
				System.out.print((char) content);
			}
		} catch (IOException e) {
			e.printStackTrace();
		} finally {
			if(fis != null){
				try {
					fis.close();
				} catch (IOException e) {
					// TODO Auto-generated catch block
					e.printStackTrace();
				}
			}
		}
	}
}
```
### finally Block Example 2
 When we use JDBC connection to communicate with a database. The resource that we have used are _ResultSet_, _Statement_, and _Connection_ (in that order) should be closed in a finally block when you are done with them, something like that:
```java
Connection conn = null;
PreparedStatement ps = null;
ResultSet rs = null;

try {
    // Do stuff
    ...

} catch (SQLException ex) {
    // Exception handling stuff
    ...
} finally {
    if (rs != null) {
        try {
            rs.close();
        } catch (SQLException e) { /* ignored */}
    }
    if (ps != null) {
        try {
            ps.close();
        } catch (SQLException e) { /* ignored */}
    }
    if (conn != null) {
        try {
            conn.close();
        } catch (SQLException e) { /* ignored */}
    }
}
```
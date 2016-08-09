import java.io.File;
import java.io.FileFilter;
import java.io.FilenameFilter;
import java.util.ArrayList;
import java.util.Collections;
import java.util.Comparator;
import java.util.List;
import java.util.function.*;

public class Java8Lambda {

    @FunctionalInterface
    public static interface if1 {
        String  m(String s);
    }

    public static void main(String[] args) {
        if1 i1 = (s) -> { return s.toLowerCase(); };
        if1 i2 = (s) -> { return s.toLowerCase(); };

        System.out.println(i1.getClass().getInterfaces().toString());
        System.out.println(i2.toString());

        printfiltered(new String[]{"F", "", "asd", "s", "", "a"},
                (s) -> s.length() == 1,
                (s) -> (String) s.toUpperCase()
        );

        sort(new File("d:/"),
                (d) -> d.getName().endsWith(".ini"), // File::canRead, //
                (File f1, File f2) -> f1.compareTo(f2),
                //System.out::println
                (list) -> list.forEach(
                        (__) -> System.out.println(__)
                )
        );

        Function<String, Integer> f = (s) -> s.length();

        Function<String, Byte> f2 = f.andThen(
                i -> (byte) (i+1)
        );
    }

    private static ArrayList<File> list(File dir, Predicate<File> filter) {
        ArrayList<File> allFiles = new ArrayList<File>();
        File[] dirFiles = dir.listFiles(
                //(f) ->f.isDirectory() || filter.test(f);
                //(f) -> filter.or(File::isDirectory);
        );

        Predicate<File> f = filter.or(File::isDirectory);

        for(File file : dirFiles) {
            if(file.isDirectory())
                allFiles.addAll(list(file, filter));
            else {
                //if (filter.test(file)) {
                    allFiles.add(file);
                //}
            }
        }
        return allFiles;
    }

    public static void sort(File dir,
                            Predicate<File> filter,
                            Comparator<File> sort,
                            Consumer<List<File>> consumer
    ) {
        new Thread( () -> {
            ArrayList<File> files = list(dir, filter);
            files.sort(sort);
            consumer.accept(files);
        }).start();
    }

    public static void printfiltered(String[] strings,
                                     Predicate<String> filter,
                                     UnaryOperator<String> calc
    ) {

        for(String s: strings) {
            if(filter.test(s)) {
                System.out.println(calc.apply(s));
            }
        }
    }
}

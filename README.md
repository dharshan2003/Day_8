# Day_8
Q1: You are required to build a calculator using concept of multithreading which performs the following arithematic operations:

Sum, difference, product , ratio, power.
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner s = new Scanner(System.in);
        int x = s.nextInt();
        int y = s.nextInt();
        A1 a = new A1(x, y);
        Thread t = new Thread(a);
        t.start();
    }

    static class A1 implements Runnable { // add "static" here
        int i, j;
        A1(int x, int y) {
            i = x;
            j = y;
        }
       public void run() {
    System.out.println("ARITHMETIC OPERATIONS");
    System.out.println("SUM " + (i + j));
    System.out.println("DIFFERENCE " + (i - j));
    System.out.println(" PRODUCT " +  (i * j));
    System.out.println("RATIO " + (j != 0 ? (i / j) : 0));
    System.out.println("POWER " + Math.pow(i, j)); // Leave as double for .0
    System.out.println("END OF A");
}

    }
}

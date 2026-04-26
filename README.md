#import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        
        System.out.print("Anna: ");
        String firstName = scanner.nextLine();
        
        System.out.print("Drobysheva: ");
        String lastName = scanner.nextLine();
        
        System.out.println("Привет, " + firstName + " " + lastName + "!");
        
        scanner.close();
    }
} -1-

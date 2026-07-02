public class Main {
    
    public static void main(String[] args) {
        System.out.println("Демонстрация параллельного выполнения задач\n");
        
        Runnable numberTask = new NumberTask();
        Runnable letterTask = new LetterTask();
        
        Thread numberThread = new Thread(numberTask, "Number-Thread");
        Thread letterThread = new Thread(letterTask, "Letter-Thread");
        
        numberThread.start();
        letterThread.start();
    }
}
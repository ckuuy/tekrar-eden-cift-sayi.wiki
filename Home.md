import java.util.Arrays;
public class Main {
    static boolean isFind(int[] array, int value) {
        for (int i : array) {
            if(value == i) {
                return true;
            }
        }
        return false;
    }

    public static void main(String[] args) {

        int[] list = {12,24,23,11,10,12,15,55,15,24,2,2,8,6,96,96,14,17};
        int[] dublicate = new int[list.length];
        int startIndex = 0;
        for (int i = 0; i<list.length; i++) {
            for (int k = 0; k<list.length;k++) {
                if(i != k && list[i] == list[k] ) {
                    if(!isFind(dublicate, list[i])) {
                        dublicate[startIndex++] = list[i];
                    }
                    break;
                }
            }

        }

        for (int value : dublicate){
            if(value!=0 && value%2==0) {
                System.out.println(value);
            }
        }


    }
}
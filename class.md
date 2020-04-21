//
// Source code recreated from a .class file by IntelliJ IDEA
// (powered by Fernflower decompiler)
//

import java.awt.Component;
import java.util.Random;
import javax.swing.Icon;
import javax.swing.JOptionPane;

public class TextGame {
    public TextGame() {
    }

    public static void main(String[] var0) {
        String[] var1 = new String[]{"Litteraly Die", "Run you fuck!", "Fight the old man!"};
        String[] var2 = new String[]{"Pick Up a Rock and Throw it at him", "Run away!", "Fight the spooky fish"};
        String[] var3 = new String[]{"The Bartender Sent Me", "The Old Man Sent Me", "I Found This Place Myself"};
        String[] var4 = new String[]{"UNFINISHED I take the right path", "I take the left path"};
        String[] var5 = new String[]{"Pretend to die", "Run from the arrow volley!", "Charge at the archers!"};
        Random var6 = new Random();
        Object var7 = var6.nextInt(9999) + 1;
        String var8 = JOptionPane.showInputDialog((Component)null, "What is your name?");
        JOptionPane.showMessageDialog((Component)null, var8);
        JOptionPane.showMessageDialog((Component)null, var7);
        JOptionPane.showMessageDialog((Component)null, "The cave is big and dark, very spooky");
        JOptionPane.showMessageDialog((Component)null, "You come up to a big door that has some weird numbers engarved into some keypad");
        JOptionPane.showMessageDialog((Component)null, "The door has a note attached to it that reads...");
        String var9 = JOptionPane.showInputDialog((Component)null, "What is the code?");
        int var10 = Integer.parseInt(var9);
        if (var10 == var7) {
            JOptionPane.showMessageDialog((Component)null, "The Big door opens");
        } else {
            JOptionPane.showMessageDialog((Component)null, "You hear a loud bell chime when you enter the code, Then from no where an arrow strikes you in the back and kills you instatly");
            System.out.println("You Died");
            System.exit(0);
        }

        JOptionPane.showMessageDialog((Component)null, "This cave sure is spooky");
        Object var11 = JOptionPane.showInputDialog((Component)null, "Big scary man appears", "What you do?", 2, (Icon)null, var1, var1[0]);
        if (var11.equals("Fight the old man!")) {
            JOptionPane.showMessageDialog((Component)null, "You stab the old and grimey man and he just dies");
        } else if (var11.equals("Run you fuck!")) {
            JOptionPane.showMessageDialog((Component)null, "The big scary man throws a rock at you and you die");
            System.out.println("You Died");
            System.exit(0);
        } else {
            JOptionPane.showMessageDialog((Component)null, "You point your dagger towards yourself and push it into your stomach.");
            System.out.println("You Died");
            System.exit(0);
        }

        int var12 = JOptionPane.showConfirmDialog((Component)null, "Do you want to loot the dead man?", "LOOT?", 0);
        if (var12 == 0) {
            JOptionPane.showMessageDialog((Component)null, "You find a weird canister on the man");
            JOptionPane.showMessageDialog((Component)null, "The Canister proceeds to explode in your face and you die");
            System.out.println("You Died");
            System.exit(0);
        }

        if (var12 == 1) {
            JOptionPane.showMessageDialog((Component)null, "You leave the old mans corpse alone and walk deeper in the cave");
        }

        JOptionPane.showMessageDialog((Component)null, "Deeper into the cave you stumble upon a small pond");
        int var13 = JOptionPane.showConfirmDialog((Component)null, "Do you want to walk up to the small pond?", "POND?", 0);
        if (var13 == 1) {
            JOptionPane.showMessageDialog((Component)null, "You walk away from the pond.");
            JOptionPane.showMessageDialog((Component)null, "But suddenly you feel a sharp pain in you shoulder");
            JOptionPane.showMessageDialog((Component)null, "You fall to the ground and die from a large wooden spear...");
            System.out.println("You Died");
            System.exit(0);
        }

        if (var13 == 0) {
            JOptionPane.showMessageDialog((Component)null, "You walk up to the pond and start looking down into it");
            JOptionPane.showMessageDialog((Component)null, "As you peer down into the pond a massive fish man jumps out of the lake!");
            Object var14 = JOptionPane.showInputDialog((Component)null, "The Burly Fish Man lunges towards you", "What do you do?", 2, (Icon)null, var2, var2[0]);
            if (var14.equals("Run away!")) {
                JOptionPane.showMessageDialog((Component)null, "You run away from the fish man, Luckily the fish man has fin legs wich makes him slow as shit");
            } else if (var14.equals("Fight the spooky fish")) {
                JOptionPane.showMessageDialog((Component)null, "The fish man stabs you in the gut with his spear and you die");
                System.out.println("You Died");
                System.exit(0);
            } else {
                JOptionPane.showMessageDialog((Component)null, "You Throw a rock at the large fish man to no avail, He in return lobs his spear into your chest and you die.");
                System.out.println("You Died");
                System.exit(0);
            }
        }

        JOptionPane.showMessageDialog((Component)null, "While running away from the burly fish man you stumble upon a large gate at the end of the tunnel");
        JOptionPane.showMessageDialog((Component)null, "As you walk up towards the large gate it starts to speek to you");
        String var18 = JOptionPane.showInputDialog((Component)null, "WHOM STANDS BEFORE ME?");
        if (var18.equals(var8)) {
            JOptionPane.showMessageDialog((Component)null, "SO YOU SPEAK THE TRUTH? WELL ANSWER ME THIS");
        } else {
            JOptionPane.showMessageDialog((Component)null, "SO YOU DARE LIE TO ME? I SHALL SMITE THEE TO THE GROUND");
            JOptionPane.showMessageDialog((Component)null, "A large lightning bolt flies out of the gate and smites you into ashes");
            System.out.println("You Died");
            System.exit(0);
        }

        Object var15 = JOptionPane.showInputDialog((Component)null, "WHOM SENT YOU HERE?", "Who Sent You?", 3, (Icon)null, var3, var3[0]);
        if (var15.equals("I Found This Place Myself")) {
            JOptionPane.showMessageDialog((Component)null, "FOR THY HONESY YOU SHALL PASS THROUGH THE GATES");
        } else {
            JOptionPane.showMessageDialog((Component)null, "SO YOU DARE LIE TO ME? I SHALL SMITE THEE TO THE GROUND");
            JOptionPane.showMessageDialog((Component)null, "A large lightning bolt flies out of the gate and smites you into ashes");
            System.out.println("You Died");
            System.exit(0);
        }

        JOptionPane.showMessageDialog((Component)null, "The massive gates slowly opens..");
        JOptionPane.showMessageDialog((Component)null, "Once the gates have finally opened you see a fork in the road");
        Object var16 = JOptionPane.showInputDialog((Component)null, "The right path leads to a small mineshaft, The left path leads to a large open space.", "Wich path do you take?", 3, (Icon)null, var4, var4[0]);
        if (var16.equals("UNFINISHED I take the right path")) {
            JOptionPane.showMessageDialog((Component)null, var8);
            JOptionPane.showMessageDialog((Component)null, "You reach the old mineshaft wich seems abandoned since long ago..");
        } else {
            JOptionPane.showMessageDialog((Component)null, var8);
            JOptionPane.showMessageDialog((Component)null, "The large open space is eeriely empty...");
            JOptionPane.showMessageDialog((Component)null, "But out of nowhere an arrow comes flying past you");
            Object var17 = JOptionPane.showInputDialog((Component)null, "You hear several more arrows come flying toward you!", "What do you do?", 2, (Icon)null, var5, var5[0]);
            if (var17.equals("Pretend to die")) {
                JOptionPane.showMessageDialog((Component)null, "You pretend to get hit by an arrow and fall to the ground");
                JOptionPane.showMessageDialog((Component)null, "");
            } else if (var17.equals("Run from the arrow volley!")) {
                JOptionPane.showMessageDialog((Component)null, "You turn around and start running from the volley of arrows!");
                JOptionPane.showMessageDialog((Component)null, "But as you run trough the large open nothingness you feel a sharp pain in your back");
                JOptionPane.showMessageDialog((Component)null, "You fall to the ground just as you get to the end of the room, then everything goes dark");
                System.out.println("You Died");
                System.exit(0);
            } else {
                JOptionPane.showMessageDialog((Component)null, "You charge toward the archers in the dark room");
                JOptionPane.showMessageDialog((Component)null, "But you take an arrow right in the forehead and you fall to the ground");
                System.out.println("You Died");
                System.exit(0);
            }
        }

    }
}

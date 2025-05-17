# Getting Started with IDF

## Preparing the runtime
- An IDE (such as [IntelliJ IDEA](https://www.jetbrains.com/idea/) or others)
- [Java Development Kit 21](https://www.oracle.com/java/technologies/javase/jdk21-archive-downloads.html) (JDK21)
- A standard PC environment (using Android will make you miserable)
- A smooth network environment (especially for users in mainland China)

## Open the IDF project

1. Download the IDF project from [GitHub](https://github.com/DHJComical/CleanroomIDF) or fork it
![屏幕截图 2025-05-11 114916](https://github.com/user-attachments/assets/e443bea6-3843-4dbd-a9e1-2441ad1df019)

2. Open the project root directory in your IDE
![屏幕截图 2025-05-11 115056](https://github.com/user-attachments/assets/bae4319b-3bf4-4bfc-8442-88130f07e8c4)

3. Wait for the project to load
![屏幕截图 2025-05-11 115831](https://github.com/user-attachments/assets/960a490a-a61b-4663-8136-667987327643)

4. Run `./gradlew setupDecompWorkspace` in the terminal(or click on the Gradle tab and select the setupDecompWorkspace task)
![屏幕截图 2025-05-11 115511](https://github.com/user-attachments/assets/c4a222b2-0767-473b-a224-6d51cd8586a2)

5. Wait for the decompilation to finish(this may take a while)
![屏幕截图 2025-05-11 120034](https://github.com/user-attachments/assets/c4ce8134-3fa3-4210-852a-b51cc97194e7)

## Run Minecraft Client
1. Click on the Gradle tab and select the `runClient` task
2. Wait for the game to start
![屏幕截图 2025-05-11 121548](https://github.com/user-attachments/assets/115b1ed9-f2a0-4295-ab4f-ffb0d0fd9fed)

3. The Minecraft running!!!
![屏幕截图 2025-05-11 121625](https://github.com/user-attachments/assets/ac18d0fa-dc8b-4bc9-b32e-1f52790cc325)

4. You can see the IDF mod in the mods page
![屏幕截图 2025-05-11 121706](https://github.com/user-attachments/assets/d1c4f071-63de-4faa-9fcf-9b8c94236227)


# Set mod information
(In IntelliJ IDEA, package separators `/` in paths correspond to `.` in code)
1. Close the file browser settings on the left: `Appearance > Software packages in compressed space`
![屏幕截图 2025-05-11 155645](https://github.com/user-attachments/assets/1c33a3a8-2fef-4824-89be-af6297166bfa)

2. Select the package `somebody` under `src.main.java.com` and right-click to rename it.(Also rename `idlframework`) <br> `somebody`:  your name <br>`idlframework`: your mod id
![屏幕截图 2025-05-11 163928](https://github.com/user-attachments/assets/7ebc9e7b-a8b9-467e-9e87-b4b1982ed7bb)

3. Open the Reference.java `src.main.java.com.yourname.yourmodid.util.Reference.java`
4. If you skipped Step 1, you may see:
   - `public static final String CLIENT_PROXY_CLASS = "proxy.com.yourname.yourmodid.ClientProxy";`
   - `public static final String SERVER_PROXY_CLASS = "proxy.com.yourmane.yourmodid.ServerProxy";`<br>but they are wrong.(This is a IDEA rename bug)You have to modify them to
   - `public static final String CLIENT_PROXY_CLASS = "com.yourname.yourmodid.proxy.ClientProxy";`
   - `public static final String SERVER_PROXY_CLASS = "com.yourname.yourmodid.proxy.ServerProxy";`
![屏幕截图 2025-05-11 164136](https://github.com/user-attachments/assets/7405f4b1-b9b7-425e-aa3e-84d9e6fec224)

5. Run `runClient` task, make sure it works(exit it finally).

6. Rename `idlframework` under `src.main.resources.assets`to `yourmodid`
![屏幕截图 2025-05-11 164252](https://github.com/user-attachments/assets/6fb2f114-4b61-4af3-bbb0-0341206bea0f)

7. Revise <br>`mod_version = 0.1.101`<br>
   `root_package = com.somebody`<br>
   `mod_id = idlframework`<br>
   `mod_name = Idealland Framework`<br>
   `mod_description = A modding framework presented by Idealland.`<br>
   `mod_url = https://www.mcmod.cn/class/2421.html`<br>
   `mod_authors = Taoism DeepLake`<br>
   `mod_credits = Idealland - they provided this framework.`<br>in `gradle.properties`
![屏幕截图 2025-05-11 164350](https://github.com/user-attachments/assets/b55dfa14-3448-4b83-8f48-e3d678130831)

8. Fix `MODID = yourmodid`, `NAME = yourmodname`, `VERSION = yourmodversion` in `src.main.java.com.yourname.yourmodid.Main.java`
![屏幕截图 2025-05-11 164447](https://github.com/user-attachments/assets/afb9af7a-3468-4cea-9064-04a4a1e02bf6)

9. Run `runClient` task, you can see the revised mod in the mods page
![image](https://github.com/user-attachments/assets/719d4a0c-ec70-4a34-ba4e-46fc5359d6e8)

# Add a new item

## Code
1. Add a new line of code in ModItem(src/main/java/com/somebody/idlframework/item/ModItem.java)
   - `public static final Item ITEM_NAME  = new ItemBase("item_name");`
   - `ITEM_NAME` should be in all caps
   - `item name` should be in all lowercase,it is the Translation Key with your item (it was called `Unlocalized Name` before)
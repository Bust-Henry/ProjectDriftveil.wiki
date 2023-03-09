# How to parse the Pokemon Home save file to a list of Pokemon

## Understanding the save file format
To understand how the save file is constructed, we have to take a look at the byte mapping that [Ilca](https://www.ilca.co.jp/) used to write the save file. In order to do so, we have to do some light reverse engineering of the pokemon home app:
### Extract the pokemon home apk
I used the [BlueStacks](https://www.bluestacks.com/) android emulator to install Pokemon Home and extract the apk using an [apk extractor app](https://play.google.com/store/apps/details?id=com.ext.ui&hl=de)
### Extract libil2cpp.so from the apk
After extracting the apk, i used [apktool](https://ibotpeaches.github.io/Apktool/) to convert the apk to a jar file
### Locating the libil2cpp.so and global-metadata.dat
Once the apk is converted to an jar file, i located the libil2cpp.so and global-metadata.dat by changing the file extension to .zip.
The global-metadata.dat was located at assets\bin\Data\Managed\Metadata and the libil2cpp.so was located at lib\arm64-v8a
### Generating a Assembly-CSharp.dll
After locating the global-metadata.dat and libil2cpp.so i used [Il2CppDumper](https://github.com/Perfare/Il2CppDumper) [v6.6.2](https://github.com/Perfare/Il2CppDumper/releases/tag/v6.6.2) to generate the Assembly-CSharp.dll (DummyDll\Assembly-CSharp.dll)
### Inspecting the Assembly-CSharp.dll in dnspy
Now i inspected the dll in [dnspy](https://github.com/dnSpy/dnSpy). The class that is interesting for the parsing of the save file is the UD_Box class. This class contains all information we need to create a byte and type mapping.
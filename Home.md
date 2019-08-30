# 使用指南
 ## 项目背景
    和三方联运时，希望将现有apk的部分功能打包成一个独立的aar，提供给三方使用。
 ## 面临的问题
    1、当Android项目较大时，会分成多个module(library)。在aar打包时，IDEA只会打包出单一module的aar，并不会合并打包。而且也不会合并打包依赖库。
    2、公司私有库无法提供给三方使用，因为没有库访问权限。
    3、只需要使用apk的部分功能，这些功能可能分布在项目的不同module(以library形式生成aar)中。
 ## 原有方案
    据了解，一种方案是将这些module生成的aar，包括依赖私有库都打包压缩到一个zip文件里面，然后给第三方自已解压后，逐一依赖。
 ## 优化方案
     这里提供一种优化方案。网络上提供了一种类似的方案，只不过只能运行在gradle2.3.0的版本，gradle高版本则不兼容。
     不兼容的原因如下：
        1）、gradle的一些任务（Task）已废弃，或改名称。
        2）、Task具体实现变更，一些Task的变量或方法已经删除。
        3）、构建出来的文件存放目录已经改变了。
        4）、gradle新版本语法变化。
        5）、任务的依赖关系变更。
     这里提供一种在gradle3.2.0版本上可行的方案。
## 方案原理
### aar构成
     1)、jni 目录包含的是so库，这里打包出来的aar将包含64位和32位，占体积较大。
     2)、classes.jar 是Javac编译后的class文件，即字节码文件。
     3)、res 打包的资源文件。
     4)、assets 目录，一些静态资源文件（不会被编译的文件）。
     5)、R.txt，资源id。
     6)、AndroidManifest.xml 全局配置文件。
     7)、proguard.txt 混淆配置文件，这里暂未作此项配置，所以打包出来并不包含这个文件。
![image](https://github.com/xudadade/aarpackage/blob/master/picture/1800458728.jpg)

### task任务
    1)、aar构建过程中涉及到的主要任务
      :combineaar:ktlintCheck                                             
      :combineaar:athenaLint                                              
      :combineaar:preBuild                                                
      :combineaar:preReleaseBuild                                         
      :combineaar:compileReleaseAidl NO-SOURCE                            
      :combineaar:compileReleaseRenderscript                              
      :combineaar:checkReleaseManifest                                    
      :combineaar:generateReleaseBuildConfig                              
      :combineaar:extractIncludeReleaseProto                              
      :combineaar:extractProto UP-TO-DATE                                 
      :combineaar:extractReleaseProto                                     
      :combineaar:generateReleaseProto UP-TO-DATE                         
      :combineaar:generateReleaseResValues                                
      :combineaar:generateReleaseResources                             
      :combineaar:packageReleaseResources                       
      :combineaar:processReleaseManifest                            
      :combineaar:generateReleaseRFile                             
      :combineaar:kaptReleaseKotlin                                       
      :combineaar:prepareLintJar UP-TO-DATE                               
      :combineaar:generateReleaseSources                                  
      :combineaar:javaPreCompileRelease                                   
      :combineaar:compileReleaseJavaWithJavac                             
      :combineaar:extractReleaseAnnotations                               
      :combineaar:mergeReleaseConsumerProguardFiles UP-TO-DATE            
      :combineaar:mergeReleaseShaders                                     
      :combineaar:compileReleaseShaders                                   
      :combineaar:generateReleaseAssets                                   
      :combineaar:packageReleaseAssets                                    
      :combineaar:packageReleaseRenderscript NO-SOURCE                    
      :combineaar:processReleaseJavaRes NO-SOURCE                         
      :combineaar:transformResourcesWithMergeJavaResForRelease            
      :combineaar:transformClassesAndResourcesWithSyncLibJarsForRelease   
      :combineaar:compileReleaseNdk NO-SOURCE                             
      :combineaar:mergeReleaseJniLibFolders                               
      :combineaar:transformNativeLibsWithMergeJniLibsForRelease           
      :combineaar:transformNativeLibsWithStripDebugSymbolForRelease       
      :combineaar:transformNativeLibsWithSyncJniLibsForRelease            
      :combineaar:bundleReleaseAar 
    2)、aar合并打包涉及到的核心任务
       1. generateReleaseAssets
       2. compileReleaseShaders 
       3. generateReleaseResources
       4. transformNativeLibsWithSyncJniLibsForRelease
       5. processReleaseManifest  
       6. generateReleaseRFile
       7. compileReleaseJavaWithJavac 
       8. bundleReleaseAar  
### 核心任务讲解
    1)、 generateReleaseAssets
        自定义任务embeddedAssets
        处理release下模式下的 Assets文件。
        assets文件不需要编译，仅仅参与打包流程即可，这个任务相对独立。因此这里额外写一个任务，用作打包项目中所有module包括依赖的私有 
        三方库（aar）中的 assets文件。
        依赖关系如下：
          generateReleaseAssets ---> embeddedAssets   --->  compileReleaseShaders
        这样依赖的原因是，生成或打包assets的任务依赖compileReleaseShaders，在这两个任务之间插入一个自定义任务，追加assets文件的源 
        文件路径。即将解压后的三方aar包中的assets路径追加到系统task打包路径中。


![image](https://github.com/xudadade/aarpackage/blob/master/picture/1785229.jpg)
![image](https://github.com/xudadade/aarpackage/blob/master/picture/1395454012.jpg)

    2)、processReleaseManifest
        自定义任务embeddedManifests
        处理release模式下的AndroidManifest.xml
        每个Module和三方aar都会有一个AndroidManifest.xml文件，需要把这些文件合并成一个。Manifest.xml这个文件也是比较独立的一个 
        文件。因些也可以单独处理。
       自定义任务使用了ManifestMerger2进行合并。
        依赖关系如下：
        bundleReleaseAar ---> embeddedManifests ---> processReleaseManifest
![image](https://github.com/xudadade/aarpackage/blob/master/picture/987441607.jpg)
    
    3)、transformNativeLibsWithSyncJniLibsForRelease
        自定义任务embeddedJniLibs
        合并所有aar包中的so库文件。so库文件也是相对比较独立的，所以这里的自定义任务也是比较简单，仅仅是将三方aar中的so库都复制到打包项目中的build中的对应目录下，即$build_dir/intermediates/jniLibs/release。在aar打包时，会将这个止录下的所有so库都打包进aar中。
![image](https://github.com/xudadade/aarpackage/blob/master/picture/268236008.jpg) 
   
    4)、generateReleaseResources
        合并资源文件。这个任务类似assets文件的处理，将所有aar的res资源目录下的文件路径全部追加到当前打包module的资源路径集合中。在打包时，会包含这个目录下的所有资源文件。
      依赖关系如下：
        generateReleaseResources ---> embeddedLibraryResources  ---> compileReleaseShaders
![image](https://github.com/xudadade/aarpackage/blob/master/picture/368180527.jpg)     
      
     
    5）、合并class文件
        自定义任务 embeddedthirdpartAars
        合并所有class文件是在R文件的处理之后才进行，这里需要把每个aar中的R.txt文件都转成R.java文件，进而生成不同依赖包下的R.class文件打包进aar中。后面再进行R文件的处理讲解。
        这里主要做的工作是将三方aar中的classes.jar包进行解压。如果依赖的三方本来就是jar形式，则将这个jar包复制进libs目录中。
        依赖关系如下：
               bundleReleaseAar ---> embeddedthirdpartAars ---> embedRClass
![image](https://github.com/xudadade/aarpackage/blob/master/picture/819932048.jpg)  

    6)、generateReleaseRFile
       自定义任务embedRClass、collectRClass、generateRJava
       R文件的处理，R文件是最难处理的地方。所有的aar包中都会有一份R.txt，这个R.txt是对应aar中的资源id对应的索引，并且已经是分配了id 
       值。aar打包后，如果不对R文件进行处理，会存在以下问题：
   
          1. 将系统中的资源也生成了一份id，有冗余。
          2. aar发布出去给到apk使用时，会重新生成一份id对应的Int值。
          3. 原来每个aar包单独依赖时，生成的R.txt都有包名限定。但是打包成一个aar后，包名统一成一个了，使用资源时，会报错“资源找不 
             到”。
       解决方案如下：
         1. 对于问题1
            1）单独创建一个空library项目，无任务依赖，即dependences为空，包括（com.android.support等）。
            2）将打包项目下的全部资源copy到空library项目的资源目录下。注意这里的全部资源已经是包含后有aar项目的资源了。
            3）然后对这个空的library项目单独生成一个aar，这个aar中的R.txt（命名为pure_R.txt）文件就是我们要使用的非常核心的纯净的 
               资源id文件。
            4）将这个pure_R.txt文件copy到打包项止的assets目录下面。
            5）使用以下任务，对所有aar下的R.txt中的资源名称进行过滤，如果不在pure_R.txt中，在生成R.java的时候就过滤到，不生成。
        2. 对于问题2和3
           1) 将每个aar中的R.txt都转化成R.java文件
           2）使用一种映射关系，将其它aar包下的资源映射到当前打包的aar下。
           2）将每个aarpackage下的R.java生成的R.class都打包成一个jar的集合，将保存到libs路径下面，参与aar打包。
     
           依赖关系如下:
            bundleReleaseAar ---> embeddedthirdpartAars ---> embedRClass ---> collectRClass 
             ---> compileReleaseJavaWithJavac ---> generateRJava ---> generateReleaseRFile
        
![image](https://github.com/xudadade/aarpackage/blob/master/picture/293288897.jpg)  
![image](https://github.com/xudadade/aarpackage/blob/master/picture/447452497.jpg)

       7)、还有BuildConfig、proguard.txt合并问题目前尚无时间处理，这个后面有时间再看一下。
        

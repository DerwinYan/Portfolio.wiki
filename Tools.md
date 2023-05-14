## Human readable names VS GUID
![](https://github.com/DerwinYan/NetVirtaInterview/blob/main/materialAsset.png)

Material asset data
```json
{
    "Material": {
        "MaterialGUID": 641270165476067048,
        "Name": "PressurePlate2",
        "ShaderGUID": 566793166448052941,
        "RenderID": 2000,
        "BoolUniforms": [],
        "IntUniforms": [],
        "FloatUniforms": [],
        "Vec2Uniforms": [],
        "Vec3Uniforms": [],
        "Vec4Uniforms": [
            {
                "key": "_UvScale",
                "value": {
                    "value0": 1.0,
                    "value1": 1.0,
                    "value2": 0.0,
                    "value3": 0.0
                }
            }
        ],
        "ColorUniforms": [
            {
                "key": "_Color",
                "value": {
                    "mR": 1.0,
                    "mG": 1.0,
                    "mB": 1.0,
                    "mA": 1.0
                }
            },
            {
                "key": "_EmissionColor",
                "value": {
                    "mR": 1.0,
                    "mG": 1.0,
                    "mB": 1.0,
                    "mA": 1.0
                }
            }
        ],
        "Textures": [
            {
                "key": "_Albedo",
                "value": 10843271291067005047
            },
            {
                "key": "_Height",
                "value": 8284371664055720392
            },
            {
                "key": "_Emission",
                "value": 6282740248790556484
            },
            {
                "key": "_Normal",
                "value": 6103955352727908512
            },
            {
                "key": "_Specular",
                "value": 10090063654452606702
            }
        ],
        "ShaderTypeID": 0
    }
}
```
## Translating GUID to readable name in editor
```c++
inline static std::map<std::string, std::string> mMatGuidToName{};
```
Populating map on init
```c++
    //Populate material guid to name dictionary
    for (auto directory : std::filesystem::directory_iterator("./Intermediate-Assets/Materials"))
    {
      if (!directory.is_directory())
      {
        //Acquire name of file
        std::filesystem::path relativePath = std::filesystem::absolute(directory.path());
        std::string fileName = relativePath.filename().string();

        if (fileName.find(".desc") != std::string::npos)
          continue;

        pvi::GUID materialGUID = std::stoull(relativePath.stem().string());
        std::string materialGUIDString = relativePath.stem().string();
        std::string matName = pvi::graphics::MaterialLoader::GetNameFromDescFile("Assets/Materials/" + materialGUIDString + ".mat.desc");
        mMatGuidToName.emplace(std::make_pair(fileName, matName));
      }
    }
```
## Non C++ QOL tool
Semaphores IRL

![](https://github.com/DerwinYan/NetVirtaInterview/blob/main/callToAction.png)

***

![](https://github.com/DerwinYan/NetVirtaInterview/blob/main/outcome.png)
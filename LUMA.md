## Overview
Atmospheric 3d puzzle game

Main role in team: Graphics lead handling rendering, light transport and post processing. Led team of 2 other graphics programmers and planned out tasks for sprints.  
Renderer features
- Deferred shading with light volumes
- Sphere vs Plane culling
- Cascaded shadows
- Bloom post processing based on Call of Duty: Advanced Warfare presentation
- Texture compression  
![](https://github.com/DerwinYan/Portfolio/blob/main/luma/luma1.png)
![](https://github.com/DerwinYan/Portfolio/blob/main/luma/luma2.png)

## Creating materials & passing data to shaders
Problem statement:
- Ensure CPU and GPU coherent data
- Store different uniforms for engine and editor usage
- Handle textures and other integral types

![](https://github.com/DerwinYan/Portfolio/blob/main/luma/materialOutline.png)

Material class
```c++
class Material
{
  //other stuff
  using VariantType = std::variant<bool, int, float, glm::vec2, glm::vec3, glm::vec4, Color, glm::mat3, glm::mat4, std::vector<glm::mat4>>;
  std::unordered_map<std::string, VariantType> mEditableUniforms{};
  std::unordered_map<std::string, VariantType> mPrivateUniforms{};
  std::array<std::pair<bool,std::shared_ptr<Texture>>, Shader::TextureSlots.size()> mTextureRef{ std::make_pair(false, nullptr) };
}
```
### Populating material uniforms
```c++
void Material::PopulateUniforms()
{
	for (auto const& [key, val] : mShaderRef->mNameToUniforms)
	{
		ASSERT(key[0] == '_' || key[0] == 'u', "Uniform name '{}' does not meet standard! \
			Public uniforms must start with '_' and private uniforms must start with 'u'", key);

		//Determine global or private uniform
		auto& tgtMap = (key[0] == '_') ? mEditableUniforms : mPrivateUniforms;

		switch (val.mType)
		{
		case GL_BOOL:
			tgtMap[val.mName] = false;
			break;
		case GL_INT:
			tgtMap[val.mName] = 0;
			break;
		case GL_FLOAT:
			tgtMap[val.mName] = 0.0f;
			break;
		case GL_FLOAT_VEC2:
			tgtMap[val.mName] = glm::vec2{ 0.0f };
			break;
		case GL_FLOAT_VEC3:
			tgtMap[val.mName] = glm::vec3{ 0.0f };
			break;
		case GL_FLOAT_VEC4:
			if (val.mName.find("Color") != std::string::npos)
				tgtMap[val.mName] = Color{};
			else
				tgtMap[val.mName] = glm::vec4{ 0.0f };
			break;
		case GL_SAMPLER_CUBE:
			mTextureRef[Shader::GetTextureSlot("_Skybox")].first = true;
			break;
		case GL_SAMPLER_2D:
			//Set default textures
			if (Shader::GetTextureSlot(key.c_str()) == 0)
			{
				mTextureRef[0].second = pvi::AssetManager<Texture>::Fetch(utils::Hash::FNV1AHash("DefaultWhite"))->Data();
				mTextureRef[0].first = true;
			}
			else if (Shader::GetTextureSlot(key.c_str()) == 1)
			{
				mTextureRef[1].second = pvi::AssetManager<Texture>::Fetch(utils::Hash::FNV1AHash("DefaultNormal"))->Data();
				mTextureRef[1].first = true;
			}
			else if (Shader::GetTextureSlot(key.c_str()) == 2)
			{
				mTextureRef[2].second = pvi::AssetManager<Texture>::Fetch(utils::Hash::FNV1AHash("DefaultBlack"))->Data();
				mTextureRef[2].first = true;
			}
			else  //Set default to black
			{
				int slot{ Shader::GetTextureSlot(key.c_str()) };
				mTextureRef[slot].second = pvi::AssetManager<Texture>::Fetch(utils::Hash::FNV1AHash("DefaultBlack"))->Data();
				mTextureRef[slot].first = true;
			}
			break;
		case GL_SAMPLER_2D_ARRAY:
			mTextureRef[Shader::GetTextureSlot(key.c_str())].first = true;
			break;
		default: break;
		}

		//Throw error if global uniform name doesnt meet standards
		ASSERT(key[0] != '_', "Uniform name '{}' does not meet standard."
			" Matrix uniforms must be private and start with 'u'!", val.mType);

		if (val.mType == GL_FLOAT_MAT3)      mPrivateUniforms[val.mName] = glm::mat3{ 1.0f };
		else if (val.mType == GL_FLOAT_MAT4)
		{
			if (val.mSize == 1)
				mPrivateUniforms[val.mName] = glm::mat4{ 1.0f };
			else
				mPrivateUniforms[val.mName] = std::vector<glm::mat4>(val.mSize, glm::mat4{ 1.0f });
		}
	}
}
```
### Updating uniform values (CPU side)
- Integral uniforms
```c++
  template<typename T>
  inline void Material::SetUniformValue(std::string const& name, T const& value) noexcept
  {
    auto &map = (name[0] == '_') ? mEditableUniforms : mPrivateUniforms;
    auto val = map.find(name);
    ASSERT(val != map.end(), "Uniform '{}' not found!", name);
    if (val != map.end())
      val->second = value;
  }
```
- Template specialization for textures
```c++
  template<>
  inline void 
  Material::SetUniformValue(std::string const& name, std::shared_ptr<Texture> const& value) noexcept
  {
    mTextureRef[Shader::GetTextureSlot(name.data())].second = std::move(value);
  }
```
### Invoking shader and sending data to GPU
```c++
  void Material::Invoke()
  {
    mShaderRef->Use();

    for (auto const& [key, val] : mEditableUniforms)
    {
      if (std::holds_alternative<bool>(val))           SetUniform(key, std::get<bool>(val));
      else if (std::holds_alternative<int>(val))       SetUniform(key, std::get<int>(val));
      else if (std::holds_alternative<float>(val))     SetUniform(key, std::get<float>(val));
      else if (std::holds_alternative<glm::vec2>(val)) SetUniform(key, std::get<glm::vec2>(val));
      else if (std::holds_alternative<glm::vec3>(val)) SetUniform(key, std::get<glm::vec3>(val));
      else if (std::holds_alternative<glm::vec4>(val)) SetUniform(key, std::get<glm::vec4>(val));
      else if (std::holds_alternative<Color>(val))     SetUniform(key, std::get<Color>(val));
    }

    for (auto const& [key, val] : mPrivateUniforms)
    {
      if (std::holds_alternative<bool>(val))                        SetUniform(key, std::get<bool>(val));
      else if (std::holds_alternative<int>(val))                    SetUniform(key, std::get<int>(val));
      else if (std::holds_alternative<float>(val))                  SetUniform(key, std::get<float>(val));
      else if (std::holds_alternative<glm::vec2>(val))              SetUniform(key, std::get<glm::vec2>(val));
      else if (std::holds_alternative<glm::vec3>(val))              SetUniform(key, std::get<glm::vec3>(val));
      else if (std::holds_alternative<glm::vec4>(val))              SetUniform(key, std::get<glm::vec4>(val));
      else if (std::holds_alternative<Color>(val))                  SetUniform(key, std::get<Color>(val));
      else if (std::holds_alternative<glm::mat3>(val))              SetUniform(key, std::get<glm::mat3>(val));
      else if (std::holds_alternative<glm::mat4>(val))              SetUniform(key, std::get<glm::mat4>(val));
      else if (std::holds_alternative<std::vector<glm::mat4>>(val)) SetUniform(key, std::get<std::vector<glm::mat4>>(val));
    }

    for (int i{}; i < static_cast<int>(mTextureRef.size()); ++i)
    {
      if (mTextureRef[i].second)
      {
        mTextureRef[i].second->Bind(i);
        SetUniform(Shader::GetTextureName(i), i);
      }
    }
  }
```

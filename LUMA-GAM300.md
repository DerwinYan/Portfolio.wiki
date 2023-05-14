## Overview
![](https://github.com/DerwinYan/NetVirtaInterview/blob/main/luma1.png)
![](https://github.com/DerwinYan/NetVirtaInterview/blob/main/luma2.png)

## Creating materials & passing data to shaders
Problem statement:
- Ensure CPU and GPU coherent data
- Store different uniforms for engine and editor usage
- Handle textures and other integral types

![](https://github.com/DerwinYan/NetVirtaInterview/blob/main/materialOutline.png)

Populating material uniforms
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
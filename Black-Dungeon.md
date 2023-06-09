## Overview
[Game gallery link](https://games.digipen.edu/games/black-dungeon)  
2D Narrative puzzle game

Main role in team: Graphics programmer
Renderer features:
- Mesh instancing
- Bloom, LUT, Vignette post processing
- 2d lighting with shadows

![](https://github.com/DerwinYan/Portfolio/blob/main/blackDungeon/1.png)
![](https://github.com/DerwinYan/Portfolio/blob/main/blackDungeon/2.png)

## Dynamic setting up of instancing data for different vertex arrays
```c++
#ifndef BATCHINGMANAGER_H
#define BATCHINGMANAGER_H

#include <MathLibrary/Vector2D.h>
#include <MathLibrary/Vector3D.h>
#include <GL/glew.h>
#include <vector>
#include <OKPCore/Assert.h>

namespace OKP
{
	namespace Graphics
	{
		template<typename VertexData>
		class BatchManager
		{
		public:
			GLuint vboID;
			GLuint vaoID;
			GLuint size;
			GLuint index;
			GLint maxTextures;
			GLuint textureIndex;
			std::vector<VertexData> data;
			std::vector<GLuint> textureID;
			
		public:
			BatchManager() {}

			///@brief		Creates a VBO and target VAO to link to
			///@param		Number of items the VBO can hold
			///@param		Target VAO to link VBO to
			BatchManager(GLuint targetCount, GLuint vaoID)
				: vaoID{ vaoID }, index{ 0 }, size{ targetCount },
				  textureIndex{ 0 }
			{
				glCreateBuffers(1, &vboID);
				glBindBuffer(GL_ARRAY_BUFFER, vboID);
				glNamedBufferStorage(vboID, sizeof(VertexData) * targetCount,
					nullptr, GL_DYNAMIC_STORAGE_BIT);
				glBindBuffer(GL_ARRAY_BUFFER, 0);

				//Texture ID container
				glGetIntegerv(GL_MAX_TEXTURE_IMAGE_UNITS, &maxTextures);
				textureID.resize(maxTextures);

				//Vertex's datas
				data.resize(targetCount);
			}

			///@brief		Setup VBO attributes
			///@param		Vector of pair of <Vertex attribute index, number of floats>
			void SetupAttributes(std::vector<std::pair<int, int>> const& attributes,
													bool isUnique = false)
			{
				//Check if there is same amount of data with desired VBO data
				int totalSize{};
				for (auto const& attrib : attributes)
				{
					totalSize += attrib.second * 4;
				}
				OKPAssertStrong((totalSize == sizeof(VertexData)),
					"Total attribute data does not match with desired VertexData!");

				//Create an interleave vertex layout that VAO can access
				glBindBuffer(GL_ARRAY_BUFFER, vboID);
				glBindVertexArray(vaoID);
				int totalOffset{};	//In Bytes
				for (size_t i{}; i < attributes.size(); ++i)
				{
					if (attributes[i].second <= 4)
					{
						//glEnableVertexArrayAttrib(vaoID, attributes[i].first);
						glEnableVertexArrayAttrib(vaoID, attributes[i].first);
						glVertexArrayVertexBuffer(vaoID, attributes[i].first, 
							vboID, totalOffset, sizeof(VertexData));
						glVertexArrayAttribFormat(vaoID, attributes[i].first, 
							attributes[i].second, GL_FLOAT, GL_FALSE, 0);
						glVertexArrayAttribBinding(vaoID, attributes[i].first, attributes[i].first);

						if (!isUnique)
							glVertexAttribDivisor(attributes[i].first, 1);
						totalOffset += 4 * attributes[i].second;
					}

					//Handle matrix (split into columns)
					else
					{
						int count{ 3 };
						if (!(attributes[i].second % 4)) count = 4;

						for (int idx{}; idx < count; ++idx)
						{
							int attribID{ attributes[i].first + idx };

							//glEnableVertexArrayAttrib(vaoID, attribID);
							glEnableVertexArrayAttrib(vaoID, attribID);
							glVertexArrayVertexBuffer(vaoID, attribID, vboID, 
								totalOffset, sizeof(VertexData));
							glVertexArrayAttribFormat(vaoID, attribID, count, 
								GL_FLOAT, GL_FALSE, 0);
							glVertexArrayAttribBinding(vaoID, attribID, attribID);

							if (!isUnique)
								glVertexAttribDivisor(attribID, 1);
							totalOffset += count * 4;
						}
					}
				}

				glBindBuffer(GL_ARRAY_BUFFER, 0);
				glBindVertexArray(0);
			}

			///@brief		Add an item into the VBO
			///@param		VertexData of item to be added
			///@return	True there is still available space in VBO
			bool AddData(VertexData const& vData)
			{
				data[index] = vData;

				if (++index == size || textureIndex == static_cast<GLuint>(maxTextures))
				{
					//FlushVBO();
					return false;
				}

				return true;
			}

			///@brief		Add a texture to VBO
			///@param		TextureID to be added
			///@return	Float casted index of the binded texture in the GPU
			float AddTextureID(GLuint texID)
			{
				for (int i{}; i < maxTextures; ++i)
				{
					//Get index
					if (texID == textureID[i]) return (float)i;
				}

				//add new id
				textureID[textureIndex] = texID;
				glBindTextureUnit(textureIndex, texID);
				return (float)textureIndex++;
			}

			///@brief		Binds VBO for drawing and resets counter
			void FlushVBO()
			{
				glBindBuffer(GL_ARRAY_BUFFER, vboID);
				glNamedBufferSubData(vboID, 0, sizeof(VertexData) * size, data.data());
				index = 0;
				textureIndex = 0;
			}

			///@brief		Unbinds all texture units
			void UnbindTextures()
			{
				for (int i{}; i < maxTextures; ++i)
				{
					textureID[i] = 0;
					glBindTextureUnit(i, 0);
				}
			}

			///@brief		Get nuber of entities to draw
			GLuint GetRenderCount() { return index; }
		};
	}
}

#endif // !BATCHINGMANAGER_H
```
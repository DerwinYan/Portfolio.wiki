## Overview
A variety of different spatial partitioning methods implemented
- BVH
- Adaptive Octree
- BSP

Top down Bounding Volume Hierarchy  
![](https://github.com/DerwinYan/Portfolio/blob/main/SpatialPart/bvh.png)  
Adaptive Octree with debug views  
![](https://github.com/DerwinYan/Portfolio/blob/main/SpatialPart/octree.png)
![](https://github.com/DerwinYan/Portfolio/blob/main/SpatialPart/octreeDebug.png)  
binary space partitioning  
![](https://github.com/DerwinYan/Portfolio/blob/main/SpatialPart/BSPDebug.png)

## Creating BVH (top down with Median extent/center and k-even splits)
```c++
void ConstructTopDownBVH(std::vector<Gameobject> &allGO, size_t numObj,
  SplitMethod splitMethod, int maxHeight, TreeNode* root)
{
  if (numObj > allGO.size()) return;  //Failsafe

  //Compute mega BV containing all BV
  std::vector<BoundingVolume*> tempBV{};
  for (auto const& x : allGO) tempBV.emplace_back(x.boundingVolume);
  BoundingVolume* megaBV{ CombineBV(tempBV, (int)numObj) };
  root->bv = megaBV;

  if (maxHeight == -1 && numObj == 1) root->type = TreeNode::NodeType::LEAF;
  else if (root->height == maxHeight || numObj == 1) root->type = TreeNode::NodeType::LEAF;
  

  else
  {
    root->type = TreeNode::NodeType::INTERNAL;

    int k = TopDownPartition(allGO, (int)numObj, splitMethod);

    //Failsafe - if partition amount = 0 or numObj, create leaf node
    if (k == 0 || k >= numObj)
    {
      root->type = TreeNode::NodeType::LEAF;
      return;
    }

    root->lChild = new TreeNode{};
    root->lChild->height = root->height + 1;
    root->rChild = new TreeNode{};
    root->rChild->height = root->height + 1;

    std::vector<Gameobject> tempLeft(allGO.begin(), allGO.end());
    ConstructTopDownBVH(tempLeft, k, splitMethod, maxHeight, root->lChild);

    std::vector<Gameobject> tempRight(allGO.begin() + k, allGO.end());
    ConstructTopDownBVH(tempRight, numObj-k, splitMethod, maxHeight, root->rChild);
  }
}

int TopDownPartition(std::vector<Gameobject> &allGO, int numObj, SplitMethod splitMethod)
{
  std::vector<BoundingVolume*> tempBV{};
  for (auto const& x : allGO) tempBV.emplace_back(x.boundingVolume);
  BoundingVolume* megaBv{ CombineBV(tempBV, numObj) };

  if (allGO[0].boundingVolume->shape == BoundingVolume::Shape::aabb)
    return TopDownPartitionAABB(allGO, numObj, splitMethod, (BoundingAABB*)megaBv);
  else
    return TopDownPartitionSphere(allGO, numObj, splitMethod, (BoundingSphere*)megaBv);
}

int TopDownPartitionAABB(std::vector<Gameobject> &allGO, int numObj, SplitMethod splitMethod, BoundingAABB *bv)
{
  //Determine split axis
  int splitAxis{};
  glm::vec3 extends{ bv->max - bv->min };
  if (extends.y > extends.x && extends.y > extends.z) splitAxis = 1;
  else if (extends.z > extends.x && extends.z > extends.y) splitAxis = 2;

  if (splitMethod == SplitMethod::MEDIAN_CENTER)
  {
    float medianAmt{};

    std::sort(allGO.begin(), allGO.begin() + numObj,
      [splitAxis](Gameobject const& lhs, Gameobject const& rhs)
      {
        float lhsCenter{ (static_cast<BoundingAABB*>(lhs.boundingVolume)->max[splitAxis] + 
                         static_cast<BoundingAABB*>(lhs.boundingVolume)->min[splitAxis]) * 0.5f };
        float rhsCenter{ (static_cast<BoundingAABB*>(rhs.boundingVolume)->max[splitAxis] +
                         static_cast<BoundingAABB*>(rhs.boundingVolume)->min[splitAxis]) * 0.5f };
        return lhsCenter < rhsCenter;
      }
    );

    int medianIdx{ (int)(numObj / 2) };
    medianAmt = (static_cast<BoundingAABB*>(allGO[medianIdx].boundingVolume)->max[splitAxis] +
                static_cast<BoundingAABB*>(allGO[medianIdx].boundingVolume)->min[splitAxis]) * 0.5f;

    int partitionAmt{};
    for (auto const& x : allGO)
    {
      BoundingAABB* goBV{ static_cast<BoundingAABB*>(x.boundingVolume) };
      float center{ (goBV->max[splitAxis] + goBV->min[splitAxis]) * 0.5f };
      if (center >= medianAmt)
      {
        delete bv;
        return partitionAmt;
      }
      ++partitionAmt;
    }
  }

  else if (splitMethod == SplitMethod::MEDIAN_EXTENT)
  {
    float medianAmt{};

    std::sort(allGO.begin(), allGO.begin() + numObj,
      [splitAxis](Gameobject const& lhs, Gameobject const& rhs)
      {
        float lhsCenter{ (static_cast<BoundingAABB*>(lhs.boundingVolume)->max[splitAxis] +
                         static_cast<BoundingAABB*>(lhs.boundingVolume)->min[splitAxis]) * 0.5f };
        float rhsCenter{ (static_cast<BoundingAABB*>(rhs.boundingVolume)->max[splitAxis] +
                         static_cast<BoundingAABB*>(rhs.boundingVolume)->min[splitAxis]) * 0.5f };
        return lhsCenter < rhsCenter;
      }
    );

    medianAmt = (bv->max[splitAxis] + bv->min[splitAxis]) * 0.5f;

    int partitionAmt{};
    for (auto const& x : allGO)
    {
      BoundingAABB* goBV{ static_cast<BoundingAABB*>(x.boundingVolume) };
      float center{ (goBV->max[splitAxis] + goBV->min[splitAxis]) * 0.5f };
      if (center >= medianAmt)
      {
        delete bv;
        return partitionAmt;
      }
      ++partitionAmt;
    }
  }
  
  //K_EVEN
  else
  {
    //Split how many times
    int kSplit{ 6 };
    glm::vec3 megaExtend{ bv->max - bv->min };
    megaExtend *= 0.5f;
    float megaSA{ 8.0f * ((megaExtend[0] * megaExtend[1]) +
        (megaExtend[0] * megaExtend[2]) + (megaExtend[1] * megaExtend[2])) };

    std::sort(allGO.begin(), allGO.begin() + numObj,
      [splitAxis](Gameobject const& lhs, Gameobject const& rhs)
      {
        float lhsCenter{ (static_cast<BoundingAABB*>(lhs.boundingVolume)->max[splitAxis] +
                         static_cast<BoundingAABB*>(lhs.boundingVolume)->min[splitAxis]) * 0.5f };
        float rhsCenter{ (static_cast<BoundingAABB*>(rhs.boundingVolume)->max[splitAxis] +
                         static_cast<BoundingAABB*>(rhs.boundingVolume)->min[splitAxis]) * 0.5f };
        return lhsCenter < rhsCenter;
      }
    );

    float minCost{ FLT_MAX };
    float minPartitionAmt{};

    for (int i{1}; i < kSplit; ++i)
    {
      float section{ extends[splitAxis] / (float)kSplit };
      float splitPoint{ bv->min[splitAxis] + section * (float)i };
      float cost{};
      int partitionAmt{};

      for (auto const& x : allGO)
      {
        BoundingAABB* goBV{ static_cast<BoundingAABB*>(x.boundingVolume) };
        float center{ (goBV->max[splitAxis] + goBV->min[splitAxis]) * 0.5f };
        if (center >= splitPoint)
        {
          break;
        }
        ++partitionAmt;
      }

      if (partitionAmt == 0 || partitionAmt == numObj) continue;

      
      std::vector<BoundingVolume*> tempBV{};
      for (auto const& x : allGO) tempBV.emplace_back(x.boundingVolume);
      BoundingAABB* leftBV{ (BoundingAABB*)CombineBV(tempBV, partitionAmt) };

      tempBV.clear();
      std::vector<Gameobject> rightGO(allGO.begin() + partitionAmt, allGO.end());
      for (auto const& x : rightGO) tempBV.emplace_back(x.boundingVolume);
      BoundingAABB* rightBV{ (BoundingAABB*)CombineBV(tempBV, numObj - partitionAmt) };

      glm::vec3 lHalfExtent{ leftBV->max - leftBV->min };
      lHalfExtent *= 0.5f;
      glm::vec3 rHalfExtent{ rightBV->max - rightBV->min };
      rHalfExtent *= 0.5f;

      float leftCost{ partitionAmt * ((8.0f * ((lHalfExtent[0] * lHalfExtent[1]) +
        (lHalfExtent[0] * lHalfExtent[2]) + (lHalfExtent[1] * lHalfExtent[2]))) / megaSA) };
      float rightCost{ (numObj - partitionAmt) * ((8.0f * ((rHalfExtent[0] * rHalfExtent[1]) +
        (rHalfExtent[0] * rHalfExtent[2]) + (rHalfExtent[1] * rHalfExtent[2]))) / megaSA) };
      cost = leftCost + rightCost;
      if (cost < minCost)
      {
        minCost = cost;
        minPartitionAmt = (float)partitionAmt;
      }

      delete leftBV;
      delete rightBV;
    }
    
    delete bv;
    return (int)minPartitionAmt;
  }
  
  //if all fails
  return 1;
}
```


## Iterative adding triangle into octree
```c++
void InsertTriangle(Octree* baseOct, Triangle const& tri, std::vector<glm::vec3>& verts, 
  std::vector<unsigned>& idx, int const maxTri)
{
  std::stack<TriStack> stack{};

  stack.push({ baseOct, tri, 0 });
  while (stack.size())
  {
    TriStack const top{ stack.top() };
    stack.pop();
    //Node is full, spread out to children
    if ((int)top.oct->idxs.size() / 3 >= maxTri)
    {
      //CreateOctreeChild(top.oct);
      top.oct->isLeaf = false;
      for (size_t i{}; i < top.oct->idxs.size(); i += 3)
      {
        stack.push(TriStack
          {
            top.oct,
            {
              verts[top.oct->idxs[i]], verts[top.oct->idxs[i + 1]], verts[top.oct->idxs[i + 2]],
              top.oct->idxs[i], top.oct->idxs[i + 1], top.oct->idxs[i + 2]
            },
            0,0
          });
      }
      stack.push(top);  //push back top to do the loop again
      top.oct->idxs.clear();  //reset octree node
      continue;
    }

    //Leaf node, add triangle inside
    if (top.oct->isLeaf)
    {
      for (auto const& t : top.tri.idx) top.oct->idxs.emplace_back(t);
      continue;
    }

    if (top.splitOrder != 3)
    {
      glm::vec3 plane{ 0.0f };
      plane[top.splitOrder] = 1.0f;
      vertVec front{}; idxVec frontID{};
      vertVec back{}; idxVec backID{};
      SplitTriangle({ plane, top.oct->center[top.splitOrder] }, top.tri, front, frontID, back, backID, verts, idx);

      //Push each triangle into stack
      for (size_t i{}; i < frontID.size(); i += 3)
      {
        stack.push(TriStack
        {
          top.oct,
          {
            verts[frontID[i]], verts[frontID[i + 1]], verts[frontID[i + 2]],
            frontID[i], frontID[i + 1], frontID[i + 2]
          },
          top.splitOrder + 1,
          top.insertOrder | 0 << top.splitOrder
        });
      }

      for (size_t i{}; i < backID.size(); i += 3)
      {
        stack.push(TriStack
        {
        top.oct,
        {
          verts[backID[i]], verts[backID[i + 1]], verts[backID[i + 2]],
          backID[i], backID[i + 1], backID[i + 2]
        },
        top.splitOrder + 1,
        top.insertOrder | 1 << top.splitOrder
        });
      }
    }

    else
    {
      //Insert triangle into target
      if (top.oct->childNodes[top.insertOrder] == nullptr)
      {
        top.oct->childNodes[top.insertOrder] = new Octree{};
        glm::vec3 offset{};
        glm::vec3 step{ top.oct->halfExtent * 0.5f };
        offset.x = ((top.insertOrder & 1) ? -step.x : step.x);
        offset.y = ((top.insertOrder & 2) ? -step.y : step.y);
        offset.z = ((top.insertOrder & 4) ? -step.z : step.z);
        top.oct->childNodes[top.insertOrder]->center = top.oct->center + offset;
        top.oct->childNodes[top.insertOrder]->halfExtent = step;
      }
      stack.push(TriStack{ top.oct->childNodes[top.insertOrder], top.tri, 0,0 });
    }
  }
}
```


## Creating BSP
```c++
void CreateBSP(std::vector<Gameobject>& allGO, int const maxTri)
{
  size_t totalVerts{};
  size_t totalIndice{};
  for (auto const& x : allGO)
  {
    totalVerts += x.mesh->vertices.size();
    totalIndice += x.mesh->indices.size();
  }
  std::vector<glm::vec3> verts{}; verts.reserve(totalVerts);
  std::vector<unsigned> idx{}; idx.reserve(totalIndice);

  //Populate world vertices and indices
  for (auto& x : allGO)
  {
    PopulateWorldTriangle(x, verts, idx);
  }

  //Create base BSP
  BSP* baseBSP{ new BSP{} };
  csd3150::assetManager::AddAsset("bsp", baseBSP);

  //Insert triangle by triangle
  for (unsigned i{}, end{ (unsigned)idx.size() }; i < end; i += 3)
  {
    BspInsert(baseBSP, Triangle{ verts[idx[i]], verts[idx[i + 1]], verts[idx[i + 2]],
      idx[i], idx[i + 1], idx[i + 2] }, verts, idx, maxTri);
  }
  csd3150::assetManager::AddAsset("bspMesh", Mesh{ verts, idx });
}

void BspInsert(BSP* baseBSP, Triangle const& tri, std::vector<glm::vec3>& verts, std::vector<unsigned>& idx, int const maxTri)
{
  std::stack<BspStack> stack{};
  stack.push({ baseBSP, tri});

  int recurseCt{};
  static int splitCt{};

  while (stack.size())
  {
    ++recurseCt;
    BspStack const top{ stack.top() };
    stack.pop();

    //Internal node
    if (top.bsp->child[0] != nullptr)
    {
      ++splitCt;
      vertVec front{}; idxVec frontID{};
      vertVec back{}; idxVec backID{};
      SplitTriangle(top.bsp->splitPlane, top.tri, front, frontID, back, backID, verts, idx);
      //Push each triangle into stack
      if (frontID.size() % 3 || backID.size() % 3) 
        continue;

      for (size_t i{}; i < frontID.size(); i += 3)
      {
        stack.push(BspStack
          {
            top.bsp->child[0],
            {
              verts[frontID[i]], verts[frontID[i + 1]], verts[frontID[i + 2]],
              frontID[i], frontID[i + 1], frontID[i + 2]
            }
          });
      }

      for (size_t i{}; i < backID.size(); i += 3)
      {
        stack.push(BspStack
          {
            top.bsp->child[1],
            {
              verts[backID[i]], verts[backID[i + 1]], verts[backID[i + 2]],
              backID[i], backID[i + 1], backID[i + 2]
            }
          });
      }

      continue;
    }

    //Leaf node
    else
    {
      //If full
      if ((int)top.bsp->idxs.size() / 3 >= maxTri)
      {
        for (int i{}; i < 2; ++i) top.bsp->child[i] = new BSP{ .capacityMult{top.bsp->capacityMult + 1} };

        //Populate stack
        for (size_t i{}; i < top.bsp->idxs.size(); i += 3)
        {
          stack.push(BspStack
          {
            top.bsp,
            {
              verts[top.bsp->idxs[i]], verts[top.bsp->idxs[i + 1]], verts[top.bsp->idxs[i + 2]],
              top.bsp->idxs[i], top.bsp->idxs[i + 1], top.bsp->idxs[i + 2]
            }
          });
        }

        

        //Determine splitplane normal
        size_t midTri{ rand() % top.bsp->idxs.size() / 3};
        glm::vec3 normal{ glm::cross(verts[top.bsp->idxs[1 + midTri * 3]] - verts[top.bsp->idxs[midTri * 3]],
          verts[top.bsp->idxs[2 + midTri * 3]] - verts[top.bsp->idxs[midTri * 3]]) };
        normal = glm::normalize(normal);
        
        float dist{ glm::dot(normal, verts[top.bsp->idxs[midTri * 3]]) };
        top.bsp->splitPlane = glm::vec4{ normal, dist };
        top.bsp->idxs.clear();  //reset bsp node
        stack.push(top);  //push back top to do the loop again
        continue;
      }

      else
      {
        for (auto const& t : top.tri.idx) top.bsp->idxs.emplace_back(t);
        continue;
      }
    }
  }
}
```
## Overview
Page memory allocator that can be used in any project. Targeted for c++17 onwards. Allocator can have a maximum of 64 objects in a single page before needing to create a new page.  

```c++
#include <forward_list>
#include <climits>

///@brief   Custom allocator class that uses a forward list to contain memory pools
///@param   TDataType - What type is the pool made for
///@param   TFlags - How many elements can the pool hold at a time (in terms of type size)
template <typename TDataType, typename TFlags>
class allocator {
public:
	using value = TDataType;
	using pointer = value*;

private:
	inline static constexpr int FREE{ 0 };
	inline static constexpr int USED{ 1 };
	inline static constexpr size_t SIZE{ sizeof(TFlags) * CHAR_BIT };
	struct Pool
	{
		TFlags size{};
		TDataType data[SIZE];

	};
	std::forward_list<Pool> data{};

	///@brief   Checks and get the position of avaiable space in memory pool
	///@param   Bitfield containing data of used space in pool
	///@param   Size to be allocated in pool
	///@return  Returns index of pool to be allocated from, if space does not exist
	///         returns -1 instead
	int GetIndexAvailable(TFlags bitField, size_t count) noexcept;

	///@brief   Creates a new pool in the forward list
	void CreateNewPool();

	///@brief   Sets the bitfield to reflect the state of used memory in the pool
	///@param   State - use FREE and USED definitions
	void SetBits(TFlags& bitField, int state,
		int position, size_t count) noexcept;


public:

	///@brief   Allocates a certain size from the memory pool. If there is not enough
	///         space in the pool, a new pool is created in the forward list.
	///@return  Pointer to allocated memory
	///@exception   If size to allocate is more any pool is able to handle, std::bad_alloc
	///             is thrown
	pointer allocate(size_t bytes);

	///@brief   Deallocates memory from a pool. If the pool is empty, it is destroyed
	///@param   Pointer of allocated memory
	/// @exception   If address does not exist on the pool, std::bad_alloc is thrown
	void deallocate(pointer ptr, size_t bytes);
};


//==============================
//  ALLOCATOR IMPLEMENTATION  //
//==============================

template <typename TDataType, typename TFlags>
typename allocator<TDataType, TFlags>::pointer
	allocator<TDataType, TFlags>::allocate(size_t bytes)
{
	if (bytes > SIZE)
	{
		throw std::bad_alloc();
	}

	if (data.empty())
	{
		CreateNewPool();
		int index{ GetIndexAvailable(data.front().size, bytes) };
		SetBits(data.front().size, USED, index, bytes);

		return data.front().data;
	}

	//Check if there is avaiable space in pool
	for (auto it{ data.begin() }, end{ data.end() }; it != end; ++it)
	{
		int index{ GetIndexAvailable(it->size, bytes) };

		//Not enough space available in pool
		if (index == -1)
		{
			auto tmpIT{ it };
			if (++tmpIT == end)
			{
				CreateNewPool();
				int index{ GetIndexAvailable(data.front().size, bytes) };
				SetBits(data.front().size, USED, index, bytes);

				return data.front().data;
			}
		}

		//Found space in pool
		else
		{
			SetBits(data.front().size, USED, index, bytes);

			return it->data + index;
		}
	}
	return nullptr;
}

template <typename TDataType, typename TFlags>
void
	allocator<TDataType, TFlags>::deallocate(pointer ptr, size_t bytes)
{
	if (bytes > SIZE) throw std::bad_alloc();
	for (auto& x : data)
	{
		for (size_t i{}; i < SIZE; ++i)
		{
			if (x.data + i == ptr)
			{
				SetBits(x.size, FREE, i, bytes);
				if (!x.size)
				{
					data.pop_front();
				}
				return;
			}
		}
	}

	//Failed to find address
	throw std::bad_alloc();
}

template <typename TDataType, typename TFlags>
int
	allocator<TDataType, TFlags>::GetIndexAvailable(TFlags bitField, size_t count) noexcept
{
	size_t free{};

	for (size_t i{}; i < SIZE; ++i)
	{
		bitField& (1 << i) ? free = 0 : ++free;
		if (free == count) return static_cast<int>(i - (count - 1));
	}

	return -1;
}

template <typename TDataType, typename TFlags>
void
	allocator<TDataType, TFlags>::CreateNewPool()
{
	data.emplace_front(Pool{});
}

template <typename TDataType, typename TFlags>
void
	allocator<TDataType, TFlags>::SetBits(TFlags& bitField, int state,
		int position, size_t count) noexcept
{
	//Set to USED
	if (state)
	{
		for (size_t i{}; i < count; ++i)
			bitField |= 1 << (position + i);
	}

	//Set to FREE
	else
	{
		for (size_t i{}; i < count; ++i)
			bitField &= ~(1 << (position + i));
	}
}
```
## Overview
A small demo tutorial of a popular mod called Mekanism in Minecraft. This was made in Unity with C# and exported to WebXR with DePanther exporter.  The WebXR application is then hosted on localhost https server. A short demo video can be found below.  
[Project video](https://www.youtube.com/watch?v=3A68fLgSeFU)  
![](https://github.com/DerwinYan/Portfolio/blob/main/mcvr/1.png)
![](https://github.com/DerwinYan/Portfolio/blob/main/mcvr/2.png)  

## Inventory system
An super simple inventory system was created to mimic Minecraft's inventory system. The code snippet below shows how it was implemented.
```c#
using System;
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class InventoryManager : MonoBehaviour
{
	public InventorySlot[] slots;
	public ControllerManager controllerManager;
	public Transform currSlotUI;
	public NarrationController nc;
	public Animator animControl;

	public AudioSource audioSource;
	public AudioClip pockSFX;

	public int currSlot = 0;

	[System.Serializable]
	public struct ItemDB
	{
		public ItemData.ItemType type;
		public Sprite image;
	};
	public ItemDB[] itemDB;

	[Serializable]
	public struct HandDB
	{
		public ItemData.ItemType itemType;
		public GameObject entity;
	}

	public HandDB[] handDB;

	[Serializable]
	public struct InventoryDB
	{
		public ItemData.ItemType type;
		public int count;
	}

	public InventoryDB[] inventoryDB = new InventoryDB[9];

	public InventoryDB GetItemHeld() { return inventoryDB[currSlot]; }
	
	// Update is called once per frame
	void Update()
	{
		//Move inv left
		if (controllerManager.GetRightStickRightTrigger()) 
		{
			currSlot = (currSlot + 1) % slots.Length;
			currSlotUI.transform.position = slots[currSlot].transform.position;
			UpdateHand();
		}

		//Move inv right
		if (controllerManager.GetRightStickLeftTrigger())
		{
			--currSlot;
			currSlot = currSlot < 0 ? slots.Length-1 : currSlot;
			currSlotUI.transform.position = slots[currSlot].transform.position;
			UpdateHand();
		}
	}

	void UpdateHand()
	{
		for (int i=0; i<handDB.Length; i++) 
		{
			if (handDB[i].itemType != inventoryDB[currSlot].type)
				handDB[i].entity.SetActive(false);

			else handDB[i].entity.SetActive(true);
		}

		if (GetItemHeld().type == ItemData.ItemType.NONE)
			animControl.SetTrigger("Empty");
		else
			animControl.SetTrigger("Hold");
	}

	void UpdateGUI(int slotID, Sprite sprite, int totalCount)
	{
		slots[slotID].SetSprite(sprite);
		slots[slotID].SetCount(totalCount);
	}

	public Sprite GetSpriteFromDB(ItemData.ItemType type)
	{
		for (int i = 0; i < itemDB.Length; i++) 
		{
			if (type == itemDB[i].type) 
			{
				return itemDB[i].image;
			}
		}
		return null;
	}

	public void AddItem(ItemData item)
	{
		//Find if item exist
		bool isFound = false;
		for (int i = 0; i < inventoryDB.Length; ++i)
		{
			if (item.itemType == inventoryDB[i].type)
			{
				inventoryDB[i].count += item.count;
				isFound = true;

				//Update GUI
				UpdateGUI(i, GetSpriteFromDB(inventoryDB[i].type), inventoryDB[i].count);

				break;
			}
		}

		//Add to current slot if able
		if (!isFound)
		{
			if (inventoryDB[currSlot].type == ItemData.ItemType.NONE)
			{
				inventoryDB[currSlot].count = item.count;
				inventoryDB[currSlot].type = item.itemType;
				//Display currently held item
				UpdateHand();
				UpdateGUI(currSlot, GetSpriteFromDB(inventoryDB[currSlot].type), inventoryDB[currSlot].count);
			}

			else
			{
				int emptySlot = 0;
				for (int i = 0; i < inventoryDB.Length; ++i)
				{
					if (inventoryDB[i].type == ItemData.ItemType.NONE)
					{
						emptySlot = i;
						break;
					}
				}

				inventoryDB[emptySlot].count = item.count;
				inventoryDB[emptySlot].type = item.itemType;
				//Update GUI
				UpdateGUI(emptySlot, GetSpriteFromDB(inventoryDB[emptySlot].type), inventoryDB[emptySlot].count);
			}
		}
		nc.OnPickItemUpdate();

		audioSource.pitch = 1.5f;
		audioSource.clip = pockSFX;
		audioSource.Play();
	}

	public void AddItem(ItemData.ItemType type, int count)
	{
		ItemData item = new ItemData();
		item.count = count;
		item.itemType = type;
		AddItem(item);
	}

	public void RemoveItem()
	{
		//Remove all from current slot
		inventoryDB[currSlot].count = 0;
		inventoryDB[currSlot].type = ItemData.ItemType.NONE;
		UpdateHand();
		UpdateGUI(currSlot, null, 0);
		nc.OnRemoveItemUpdate();

		audioSource.pitch = 0.5f;
		audioSource.clip = pockSFX;
		audioSource.Play();
	}

	public int GetInventory(ItemData.ItemType type)
	{
		for (int i = 0; i < inventoryDB.Length; ++i)
			if (inventoryDB[i].type == type)
				return inventoryDB[i].count;
		return 0;
	}
}
```
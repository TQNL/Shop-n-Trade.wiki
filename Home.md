Shop 'n Trade is a feature-rich Minecraft datapack designed to streamline and enhance trading and shop management within the game. This datapack empowers players to create, manage, and interact with in-game shops effortlessly, incorporating a range of automation and user-friendly features.

# Shop Creation and Management

Shops are automatically created when a player interacts with a sign placed on a chest, barrel, or shulker box. The sign must include the shop owner's name, the quantity of items available, and the pricing details. The system allows flexibility in the format of these details, automatically detecting and validating the information to ensure a smooth setup. The item to be sold is determined based on the contents of the shop container, eliminating the need for manual item setup and simplifying the shop creation process.

## Sign format
| 1 | In-game username | Must be spelled exactly correctly.                                                                                                      |
|---|------------------|-----------------------------------------------------------------------------------------------------------------------------------------|
| 2 | Amount           | Number of items sold per batch; must strictly be a number on this line.                                                                 |
| 3 | Item             | The item sold is written on the sign automatically, make sure to have items in the shop first.                                          |
| 4 | Price            | The format of the price can be pretty loose, line must start with a number and then any letters can come after that. 0 means it's free. |

### Example:
![image](https://github.com/user-attachments/assets/13ad5280-ef1d-412e-9464-d28d0eb053a6)


# Enhanced Buying Experience

Purchasing items is streamlined through a right-click purchase mechanism, where players can buy items by right-clicking the shop sign. If the item being sold contains additional NBT data, such as enchantments or nested items within a shulker box, the system provides a confirmation message with detailed information before completing the transaction. This ensures that items with NBT data are accurately detected and processed, resulting in a reliable and transparent transaction experience.

# Security and Anti-Griefing Measures

To prevent griefing, players near a shop are automatically placed in Adventure mode, which prevents them from breaking or interacting with the shop in unintended ways. If a player becomes trapped due to this feature, they can escape using the `/trigger trapped_in_shop` command. Shops are locked by default to prevent unauthorized access. When a shop owner clicks on their shop sign, the shop unlocks, allowing them to manage the shop. During this time, if the stocked item is changed, the shop automatically updates to reflect the new item. The shop is then relocked either on a subsequent click or when the shop owner leaves the area.

# Profit Collection and Notifications

Shopkeepers can collect their profits by interacting with the shop sign. Profits, along with any waste items (items not intended to be sold), are stored within the shop and can be collected with a double-click. The datapack also includes an alert system that notifies the shopkeeper if a shop runs out of stock. These alerts are delivered when the shopkeeper is online and not AFK, ensuring timely restocking.

# Automated and Improved Systems

The datapack includes several automated systems designed to reduce manual intervention and improve shop management. Shops are created automatically based on the sign’s content and the items in the container, simplifying the process. The system also includes robust algorithms for validating item prices and stock levels, which automatically correct or flag any invalid entries. This ensures that shops operate smoothly and accurately.
# 1. 清理舊資料夾並下載 Fabric 1.20.1 官方基礎範本
if (Test-Path "TeardownMod") { Remove-Item -Path "TeardownMod" -Recurse -Force }
Write-Host "正在下載 Fabric 1.20.1 開發範本..." -ForegroundColor Cyan
Invoke-WebRequest -Uri "https://github.com" -OutFile "template.zip"
Expand-Archive -Path "template.zip" -DestinationPath "." -Force
Remove-Item "template.zip"
Rename-Item -Path "fabric-example-mod-1.20.1" -NewName "TeardownMod"
Set-Location "TeardownMod"

# 2. 建立專案目錄結構
Remove-Item -Path "src\main\java\*" -Recurse -Force
New-Item -ItemType Directory -Path "src\main\java\com\example\teardown" -Force | Out-Null
New-Item -ItemType Directory -Path "src\main\resources\assets\teardown-mod\lang" -Force | Out-Null
New-Item -ItemType Directory -Path "src\main\resources\assets\teardown-mod\models\item" -Force | Out-Null

# 3. 寫入 gradle.properties
Set-Content -Path "gradle.properties" -Value @"
org.gradle.jvmargs=-Xmx2G
minecraft_version=1.20.1
yarn_mappings=1.20.1+build.10
loader_version=0.15.11
fabric_version=0.92.2+1.20.1
mod_version=1.1.0
maven_group=com.example
archives_base_name=teardown-mod
"@

# 4. 寫入 fabric.mod.json
Set-Content -Path "src\main\resources\fabric.mod.json" -Value @"
{
  "schemaVersion": 1,
  "id": "teardown-mod",
  "version": "`${version}",
  "name": "Teardown Physics & Tools",
  "description": "Structural collapse physics, Sledgehammer, Pipe Bombs, and Teardown Backpack.",
  "authors": ["CustomDev"],
  "license": "MIT",
  "environment": "*",
  "entrypoints": {
    "main": ["com.example.teardown.TeardownMod"]
  },
  "depends": {
    "fabricloader": ">=0.15.0",
    "minecraft": "~1.20.1",
    "java": ">=17",
    "fabric-api": "*"
  }
}
"@

# 5. 寫入語系檔與物品模型 (借用原版材質確保顯示正常)
Set-Content -Path "src\main\resources\assets\teardown-mod\lang\zh_tw.json" -Value @"
{
  "item.teardown-mod.sledgehammer": "拆遷大錘",
  "item.teardown-mod.pipe_bomb": "拆遷炸彈",
  "item.teardown-mod.teardown_backpack": "拆遷工具箱"
}
"@

Set-Content -Path "src\main\resources\assets\teardown-mod\models\item\sledgehammer.json" -Value @"
{
  "parent": "minecraft:item/handheld",
  "textures": { "layer0": "minecraft:item/iron_axe" }
}
"@

Set-Content -Path "src\main\resources\assets\teardown-mod\models\item\pipe_bomb.json" -Value @"
{
  "parent": "minecraft:item/generated",
  "textures": { "layer0": "minecraft:item/fire_charge" }
}
"@

Set-Content -Path "src\main\resources\assets\teardown-mod\models\item\teardown_backpack.json" -Value @"
{
  "parent": "minecraft:item/generated",
  "textures": { "layer0": "minecraft:item/bundle" }
}
"@

# 6. 寫入包含物理倒塌、專屬工具與專屬背包的 Java 主程式
Set-Content -Path "src\main\java\com\example\teardown\TeardownMod.java" -Value @"
package com.example.teardown;

import net.fabricmc.api.ModInitializer;
import net.fabricmc.fabric.api.event.player.PlayerBlockBreakEvents;
import net.fabricmc.fabric.api.item.v1.FabricItemSettings;
import net.fabricmc.fabric.api.itemgroup.v1.ItemGroupEvents;
import net.minecraft.block.Block;
import net.minecraft.block.BlockState;
import net.minecraft.block.Blocks;
import net.minecraft.entity.FallingBlockEntity;
import net.minecraft.entity.TntEntity;
import net.minecraft.entity.player.PlayerEntity;
import net.minecraft.entity.player.PlayerInventory;
import net.minecraft.inventory.Inventories;
import net.minecraft.inventory.SimpleInventory;
import net.minecraft.item.Item;
import net.minecraft.item.ItemGroups;
import net.minecraft.item.ItemStack;
import net.minecraft.item.ItemUsageContext;
import net.minecraft.item.Items;
import net.minecraft.nbt.NbtCompound;
import net.minecraft.registry.Registries;
import net.minecraft.registry.Registry;
import net.minecraft.screen.GenericContainerScreenHandler;
import net.minecraft.screen.NamedScreenHandlerFactory;
import net.minecraft.screen.ScreenHandler;
import net.minecraft.server.world.ServerWorld;
import net.minecraft.sound.SoundCategory;
import net.minecraft.sound.SoundEvents;
import net.minecraft.text.Text;
import net.minecraft.util.ActionResult;
import net.minecraft.util.Hand;
import net.minecraft.util.Identifier;
import net.minecraft.util.TypedActionResult;
import net.minecraft.util.collection.DefaultedList;
import net.minecraft.util.math.BlockPos;
import net.minecraft.util.math.Direction;
import net.minecraft.util.math.Vec3d;
import net.minecraft.world.World;

import java.util.*;

public class TeardownMod implements ModInitializer {

    public static final String MOD_ID = "teardown-mod";

    public static final Item SLEDGEHAMMER = new SledgehammerItem(new FabricItemSettings().maxCount(1));
    public static final Item PIPE_BOMB = new PipeBombItem(new FabricItemSettings().maxCount(16));
    public static final Item TEARDOWN_BACKPACK = new TeardownBackpackItem(new FabricItemSettings().maxCount(1));

    private static final Set<Block> GROUND_BLOCKS = Set.of(
            Blocks.BEDROCK, Blocks.STONE, Blocks.DEEPSLATE,
            Blocks.DIRT, Blocks.GRASS_BLOCK, Blocks.SAND, Blocks.GRAVEL
    );
    private static final int MAX_CLUSTER_SIZE = 250;

    @Override
    public void onInitialize() {
        Registry.register(Registries.ITEM, new Identifier(MOD_ID, "sledgehammer"), SLEDGEHAMMER);
        Registry.register(Registries.ITEM, new Identifier(MOD_ID, "pipe_bomb"), PIPE_BOMB);
        Registry.register(Registries.ITEM, new Identifier(MOD_ID, "teardown_backpack"), TEARDOWN_BACKPACK);

        ItemGroupEvents.modifyEntriesEvent(ItemGroups.TOOLS).register(content -> {
            content.add(TEARDOWN_BACKPACK);
            content.add(SLEDGEHAMMER);
            content.add(PIPE_BOMB);
        });

        PlayerBlockBreakEvents.AFTER.register((world, player, pos, state, blockEntity) -> {
            if (!world.isClient() && world instanceof ServerWorld serverWorld) {
                triggerStructuralCheck(serverWorld, pos);
            }
        });
    }

    // --- 專屬背包：拆遷工具箱 (27格 NBT 儲存 + 首次開啟自動配發工具) ---
    public static class TeardownBackpackItem extends Item {
        public TeardownBackpackItem(Settings settings) { super(settings); }

        @Override
        public TypedActionResult<ItemStack> use(World world, PlayerEntity user, Hand hand) {
            ItemStack stack = user.getStackInHand(hand);
            if (!world.isClient()) {
                world.playSound(null, user.getBlockPos(), SoundEvents.ITEM_ARMOR_EQUIP_LEATHER, SoundCategory.PLAYERS, 1.0f, 1.0f);

                SimpleInventory inv = new SimpleInventory(27) {
                    @Override
                    public void markDirty() {
                        super.markDirty();
                        DefaultedList<ItemStack> list = DefaultedList.ofSize(27, ItemStack.EMPTY);
                        for (int i = 0; i < 27; i++) {
                            list.set(i, this.getStack(i));
                        }
                        Inventories.writeNbt(stack.getOrCreateNbt(), list);
                    }
                };

                NbtCompound nbt = stack.getOrCreateNbt();
                if (!nbt.getBoolean("Initialized")) {
                    // 第一次打開背包時，自動塞滿 Teardown 初始裝備
                    inv.setStack(0, new ItemStack(SLEDGEHAMMER));
                    inv.setStack(1, new ItemStack(PIPE_BOMB, 16));
                    inv.setStack(2, new ItemStack(Items.TNT, 16));
                    inv.setStack(3, new ItemStack(Items.FLINT_AND_STEEL));
                    nbt.putBoolean("Initialized", true);
                    inv.markDirty();
                } else {
                    DefaultedList<ItemStack> list = DefaultedList.ofSize(27, ItemStack.EMPTY);
                    Inventories.readNbt(nbt, list);
                    for (int i = 0; i < 27; i++) {
                        inv.setStack(i, list.get(i));
                    }
                }

                user.openHandledScreen(new NamedScreenHandlerFactory() {
                    @Override
                    public Text getDisplayName() {
                        return Text.translatable("item.teardown-mod.teardown_backpack");
                    }

                    @Override
                    public ScreenHandler createMenu(int syncId, PlayerInventory playerInventory, PlayerEntity player) {
                        return GenericContainerScreenHandler.createGeneric9x3(syncId, playerInventory, inv);
                    }
                });
            }
            return TypedActionResult.success(stack, world.isClient());
        }
    }

    // --- 專屬工具 1：拆遷大錘 ---
    public static class SledgehammerItem extends Item {
        public SledgehammerItem(Settings settings) { super(settings); }

        @Override
        public ActionResult useOnBlock(ItemUsageContext context) {
            World world = context.getWorld();
            if (!world.isClient() && world instanceof ServerWorld serverWorld) {
                BlockPos center = context.getBlockPos();
                world.playSound(null, center, SoundEvents.ENTITY_GENERIC_EXPLODE, SoundCategory.BLOCKS, 0.6f, 1.4f);

                for (int x = -1; x <= 1; x++) {
                    for (int y = -1; y <= 1; y++) {
                        for (int z = -1; z <= 1; z++) {
                            BlockPos target = center.add(x, y, z);
                            BlockState state = serverWorld.getBlockState(target);
                            if (!state.isAir() && !GROUND_BLOCKS.contains(state.getBlock()) && state.getHardness(serverWorld, target) >= 0) {
                                serverWorld.breakBlock(target, false);
                                triggerStructuralCheck(serverWorld, target);
                            }
                        }
                    }
                }
            }
            return ActionResult.SUCCESS;
        }
    }

    // --- 專屬工具 2：拆遷炸彈 ---
    public static class PipeBombItem extends Item {
        public PipeBombItem(Settings settings) { super(settings); }

        @Override

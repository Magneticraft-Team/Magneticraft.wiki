This page will walk contributors through the full process of creating and registering a block in the mod. For shorthand, all directory references are relative to Magneticraft/src/main/kotlin/com/cout970/magneticraft/

#Create the Block
Under block/, create a new class for your Block, following the existing naming convention. If your block will have more than one state, it should extend `BlockMultiState`, otherwise extend `BlockBase`. Both take as parameters the material the block is based on and its name. At this point, intelliJ will likely warn about un-implemented functions. Add the following code to your class:
```
override fun getMetaFromState(state: IBlockState): Int = PROPERTY_DIRECTION[state].ordinal
override fun getStateFromMeta(meta: Int): IBlockState = defaultState.withProperty(PROPERTY_DIRECTION, EnumFacing.getHorizontal(meta))
override fun createBlockState(): BlockStateContainer = BlockStateContainer(this, PROPERTY_DIRECTION)
```
These methods handle the block states of your block.
At this point, your code should look like this:
```
object BlockName : BlockMultiState(Material.IRON, "our_block"), ITileEntityProvider {

    override fun getMetaFromState(state: IBlockState): Int = PROPERTY_DIRECTION[state].ordinal

    override fun getStateFromMeta(meta: Int): IBlockState = defaultState.withProperty(PROPERTY_DIRECTION, EnumFacing.getHorizontal(meta))

    override fun createBlockState(): BlockStateContainer = BlockStateContainer(this, PROPERTY_DIRECTION)
}
```

#Creating the TileEntity
Next, we need to create the TileEntity for our block, so it can be placed in the world
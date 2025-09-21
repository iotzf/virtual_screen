<script>
import { ref, onMounted, watch } from 'vue'
import { ElButton, ElInputNumber, ElForm, ElFormItem, ElColorPicker, ElDivider, ElMessage } from 'element-plus'

export default {
  name: 'App',
  components: {
    ElButton,
    ElInputNumber,
    ElForm,
    ElFormItem,
    ElColorPicker,
    ElDivider
  },
  setup() {
    // 屏幕配置
    const screenConfig = {
      width: ref(800),
      height: ref(400),
      pixelSize: ref(10),
      bgColor: ref('#000000'),
      pixelColor: ref('#00ff00')
    }

    // 显示区域配置 - 改为数组以支持多个显示区域
    const displayAreas = ref([
      {
        id: 1,
        x: ref(0),
        y: ref(0),
        width: ref(400),
        height: ref(200),
        zIndex: ref(100) // 添加zIndex确保显示在顶层
      }
    ])

    // 拖拽状态
    const isDragging = ref(false)
    const draggedAreaId = ref(null)
    const dragStart = ref({ x: 0, y: 0 })

    // 调整大小状态
    const isResizing = ref(false)
    const resizedAreaId = ref(null)
    const resizeDirection = ref(null)
    const resizeStart = ref({ x: 0, y: 0 })

    // 绘制区域状态
    const isDrawing = ref(false)
    const isReadyToDraw = ref(true) // 控制是否允许开始绘制新区域
    const drawingStart = ref({ x: 0, y: 0 })
    const tempDrawingArea = ref(null)

    // 网格数据
    const gridData = ref([])

    // 初始化网格
    const initGrid = () => {
      const grid = []
      // 添加安全检查，确保rows和cols始终为正数
      const rows = Math.max(1, Math.floor(screenConfig.height.value / screenConfig.pixelSize.value))
      const cols = Math.max(1, Math.floor(screenConfig.width.value / screenConfig.pixelSize.value))
      
      for (let i = 0; i < rows; i++) {
        const row = []
        for (let j = 0; j < cols; j++) {
          row.push(false)
        }
        grid.push(row)
      }
      
      gridData.value = grid
    }

    // 更新网格尺寸
    const updateGridSize = () => {
      initGrid()
    }

    // 开始拖拽指定区域
    const handleDragStart = (event, areaId) => {
      isDragging.value = true
      draggedAreaId.value = areaId
      
      const area = displayAreas.value.find(a => a.id === areaId)
      if (area) {
        dragStart.value = {
          x: event.clientX - area.x,
          y: event.clientY - area.y
        }
      }
      
      // 阻止事件冒泡，避免触发其他元素的事件
      event.stopPropagation()
    }

    // 开始调整区域大小
    const handleResizeStart = (event, areaId, direction) => {
      isResizing.value = true
      resizedAreaId.value = areaId
      resizeDirection.value = direction
      
      // 记录调整大小的起始位置
      resizeStart.value = {
        x: event.clientX,
        y: event.clientY
      }
      
      // 阻止事件冒泡，避免触发拖拽或绘制
      event.stopPropagation()
    }

    // 开始在屏幕上绘制区域
    const handleScreenMouseDown = (event) => {
      // 如果没有点击在现有区域上，开始绘制新区域
      if (!isDragging.value) {
        // 如果已经准备好绘制（首次绘制或已完成上一次绘制）
        if (isReadyToDraw.value) {
          isDrawing.value = true
          
          // 获取LED屏幕的位置信息
          const screenRect = event.currentTarget.getBoundingClientRect()
          
          // 计算相对于屏幕的坐标
          drawingStart.value = {
            x: event.clientX - screenRect.left,
            y: event.clientY - screenRect.top
          }
          
          // 创建临时绘制区域
          tempDrawingArea.value = {
            x: drawingStart.value.x,
            y: drawingStart.value.y,
            width: 0,
            height: 0
          }
          
          // 绘制开始后，设置为未准备状态，需要再次点击才能绘制新区域
          isReadyToDraw.value = false
        }
      }
    }

    // 拖拽过程
    const handleDragMove = (event) => {
      // 处理现有区域的拖拽
      if (isDragging.value && draggedAreaId.value) {
        const newX = event.clientX - dragStart.value.x
        const newY = event.clientY - dragStart.value.y
        
        const area = displayAreas.value.find(a => a.id === draggedAreaId.value)
        if (area) {
          // 限制在屏幕范围内
          area.x = Math.max(0, Math.min(newX, screenConfig.width.value - area.width))
          area.y = Math.max(0, Math.min(newY, screenConfig.height.value - area.height))
        }
      }
      
      // 处理区域大小调整
      if (isResizing.value && resizedAreaId.value && resizeDirection.value) {
        const area = displayAreas.value.find(a => a.id === resizedAreaId.value)
        if (area) {
          // 计算鼠标移动的距离
          const deltaX = event.clientX - resizeStart.value.x
          const deltaY = event.clientY - resizeStart.value.y
          
          // 保存当前值用于限制检查
          const currentX = area.x
          const currentY = area.y
          const currentWidth = area.width
          const currentHeight = area.height
          
          // 根据调整方向处理大小变化
          switch (resizeDirection.value) {
            case 'se':
              // 东南方向 - 右下角
              area.width = Math.max(30, Math.min(currentWidth + deltaX, screenConfig.width.value - currentX))
              area.height = Math.max(30, Math.min(currentHeight + deltaY, screenConfig.height.value - currentY))
              break
            case 'sw':
              // 西南方向 - 左下角
              if (currentX + deltaX >= 0 && currentWidth - deltaX >= 30) {
                area.x = currentX + deltaX
                area.width = currentWidth - deltaX
              }
              area.height = Math.max(30, Math.min(currentHeight + deltaY, screenConfig.height.value - currentY))
              break
            case 'ne':
              // 东北方向 - 右上角
              area.width = Math.max(30, Math.min(currentWidth + deltaX, screenConfig.width.value - currentX))
              if (currentY + deltaY >= 0 && currentHeight - deltaY >= 30) {
                area.y = currentY + deltaY
                area.height = currentHeight - deltaY
              }
              break
            case 'nw':
              // 西北方向 - 左上角
              if (currentX + deltaX >= 0 && currentWidth - deltaX >= 30) {
                area.x = currentX + deltaX
                area.width = currentWidth - deltaX
              }
              if (currentY + deltaY >= 0 && currentHeight - deltaY >= 30) {
                area.y = currentY + deltaY
                area.height = currentHeight - deltaY
              }
              break
            case 'e':
              // 东方向 - 右边
              area.width = Math.max(30, Math.min(currentWidth + deltaX, screenConfig.width.value - currentX))
              break
            case 'w':
              // 西方向 - 左边
              if (currentX + deltaX >= 0 && currentWidth - deltaX >= 30) {
                area.x = currentX + deltaX
                area.width = currentWidth - deltaX
              }
              break
            case 's':
              // 南方向 - 下边
              area.height = Math.max(30, Math.min(currentHeight + deltaY, screenConfig.height.value - currentY))
              break
            case 'n':
              // 北方向 - 上边
              if (currentY + deltaY >= 0 && currentHeight - deltaY >= 30) {
                area.y = currentY + deltaY
                area.height = currentHeight - deltaY
              }
              break
          }
          
          // 更新调整起始位置，用于连续调整
          resizeStart.value = {
            x: event.clientX,
            y: event.clientY
          }
        }
      }
      
      // 处理新区域的绘制
      if (isDrawing.value && tempDrawingArea.value) {
        // 获取LED屏幕的位置信息
        const ledScreen = document.querySelector('.led-screen')
        if (ledScreen) {
          const screenRect = ledScreen.getBoundingClientRect()
          
          // 计算相对于屏幕的坐标
          let currentX = event.clientX - screenRect.left
          let currentY = event.clientY - screenRect.top
          
          // 确保坐标在屏幕范围内
          currentX = Math.max(0, Math.min(currentX, screenConfig.width.value))
          currentY = Math.max(0, Math.min(currentY, screenConfig.height.value))
          
          // 计算临时区域的位置和大小，确保不超出屏幕边界
          const x1 = Math.min(drawingStart.value.x, currentX)
          const y1 = Math.min(drawingStart.value.y, currentY)
          const x2 = Math.max(drawingStart.value.x, currentX)
          const y2 = Math.max(drawingStart.value.y, currentY)
          
          // 确保区域完全在屏幕内
          tempDrawingArea.value.x = x1
          tempDrawingArea.value.y = y1
          tempDrawingArea.value.width = Math.max(0, x2 - x1)
          tempDrawingArea.value.height = Math.max(0, y2 - y1)
        }
      }
    }

    // 结束拖拽或绘制
    const handleDragEnd = () => {
      // 处理现有区域的拖拽结束
      if (isDragging.value) {
        isDragging.value = false;
        draggedAreaId.value = null;
      }
      
      // 处理区域大小调整结束
      if (isResizing.value) {
        isResizing.value = false;
        resizedAreaId.value = null;
        resizeDirection.value = null;
      }
      
      // 处理新区域的绘制结束
      if (isDrawing.value && tempDrawingArea.value) {
        // 确保绘制的区域有足够的大小 (降低限制以确保更容易创建区域)
        if (tempDrawingArea.value.width > 10 && tempDrawingArea.value.height > 10) {
          // 计算新区域的最终位置和尺寸，确保不超出屏幕范围
          let finalX = Math.max(0, tempDrawingArea.value.x);
          let finalY = Math.max(0, tempDrawingArea.value.y);
          let finalWidth = tempDrawingArea.value.width;
          let finalHeight = tempDrawingArea.value.height;
          
          // 确保区域不超出屏幕边界
          if (finalX + finalWidth > screenConfig.width.value) {
            finalWidth = screenConfig.width.value - finalX;
          }
          if (finalY + finalHeight > screenConfig.height.value) {
            finalHeight = screenConfig.height.value - finalY;
          }
          
          // 检查新区域是否与现有区域重叠
          const isOverlapping = displayAreas.value.some(area => {
            // 获取现有区域的坐标和尺寸（注意这里需要从ref中获取值）
            const areaX = area.x.value || area.x;
            const areaY = area.y.value || area.y;
            const areaWidth = area.width.value || area.width;
            const areaHeight = area.height.value || area.height;
            
            // 判断两个矩形是否重叠
            // 不重叠的四种情况：
            // 1. 新区域在现有区域的左边
            // 2. 新区域在现有区域的上边
            // 3. 新区域在现有区域的右边
            // 4. 新区域在现有区域的下边
            // 如果不是这四种情况，则两个矩形重叠
            return !(finalX + finalWidth <= areaX ||
                     finalY + finalHeight <= areaY ||
                     finalX >= areaX + areaWidth ||
                     finalY >= areaY + areaHeight);
          });
          
          if (isOverlapping) {
            // 如果有重叠，显示提示信息
            ElMessage.warning('绘制的区域与现有区域重叠，请重新选择位置！');
          } else {
            // 创建新的显示区域
            const newId = Math.max(0, ...displayAreas.value.map(a => a.id)) + 1
            
            // 创建新区域对象，添加z-index属性确保新区域显示在顶层
            let newArea = {
              id: newId,
              x: ref(finalX),
              y: ref(finalY),
              width: ref(finalWidth),
              height: ref(finalHeight),
              zIndex: ref(100) // 确保新创建的区域显示在顶层
            };
            
            // 使用展开运算符添加到显示区域列表，确保Vue能正确响应式更新
            displayAreas.value = [...displayAreas.value, newArea];
            
            // 确保新区域能立即显示在虚拟屏幕上
            console.log('新区域已创建:', newArea);
          }
        }
        
        // 重置绘制状态
        isDrawing.value = false;
        tempDrawingArea.value = null;
        // 绘制完成后，设置为准备状态，需要再次点击才能绘制新区域
        isReadyToDraw.value = true;
      }
    }

    // 监听屏幕尺寸变化
    watch([screenConfig.width, screenConfig.height, screenConfig.pixelSize], updateGridSize)

    // 组件挂载时初始化
    onMounted(() => {
      initGrid()
      
      // 添加全局鼠标移动和释放事件监听
      document.addEventListener('mousemove', handleDragMove)
      document.addEventListener('mouseup', handleDragEnd)
    })

    // 随机点亮像素点
    const randomLightPixels = () => {
      const grid = gridData.value
      for (let i = 0; i < grid.length; i++) {
        for (let j = 0; j < grid[i].length; j++) {
          grid[i][j] = Math.random() > 0.7
        }
      }
      gridData.value = [...grid]
    }

    // 添加新的显示区域
    const addDisplayArea = () => {
      const newId = Math.max(0, ...displayAreas.value.map(a => a.id)) + 1
      displayAreas.value.push({
        id: newId,
        x: ref(50 * newId), // 偏移以避免重叠
        y: ref(50 * newId),
        width: ref(400),
        height: ref(200)
      })

      console.log('新区域已创建:', newId)
    }

    // 删除显示区域并重新计算ID
    const removeDisplayArea = (areaId) => {
      // 过滤掉要删除的区域
      displayAreas.value = displayAreas.value.filter(a => a.id !== areaId)
      
      // 重新计算和分配ID，确保ID连续且有序
      displayAreas.value = displayAreas.value
        .sort((a, b) => a.id - b.id) // 按当前ID排序
        .map((area, index) => ({    // 重新分配ID
          ...area,
          id: index + 1
        }))
    }

    return {
      screenConfig,
      displayAreas,
      gridData,
      isDragging,
      draggedAreaId,
      isResizing,
      resizedAreaId,
      isDrawing,
      tempDrawingArea,
      handleDragStart,
      handleResizeStart,
      handleScreenMouseDown,
      updateGridSize,
      randomLightPixels,
      addDisplayArea,
      removeDisplayArea
    }
  }
}
</script>

<template>
  <div class="app-container">
    <h1 class="app-title">LED虚拟屏幕</h1>
    
    <div class="config-panel">
      <h3>屏幕配置</h3>
      <ElForm inline>
        <ElFormItem label="宽度:">
          <ElInputNumber v-model="screenConfig.width.value" :min="200" :max="2000" :step="100" />
        </ElFormItem>
        <ElFormItem label="高度:">
          <ElInputNumber v-model="screenConfig.height.value" :min="200" :max="1500" :step="100" />
        </ElFormItem>
        <ElFormItem label="像素大小:">
          <ElInputNumber v-model="screenConfig.pixelSize.value" :min="2" :max="20" :step="1" />
        </ElFormItem>
        <ElFormItem label="背景色:">
          <ElColorPicker v-model="screenConfig.bgColor.value" />
        </ElFormItem>
        <ElFormItem label="像素色:">
          <ElColorPicker v-model="screenConfig.pixelColor.value" />
        </ElFormItem>
        <ElFormItem>
          <ElButton type="primary" @click="updateGridSize">更新屏幕</ElButton>
        </ElFormItem>
      </ElForm>
    </div>

    <ElDivider />
    <div class="display-panel">
      <h2 class="app2-title">显示区域绘制， 区域数量: {{ displayAreas.length }}</h2>
      <div class="screen-wrapper">
        <div 
          class="led-screen" 
          :style="{
            width: screenConfig.width.value + 'px',
            height: screenConfig.height.value + 'px',
            backgroundColor: screenConfig.bgColor.value
          }"
          @mousedown="handleScreenMouseDown"
        >
          <!-- LED像素网格 -->
          <div class="pixel-grid">
            <div 
              v-for="(row, rowIndex) in gridData" 
              :key="'row-' + rowIndex" 
              class="pixel-row"
            >
              <div 
                v-for="(pixel, colIndex) in row" 
                :key="'pixel-' + rowIndex + '-' + colIndex" 
                class="pixel"
                :style="{
                  width: screenConfig.pixelSize.value + 'px',
                  height: screenConfig.pixelSize.value + 'px',
                  backgroundColor: pixel ? screenConfig.pixelColor.value : 'transparent',
                  opacity: pixel ? 1 : 0.1,
                  border: '1px solid rgba(255,255,255,0.1)'
                }"
              ></div>
            </div>
          </div>

          <!-- 多个可拖拽显示区域 -->
          <div 
            v-for="area in displayAreas"
            :key="area.id"
            class="display-area"
            :style="{
              width: area.width + 'px',
              height: area.height + 'px',
              left: area.x + 'px',
              top: area.y + 'px',
              border: '2px dashed #409EFF',
              backgroundColor: 'rgba(64, 158, 255, 0.1)'
            }"
            @mousedown="(event) => handleDragStart(event, area.id)"
            :class="{ 'dragging': isDragging && draggedAreaId === area.id }"
          >
            <div class="display-area-handle">
              LED显示区域 {{ area.id }}
              <span class="area-coordinates">
                ({{ Math.round(area.x) }}, {{ Math.round(area.y) }}) - 
                {{ Math.round(area.width) }}x{{ Math.round(area.height) }}
              </span>
            </div>
            <ElButton 
              type="text" 
              size="small" 
              class="delete-button"
              @click.stop="removeDisplayArea(area.id)"
            >
              删除
            </ElButton>
            
            <!-- 东南方向调整大小手柄（右下角）-->
            <div 
              class="resize-handle resize-handle-se"
              @mousedown="(event) => handleResizeStart(event, area.id, 'se')"
            ></div>
            
            <!-- 西南方向调整大小手柄（左下角）-->
            <div 
              class="resize-handle resize-handle-sw"
              @mousedown="(event) => handleResizeStart(event, area.id, 'sw')"
            ></div>
            
            <!-- 东北方向调整大小手柄（右上角）-->
            <div 
              class="resize-handle resize-handle-ne"
              @mousedown="(event) => handleResizeStart(event, area.id, 'ne')"
            ></div>
            
            <!-- 西北方向调整大小手柄（左上角）-->
            <div 
              class="resize-handle resize-handle-nw"
              @mousedown="(event) => handleResizeStart(event, area.id, 'nw')"
            ></div>
            
            <!-- 东方向调整大小手柄（右边中间）-->
            <div 
              class="resize-handle resize-handle-e"
              @mousedown="(event) => handleResizeStart(event, area.id, 'e')"
            ></div>
            
            <!-- 西方向调整大小手柄（左边中间）-->
            <div 
              class="resize-handle resize-handle-w"
              @mousedown="(event) => handleResizeStart(event, area.id, 'w')"
            ></div>
            
            <!-- 南方向调整大小手柄（下边中间）-->
            <div 
              class="resize-handle resize-handle-s"
              @mousedown="(event) => handleResizeStart(event, area.id, 's')"
            ></div>
            
            <!-- 北方向调整大小手柄（上边中间）-->
            <div 
              class="resize-handle resize-handle-n"
              @mousedown="(event) => handleResizeStart(event, area.id, 'n')"
            ></div>
          </div>

          <!-- 临时绘制区域 -->
          <div 
            v-if="isDrawing && tempDrawingArea"
            class="temp-drawing-area"
            :style="{
              width: tempDrawingArea.width + 'px',
              height: tempDrawingArea.height + 'px',
              left: tempDrawingArea.x + 'px',
              top: tempDrawingArea.y + 'px',
              border: '2px dashed #67C23A',
              backgroundColor: 'rgba(103, 194, 58, 0.1)'
            }"
          >
            <div class="temp-drawing-handle">
              正在绘制区域
              <span class="area-coordinates">
                ({{ Math.round(tempDrawingArea.x) }}, {{ Math.round(tempDrawingArea.y) }}) - 
                {{ Math.round(tempDrawingArea.width) }}x{{ Math.round(tempDrawingArea.height) }}
              </span>
            </div>
          </div>
        </div>
      </div>

      <div class="action-buttons">
        <ElButton type="success" @click="randomLightPixels">随机点亮像素</ElButton>
        <ElButton type="primary" @click="addDisplayArea">添加显示区域</ElButton>
      </div>
    </div>
  </div>
</template>

<style scoped>
.app-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
}

.app-title {
  text-align: center;
  color: #333;
  margin-bottom: 30px;
}

.app2-title {
  text-align: center;
  color: #333;
  margin-bottom: 3px;
}

.config-panel {
  background: #fff;
  padding: 20px;
  border-radius: 8px;
  box-shadow: 0 2px 12px 0 rgba(0, 0, 0, 0.1);
  margin-bottom: 20px;
}

.config-panel h3 {
  margin-top: 0;
  color: #333;
}

.display-panel {
  background: #fff;
  padding: 20px;
  border-radius: 8px;
  box-shadow: 0 2px 12px 0 rgba(0, 0, 0, 0.1);
  display: flex;
  flex-direction: column;
  align-items: center;
}

.screen-wrapper {
  overflow: auto;
  margin-bottom: 20px;
  padding: 10px;
  background: #f5f5f5;
  border-radius: 4px;
}

.led-screen {
  position: relative;
  border: 1px solid #ddd;
  overflow: hidden;
}

.pixel-grid {
  width: 100%;
  height: 100%;
  display: flex;
  flex-direction: column;
}

.pixel-row {
  display: flex;
  flex: 1;
}

.pixel {
  flex: 1;
  box-sizing: border-box;
}

.display-area {
  position: absolute;
  cursor: move;
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: v-bind('zIndex || 5'); /* 使用区域自身的zIndex属性，默认为5 */
}

.display-area-handle {
  background: rgba(64, 158, 255, 0.8);
  color: white;
  padding: 5px 10px;
  border-radius: 4px;
  font-size: 14px;
  width: 100%;
  box-sizing: border-box;
}

.area-coordinates {
  font-size: 12px;
  margin-left: 10px;
  opacity: 0.9;
}

.delete-button {
  position: absolute;
  top: 5px;
  right: 5px;
  color: #f56c6c !important;
  z-index: 20;
  min-width: auto;
}

.temp-drawing-area {
  position: absolute;
  cursor: crosshair;
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 10;
}

.temp-drawing-handle {
  background: rgba(103, 194, 58, 0.8);
  color: white;
  padding: 5px 10px;
  border-radius: 4px;
  font-size: 14px;
  width: 100%;
  box-sizing: border-box;
}

.display-area.dragging {
  opacity: 0.8;
}

.action-buttons {
  display: flex;
  gap: 10px;
}

/* 调整大小的手柄样式 */
.resize-handle {
  position: absolute;
  background-color: #409EFF;
  border: 1px solid white;
  border-radius: 2px;
  z-index: 10;
}

/* 角落手柄样式 */
.resize-handle-se,
.resize-handle-sw,
.resize-handle-ne,
.resize-handle-nw {
  width: 12px;
  height: 12px;
}

/* 边手柄样式 */
.resize-handle-e,
.resize-handle-w {
  width: 12px;
  height: 40px;
  margin-top: -20px;
}

.resize-handle-s,
.resize-handle-n {
  width: 40px;
  height: 12px;
  margin-left: -20px;
}

/* 东南方向手柄（右下角） */
.resize-handle-se {
  bottom: -6px;
  right: -6px;
  cursor: se-resize;
}

/* 西南方向手柄（左下角） */
.resize-handle-sw {
  bottom: -6px;
  left: -6px;
  cursor: sw-resize;
}

/* 东北方向手柄（右上角） */
.resize-handle-ne {
  top: -6px;
  right: -6px;
  cursor: ne-resize;
}

/* 西北方向手柄（左上角） */
.resize-handle-nw {
  top: -6px;
  left: -6px;
  cursor: nw-resize;
}

/* 东方向手柄（右边中间） */
.resize-handle-e {
  top: 50%;
  right: -6px;
  cursor: ew-resize;
}

/* 西方向手柄（左边中间） */
.resize-handle-w {
  top: 50%;
  left: -6px;
  cursor: ew-resize;
}

/* 南方向手柄（下边中间） */
.resize-handle-s {
  bottom: -6px;
  left: 50%;
  cursor: ns-resize;
}

/* 北方向手柄（上边中间） */
.resize-handle-n {
  top: -6px;
  left: 50%;
  cursor: ns-resize;
}
</style>

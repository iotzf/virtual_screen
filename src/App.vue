<script>
import { ref, onMounted, onUnmounted, watch } from 'vue'
import { ElButton, ElInputNumber, ElForm, ElFormItem, ElColorPicker, ElDivider, ElMessage, ElSelect, ElOption, ElInput, ElCheckboxGroup, ElCheckbox, ElRadioGroup, ElRadio } from 'element-plus'

export default {
  name: 'App',
  components: {
    ElButton,
    ElInputNumber,
    ElForm,
    ElFormItem,
    ElColorPicker,
    ElDivider,
    ElSelect,
    ElOption,
    ElInput,
    ElCheckboxGroup,
    ElCheckbox,
    ElRadioGroup,
    ElRadio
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
        zIndex: ref(100), // 添加zIndex确保显示在顶层
        type: 'dynamic', // 显示类型：dynamic(动态区域)、time(时间区域)
        style: 'default', // 显示样式
        text: '', // 显示文本，动态区域和时间区域都可以显示，动态区域显示文本，时间区域按照时间格式显示时间
        textColor: 'red',
        showDate: true, // 是否显示日期
        showTime: true, // 是否显示时间
        showWeek: true, // 是否显示星期
        dateFormat: 'YYYY-MM-DD', // 日期格式
        timeFormat: 'HH:mm:ss', // 时间格式
        weekFormat: '星期几' // 星期格式
      }
    ])

    // 当前选中的显示区域
    const selectedAreaId = ref(null)

    // 获取当前选中的显示区域，确保始终返回一个有默认值的对象
    const getSelectedArea = () => {
      const selectedArea = displayAreas.value.find(area => area.id === selectedAreaId.value)
      if (!selectedArea) {
        // 返回一个默认的空对象，避免访问undefined的属性
        return {
          id: '',
          type: 'dynamic',
          style: 'default',
          text: '',
          textColor: 'red',
          fontSize: 'medium',
          showDate: false,
          showTime: false,
          showWeek: false,
          dateFormat: 'YYYY-MM-DD',
          timeFormat: 'HH:mm:ss',
          weekFormat: '星期X'
        }
      }
      return selectedArea
    }

    // 根据日期格式格式化日期
    const formatDate = (date, format) => {
      const year = date.getFullYear()
      const month = String(date.getMonth() + 1).padStart(2, '0')
      const day = String(date.getDate()).padStart(2, '0')
      
      switch (format) {
        case 'YYYY-MM-DD':
          return `${year}-${month}-${day}`
        case 'DD/MM/YYYY':
          return `${day}/${month}/${year}`
        case 'MM/DD/YYYY':
          return `${month}/${day}/${year}`
        case 'YYYY年MM月DD日':
          return `${year}年${month}月${day}日`
        default:
          return `${year}-${month}-${day}`
      }
    }

    // 根据时间格式格式化时间
    const formatTime = (date, format) => {
      let hours = date.getHours()
      const minutes = String(date.getMinutes()).padStart(2, '0')
      const seconds = String(date.getSeconds()).padStart(2, '0')
      
      switch (format) {
        case 'HH:mm:ss':
          return `${String(hours).padStart(2, '0')}:${minutes}:${seconds}`
        case 'HH:mm':
          return `${String(hours).padStart(2, '0')}:${minutes}`
        case 'hh:mm:ss a':
          const period = hours >= 12 ? 'PM' : 'AM'
          hours = hours % 12
          if (hours === 0) hours = 12
          return `${String(hours).padStart(2, '0')}:${minutes}:${seconds} ${period}`
        default:
          return `${String(hours).padStart(2, '0')}:${minutes}:${seconds}`
      }
    }

    // 根据星期格式格式化星期
    const formatWeek = (date, format) => {
      const weekdays = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
      const weekdaysShort = ['Sun', 'Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat']
      const weekdaysCN = ['星期日', '星期一', '星期二', '星期三', '星期四', '星期五', '星期六']
      const dayIndex = date.getDay()
      
      switch (format) {
        case 'dddd':
          return weekdays[dayIndex]
        case 'ddd':
          return weekdaysShort[dayIndex]
        case '星期几':
          return weekdaysCN[dayIndex]
        default:
          return weekdays[dayIndex]
      }
    }

    // 获取当前格式化的时间文本
    const getFormattedTime = (area) => {
      if (area.type === 'dynamic') {
        return area.text || ''
      } else if (area.type === 'time') {
        const now = new Date()
        let timeParts = []
        
        if (area.showDate) {
          timeParts.push(formatDate(now, area.dateFormat))
        }
        if (area.showTime) {
          timeParts.push(formatTime(now, area.timeFormat))
        }
        if (area.showWeek) {
          timeParts.push(formatWeek(now, area.weekFormat))
        }
        
        return timeParts.join(' ') || '请选择显示内容'
      }
      return ''
    }

    // 当前预览时间
    const currentPreviewTime = ref('')
    
    // 更新预览时间
    const updatePreviewTime = () => {
      const selectedArea = getSelectedArea()
      currentPreviewTime.value = getFormattedTime(selectedArea)
    }

    let timeUpdateInterval = null

    // 启动时间更新定时器
    const startUpdateInterval = () => {
      if (timeUpdateInterval) {
        clearInterval(timeUpdateInterval)
      }
      // 立即更新一次
      updatePreviewTime()
      // 每秒更新一次
      timeUpdateInterval = setInterval(updatePreviewTime, 1000)
    }

    // 清除时间更新定时器
    const clearUpdateInterval = () => {
      if (timeUpdateInterval) {
        clearInterval(timeUpdateInterval)
        timeUpdateInterval = null
      }
    }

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

    // 选择显示区域
    const selectDisplayArea = (event, areaId) => {
      selectedAreaId.value = areaId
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
              zIndex: ref(100), // 确保新创建的区域显示在顶层
              type: 'dynamic', // 默认显示类型为动态区域
          style: 'default', // 默认显示样式
          text: 'Hello LED', // 默认显示文本
          textColor: 'red', // 默认文本颜色
          fontSize: 'medium', // 默认字体大小
          displayMode: 'multi', // 默认显示模式：多行
          showDate: true, // 默认显示日期
          showTime: true, // 默认显示时间
          showWeek: true, // 默认显示星期
          dateFormat: 'YYYY-MM-DD', // 默认日期格式
          timeFormat: 'HH:mm:ss', // 默认时间格式
          weekFormat: '星期几' // 默认星期格式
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
      
      // 启动时间更新定时器
      startUpdateInterval()
    })
    
    // 组件卸载时清理
    onUnmounted(() => {
      clearUpdateInterval()
    })
    
    // 监听选中区域变化
    watch(selectedAreaId, () => {
      updatePreviewTime()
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
        height: ref(200),
        zIndex: ref(100),
        type: 'dynamic',
    style: 'default',
    text: 'Hello LED',
              textColor: 'red',
              fontSize: 'medium',
              displayMode: 'multi', // 默认显示模式：多行
              showDate: true,
              showTime: true,
              showWeek: true,
              dateFormat: 'YYYY-MM-DD',
              timeFormat: 'HH:mm:ss',
              weekFormat: '星期几'
      })

      console.log('新区域已创建:', newId)
    }

    // 最大化显示区域
    const maximizeDisplayArea = (areaId) => {
      const area = displayAreas.value.find(a => a.id === areaId)
      if (area && displayAreas.value.length === 1) {
        area.x = 0
        area.y = 0
        area.width = screenConfig.width
        area.height = screenConfig.height
      }
    }
    
    // 删除显示区域并重新计算ID
    const removeDisplayArea = (areaId) => {
      // 检查是否删除的是当前选中的区域
      const isSelectedArea = selectedAreaId.value === areaId
      
      // 过滤掉要删除的区域
      displayAreas.value = displayAreas.value.filter(a => a.id !== areaId)
      
      // 如果删除的是当前选中的区域，重置选中状态
      if (isSelectedArea) {
        selectedAreaId.value = null
      }
      
      // 重新计算和分配ID，确保ID连续且有序
      displayAreas.value = displayAreas.value
        .sort((a, b) => a.id - b.id) // 按当前ID排序
        .map((area, index) => ({    // 重新分配ID
          ...area,
          id: index + 1
        }))
      
      // 如果有选中的区域，但该区域已不存在（由于ID重新分配），则重置选中状态
      if (selectedAreaId.value !== null && !displayAreas.value.find(a => a.id === selectedAreaId.value)) {
        selectedAreaId.value = null
      }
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
      selectedAreaId,
      currentPreviewTime,
      getSelectedArea,
      getFormattedTime,
      handleDragStart,
      handleResizeStart,
      handleScreenMouseDown,
      selectDisplayArea,
      updateGridSize,
      randomLightPixels,
      addDisplayArea,
      removeDisplayArea,
      maximizeDisplayArea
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
      <div class="action-buttons">
            <ElButton type="success" @click="randomLightPixels">随机点亮像素</ElButton>
            <ElButton type="primary" @click="addDisplayArea">添加显示区域</ElButton>
            <ElButton type="primary" @click="addDisplayArea">业务场景1显示模版</ElButton>
            <ElButton type="primary" @click="addDisplayArea">业务场景2显示模版</ElButton>
            <ElButton type="primary">保存</ElButton>
          </div>
      <div class="main-content">
        <div class="left-panel">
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
              border: selectedAreaId === area.id ? '2px solid #67C23A' : '2px dashed #409EFF',
              backgroundColor: selectedAreaId === area.id ? 'rgba(103, 194, 58, 0.2)' : 'rgba(64, 158, 255, 0.1)'
            }"
            @click="(event) => selectDisplayArea(event, area.id)"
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
            
            <!-- 显示区域内容 -->
            <div class="display-area-content" :class="[area.style, area.textColor, area.fontSize, area.displayMode === 'single' ? 'single-line' : 'multi-line']">
              {{ getFormattedTime(area) }}
            </div>
            <!-- 最大化按钮 - 只有一个显示区域时显示 -->
            <ElButton 
              v-if="displayAreas.length === 1"
              type="text" 
              size="small" 
              class="maximize-button"
              @click.stop="maximizeDisplayArea(area.id)"
            >
              最大化
            </ElButton>
            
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
        </div>
        
        <!-- 右侧参数面板 -->
        <div class="right-panel">
          <h3>显示区域参数</h3>
          <div v-if="selectedAreaId" class="area-params">
            <ElForm label-width="120px">
              <ElFormItem label="区域ID:">
                <ElInput v-model="getSelectedArea().id" disabled />
              </ElFormItem>
              <ElFormItem label="显示类型:">
                <ElRadioGroup v-model="getSelectedArea().type">
                  <ElRadio label="dynamic">动态区域</ElRadio>
                  <ElRadio label="time">时间区域</ElRadio>
                </ElRadioGroup>
              </ElFormItem>

              <ElFormItem label="文本颜色:">
                <ElRadioGroup v-model="getSelectedArea().textColor">
                  <ElRadio label="红色" value="red" />
                  <ElRadio label="绿色" value="green" />
                  <ElRadio label="黄色" value="yellow" />
                </ElRadioGroup>
              </ElFormItem>
              
              <ElFormItem label="字体大小:">
                <ElSelect v-model="getSelectedArea().fontSize">
                  <ElOption label="小" value="small" />
                  <ElOption label="中" value="medium" />
                  <ElOption label="大" value="large" />
                  <ElOption label="特大" value="x-large" />
                </ElSelect>
              </ElFormItem>
              
              <ElFormItem label="显示模式:">
                <ElRadioGroup v-model="getSelectedArea().displayMode">
                  <ElRadio label="单行显示" value="single" />
                  <ElRadio label="多行显示" value="multi" />
                </ElRadioGroup>
              </ElFormItem>
              
              <!-- 动态区域参数 -->
              <div v-if="getSelectedArea().type === 'dynamic'">
                <ElFormItem label="显示样式:">
                  <ElSelect v-model="getSelectedArea().style">
                    <ElOption label="默认" value="default" />
                    <ElOption label="加粗" value="bold" />
                    <ElOption label="斜体" value="italic" />
                    <ElOption label="下划线" value="underline" />
                  </ElSelect>
                </ElFormItem>

               <ElFormItem label="显示内容:">
                <ElInput v-model="getSelectedArea().text" placeholder="请输入显示文本" />
               </ElFormItem>
              </div>
              
              <!-- 时间区域参数 -->
              <div v-if="getSelectedArea().type === 'time'">
                <ElFormItem label="时间显示内容:">
                  <div class="checkbox-group">
                    <ElCheckbox @change="val => getSelectedArea().showDate = val" :checked="getSelectedArea().showDate">日期</ElCheckbox>
                    <ElCheckbox @change="val => getSelectedArea().showTime = val" :checked="getSelectedArea().showTime">时间</ElCheckbox>
                    <ElCheckbox @change="val => getSelectedArea().showWeek = val" :checked="getSelectedArea().showWeek">星期</ElCheckbox>
                  </div>
                </ElFormItem>
                <ElFormItem label="日期格式:">
                  <ElSelect v-model="getSelectedArea().dateFormat" :disabled="!getSelectedArea().showDate">
                    <ElOption label="YYYY-MM-DD" value="YYYY-MM-DD" />
                    <ElOption label="DD/MM/YYYY" value="DD/MM/YYYY" />
                    <ElOption label="MM/DD/YYYY" value="MM/DD/YYYY" />
                    <ElOption label="YYYY年MM月DD日" value="YYYY年MM月DD日" />
                  </ElSelect>
                </ElFormItem>
                <ElFormItem label="时间格式:">
                  <ElSelect v-model="getSelectedArea().timeFormat" :disabled="!getSelectedArea().showTime">
                    <ElOption label="HH:mm:ss" value="HH:mm:ss" />
                    <ElOption label="HH:mm" value="HH:mm" />
                    <ElOption label="hh:mm:ss a" value="hh:mm:ss a" />
                  </ElSelect>
                </ElFormItem>
                <ElFormItem label="星期格式:">
                  <ElSelect v-model="getSelectedArea().weekFormat" :disabled="!getSelectedArea().showWeek">
                    <ElOption label="星期几" value="星期几" />
                    <ElOption label="dddd" value="dddd" />
                    <ElOption label="ddd" value="ddd" />
                  </ElSelect>
                </ElFormItem>
                <ElFormItem label="当前显示预览:">
                  <ElInput v-model="currentPreviewTime" disabled placeholder="预览当前显示效果" />
                </ElFormItem>
              </div>
            </ElForm>
          </div>
          <div v-else class="no-selection">
            <p>请点击选择一个显示区域</p>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.app-container {
  /* max-width: 1800px; */
  margin: 0 auto;
  padding: 20px;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
}

/* 主内容区域左右分栏布局 */
.main-content {
  display: flex;
  gap: 20px;
  width: 100%;
}

/* 左侧面板（虚拟屏幕） */
.left-panel {
  flex: 1;
  display: flex;
  flex-direction: column;
}

/* 右侧面板（参数设置） */
.right-panel {
  width: 400px;
  background: #fff;
  padding: 20px;
  border-radius: 8px;
  box-shadow: 0 2px 12px 0 rgba(0, 0, 0, 0.1);
  height: fit-content;
}

.right-panel h3 {
  margin-top: 0;
  color: #333;
  margin-bottom: 20px;
}

/* 区域参数表单样式 */
.area-params {
  width: 100%;
}

.area-params .el-form-item {
    margin-bottom: 15px;
  }

  /* 复选框组样式 */
  .checkbox-group {
    display: flex;
    gap: 15px;
    flex-wrap: wrap;
  }

  .checkbox-group .el-checkbox {
    margin-bottom: 0;
  }

/* 未选择区域时的提示样式 */
.no-selection {
  text-align: center;
  padding: 40px 20px;
  color: #999;
}

/* 响应式布局适配 */
@media screen and (max-width: 1200px) {
  .main-content {
    flex-direction: column;
  }
  
  .right-panel {
    width: 100%;
    margin-top: 20px;
  }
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
  z-index: v-bind('zIndex || 5'); /* 使用区域自身的zIndex属性，默认为5 */
}

/* 显示区域内容 */
.display-area-content {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 10px;
  box-sizing: border-box;
  color: white;
  font-size: 16px;
  text-align: center;
  overflow: hidden;
}

/* 单行显示模式 */
.display-area-content.single-line {
  text-overflow: ellipsis;
  white-space: nowrap;
}

/* 多行显示模式 */
.display-area-content.multi-line {
  white-space: normal;
  flex-wrap: wrap;
}

/* 确保多行模式下文本不溢出 */
.display-area-content.multi-line {
  word-break: break-word;
  overflow-y: auto;
}

/* 文本颜色 - 红色 */
.display-area-content.red {
  color: red;
}

/* 文本颜色 - 绿色 */
.display-area-content.green {
  color: green;
}

/* 文本颜色 - 黄色 */
.display-area-content.yellow {
  color: yellow;
}

/* 文本样式 - 默认 */
.display-area-content.default {
  font-weight: normal;
  font-style: normal;
  text-decoration: none;
}

/* 文本样式 - 加粗 */
.display-area-content.bold {
  font-weight: bold;
}

/* 文本样式 - 斜体 */
.display-area-content.italic {
  font-style: italic;
}

/* 文本样式 - 下划线 */
.display-area-content.underline {
  text-decoration: underline;
}

/* 字体大小 - 小 */
.display-area-content.small {
  font-size: 12px;
}

/* 字体大小 - 中 */
.display-area-content.medium {
  font-size: 16px;
}

/* 字体大小 - 大 */
.display-area-content.large {
  font-size: 24px;
}

/* 字体大小 - 特大 */
.display-area-content.x-large {
  font-size: 32px;
}

.display-area-handle {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  background: rgba(64, 158, 255, 0.4);
  color: rgba(255, 255, 255, 0.8);
  padding: 5px 10px;
  border-radius: 4px;
  font-size: 14px;
  box-sizing: border-box;
  z-index: 10;
}

.area-coordinates {
  font-size: 12px;
  margin-left: 10px;
  opacity: 0.7;
}

.maximize-button {
  position: absolute;
  top: 5px;
  right: 50px;
  color: #67c23a !important;
  z-index: 20;
  min-width: auto;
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
  margin-bottom: 10px;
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

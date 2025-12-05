<template>
  <div class="map-container">
    <div id="map" ref="mapContainer"></div>
    
    <!-- 地图切换控件 -->
    <div class="map-style-controls">
      <button 
        v-for="style in mapStyles" 
        :key="style.id"
        class="style-btn" 
        :class="{ active: currentStyle === style.id }"
        @click="changeMapStyle(style.id)"
        :title="style.name"
      >
        {{ style.name }}
      </button>
    </div>
    
    <!-- 全局控件容器 -->
    <div class="global-controls">
      <!-- 缩放控件 -->
      <div class="control-group zoom-controls">
        <button class="control-btn zoom-in" @click="zoomIn" title="放大">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor">
            <path d="M19 13h-6v6h-2v-6H5v-2h6V5h2v6h6v2z"/>
          </svg>
        </button>
        <button class="control-btn zoom-out" @click="zoomOut" title="缩小">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor">
            <path d="M19 13H5v-2h14v2z"/>
          </svg>
        </button>
      </div>
      
      <!-- 测距控件 -->
      <div class="control-group">
        <button 
          class="control-btn measure-btn" 
          @click="toggleMeasure" 
          :class="{ active: isMeasuring }"
          :title="isMeasuring ? '退出测距模式' : '进入测距模式'"
        >
          <svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor">
            <!-- 测距图标 -->
            <path d="M21.58 16.09l-3.58-3.59L17.25 9.5l2 2 1.5-1.5L22 11.5l-2 2 1.5 1.5 3.59-3.59c.39-.39.39-1.02 0-1.41l-2.59-2.59c-.39-.39-1.02-.39-1.41 0zM12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm0 18c-4.41 0-8-3.59-8-8s3.59-8 8-8 8 3.59 8 8-3.59 8-8 8zm-1-13h2v6h-2zm0 8h2v2h-2z"/>
          </svg>
        </button>
      </div>
      
      <!-- 全屏控件 -->
      <div class="control-group">
        <button class="control-btn fullscreen-btn" @click="toggleFullscreen" :title="isFullscreen ? '退出全屏' : '全屏'">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor">
            <path v-if="!isFullscreen" d="M7 14H5v5h5v-2H7v-3zm-2-4h2V7h3V5H5v5zm12 7h-3v2h5v-5h-2v3zM14 5v2h3v3h2V5h-5z"/>
            <path v-else d="M5 16h3v3h2v-5H5v2zm3-8H5v2h5V5H8v3zm6 11h2v-3h3v-2h-5v5zm2-11V5h-2v5h5V8h-3z"/>
          </svg>
        </button>
      </div>
      
      <!-- 重置视图控件 -->
      <div class="control-group">
        <button class="control-btn reset-view-btn" @click="resetView" title="重置视图">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor">
            <path d="M12 5V1L7 6l5 5V7c3.31 0 6 2.69 6 6s-2.69 6-6 6-6-2.69-6-6H4c0 4.42 3.58 8 8 8s8-3.58 8-8-3.58-8-8-8z"/>
          </svg>
        </button>
      </div>
    </div>
    
    <!-- 测量结果显示 -->
    <div v-if="measureResult" class="measure-result" :style="measureResultStyle">
      <div class="measure-content">
        <button class="measure-clear" @click="clearAllMeasurements" title="清除所有测量">×</button>
        <h4>测量结果</h4>
        <p class="measure-distance">{{ measureResult.distance }} 公里</p>
        <div v-if="isMeasuring" class="measure-hint">
          <span v-if="isPaused">点击地图继续测距</span>
          <span v-else>点击地图继续，双击暂停</span>
        </div>
        <div v-else class="measure-hint">测距模式已退出</div>
      </div>
    </div>
    
    <!-- 信息弹窗 -->
    <div v-if="popupVisible" class="custom-popup" :style="popupStyle">
      <div class="popup-content">
        <button class="popup-close" @click="closePopup">×</button>
        <h3>{{ popupData.name }}</h3>
        <img v-if="popupData.image" :src="popupData.image" :alt="popupData.name" class="popup-image">
        <div class="popup-details">
          <p><strong>相关电影:</strong> {{ popupData.movies ? popupData.movies.join(', ') : '未知' }}</p>
          <p><strong>场景描述:</strong> {{ popupData.description || '暂无描述' }}</p>
          <p><strong>电影类型:</strong> {{ getGenreName(popupData.genre) }}</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, onMounted, onUnmounted, watch, nextTick, reactive } from 'vue'
import Map from 'ol/Map'
import View from 'ol/View'
import TileLayer from 'ol/layer/Tile'
import VectorLayer from 'ol/layer/Vector'
import VectorSource from 'ol/source/Vector'
import XYZ from 'ol/source/XYZ'
import { fromLonLat, toLonLat } from 'ol/proj'
import Feature from 'ol/Feature'
import Point from 'ol/geom/Point'
import LineString from 'ol/geom/LineString'
import { Style, Text, Fill, Stroke, Circle } from 'ol/style'
import { defaults as defaultControls, FullScreen } from 'ol/control'
import { genreColors } from '../movieLocations'
import Cluster from 'ol/source/Cluster'
import Draw from 'ol/interaction/Draw'
import { getLength } from 'ol/sphere'

export default {
  name: 'MapContainer',
  props: {
    locations: {
      type: Array,
      required: true
    }
  },
  setup(props) {
    const mapContainer = ref(null)
    let map = null
    let vectorSource = null
    let clusterSource = null
    let vectorLayer = null
    let baseLayer = null
    
    // 测量相关
    const isMeasuring = ref(false)
    const isPaused = ref(false)
    let measureLayer = null
    let drawInteraction = null
    let measureVectorSource = null
    const measureResult = ref(null)
    const measureResultStyle = ref({})
    let measureSketch = null
    let measureListener = null
    let lastDrawCoordinates = null // 记录暂停时的坐标
    
    // 地图样式配置
    const mapStyles = [
      {
        id: 'gaode',
        name: '矢量',
        url: 'https://webrd0{s}.is.autonavi.com/appmaptile?lang=zh_cn&size=1&scale=1&style=8&x={x}&y={y}&z={z}&key=5e7fefef8e9703c90fe3f4f5ef46e668',
        subdomains: ['1', '2', '3', '4'],
        attribution: '© 高德地图'
      },
      {
        id: 'gaode_satellite',
        name: '卫星',
        url: 'https://webst0{s}.is.autonavi.com/appmaptile?style=6&x={x}&y={y}&z={z}&key=5e7fefef8e9703c90fe3f4f5ef46e668',
        subdomains: ['1', '2', '3', '4'],
        attribution: '© 高德地图'
      }
    ]
    
    const currentStyle = ref('gaode')
    const isFullscreen = ref(false)
    
    // 弹窗相关状态
    const popupVisible = ref(false)
    const popupData = reactive({
      name: '',
      movies: [],
      description: '',
      image: '',
      genre: '',
      coordinates: [0, 0]
    })
    const popupStyle = ref({})
    
    // 聚合样式缓存
    const styleCache = {}
    
    // 电影类型映射
    const genreNames = {
      'action': '动作',
      'drama': '剧情',
      'comedy': '喜剧',
      'sci-fi': '科幻',
      'fantasy': '奇幻',
      'animation': '动漫',
      'historical': '历史',
      'mystery': '悬疑',
      'horror': '恐怖',
      'crime': '犯罪',
      'family': '家庭',
      'mixed': '混合类型'
    }
    
    const getGenreName = (genre) => {
      return genreNames[genre] || genre
    }
    
    // 聚合图层样式函数
    const clusterStyle = (feature) => {
      const size = feature.get('features').length
      let style = styleCache[size]
      
      if (!style) {
        style = new Style({
          image: new Circle({
            radius: Math.min(10 + size, 20),
            stroke: new Stroke({
              color: '#fff',
              width: 2
            }),
            fill: new Fill({
              color: '#3399CC'
            })
          }),
          text: new Text({
            text: size.toString(),
            fill: new Fill({
              color: '#fff'
            }),
            font: 'bold 12px Arial, sans-serif'
          })
        })
        styleCache[size] = style
      }
      return style
    }
    
    // 单个要素样式函数
    const singleFeatureStyle = (feature) => {
      const genre = feature.get('genre')
      const name = feature.get('name')
      
      return new Style({
        image: new Circle({
          radius: 8,
          fill: new Fill({
            color: genreColors[genre] || '#666666'
          }),
          stroke: new Stroke({
            color: '#ffffff',
            width: 2
          })
        }),
        text: new Text({
          text: name,
          offsetY: -15,
          font: '12px Arial, sans-serif',
          fill: new Fill({
            color: '#5D4037'
          }),
          stroke: new Stroke({
            color: '#ffffff',
            width: 3
          }),
          backgroundFill: new Fill({
            color: 'rgba(255, 253, 231, 0.9)'
          }),
          padding: [2, 4],
          backgroundStroke: new Stroke({
            color: '#FFECB3',
            width: 1
          })
        })
      })
    }
    
    const initMap = () => {
      console.log('初始化 OpenLayers 地图...')
      
      if (!mapContainer.value) {
        console.error('地图容器未找到')
        return
      }
      
      try {
        // 创建矢量数据源
        vectorSource = new VectorSource()
        
        // 创建聚合数据源
        clusterSource = new Cluster({
          distance: 40,
          source: vectorSource
        })
        
        // 创建聚合图层
        vectorLayer = new VectorLayer({
          source: clusterSource,
          style: (feature) => {
            const features = feature.get('features')
            if (features.length === 1) {
              return singleFeatureStyle(features[0])
            } else {
              return clusterStyle(feature)
            }
          }
        })
        
        // 创建底图图层
        baseLayer = createBaseLayer(currentStyle.value)
        
        // 初始化地图
        map = new Map({
          target: mapContainer.value,
          layers: [baseLayer, vectorLayer],
          view: new View({
            center: fromLonLat([104.0, 35.0]),
            zoom: 4,
            minZoom: 3,
            maxZoom: 18
          }),
          controls: defaultControls({
            attribution: false,
            zoom: false,
            rotate: false
          }).extend([
            new FullScreen({
              className: 'custom-fullscreen',
              target: mapContainer.value
            })
          ])
        })
        
        // 添加事件监听
        map.on('click', handleMapClick)
        map.on('dblclick', handleMapDoubleClick) // 添加双击事件
        map.on('moveend', closePopup)
        
        // 监听全屏变化
        document.addEventListener('fullscreenchange', handleFullscreenChange)
        
        // 初始化测量图层
        initMeasureLayer()
        
        // 初始添加标记点
        updateMarkers()
        
        console.log('OpenLayers 地图初始化完成')
        
      } catch (error) {
        console.error('地图初始化失败:', error)
      }
    }
    
    const initMeasureLayer = () => {
      measureVectorSource = new VectorSource()
      measureLayer = new VectorLayer({
        source: measureVectorSource,
        style: new Style({
          stroke: new Stroke({
            color: '#00f7ff',
            width: 3,
            lineDash: [5, 5]
          }),
          image: new Circle({
            radius: 5,
            fill: new Fill({
              color: '#00f7ff'
            }),
            stroke: new Stroke({
              color: '#fff',
              width: 2
            })
          })
        })
      })
      map.addLayer(measureLayer)
    }
    
    const createBaseLayer = (styleId) => {
      const style = mapStyles.find(s => s.id === styleId) || mapStyles[0]
      
      if (styleId.includes('gaode') && style.subdomains) {
        const urls = style.subdomains.map(sub => 
          style.url.replace('{s}', sub)
        )
        
        return new TileLayer({
          source: new XYZ({
            urls: urls,
            attributions: style.attribution,
            crossOrigin: 'anonymous'
          })
        })
      } else {
        return new TileLayer({
          source: new XYZ({
            url: style.url,
            attributions: style.attribution,
            crossOrigin: 'anonymous'
          })
        })
      }
    }
    
    const changeMapStyle = (styleId) => {
      if (!map || currentStyle.value === styleId) return
      
      currentStyle.value = styleId
      
      // 移除旧的底图图层
      map.getLayers().forEach((layer, index) => {
        if (index === 0) {
          map.removeLayer(layer)
        }
      })
      
      // 添加新的底图图层
      const newBaseLayer = createBaseLayer(styleId)
      map.getLayers().insertAt(0, newBaseLayer)
      
      console.log(`切换地图样式为: ${styleId}`)
    }
    
    // 测距功能实现
    const toggleMeasure = () => {
      if (!map) return
      
      if (isMeasuring.value) {
        // 退出测距模式（保留已绘制内容）
        exitMeasureMode()
      } else {
        // 进入测距模式
        enterMeasureMode()
      }
    }
    
    const enterMeasureMode = () => {
      isMeasuring.value = true
      isPaused.value = false
      
      // 如果有之前的结果，先清除
      if (measureResult.value) {
        measureVectorSource.clear()
        measureResult.value = null
      }
      
      // 启动绘制
      startDrawInteraction()
    }
    
    const exitMeasureMode = () => {
      isMeasuring.value = false
      isPaused.value = false
      
      // 移除绘制交互
      if (drawInteraction) {
        map.removeInteraction(drawInteraction)
        drawInteraction = null
      }
      
      if (measureListener) {
        measureListener.unlisten()
        measureListener = null
      }
      
      measureSketch = null
    }
    
    const startDrawInteraction = () => {
      if (drawInteraction) {
        map.removeInteraction(drawInteraction)
      }
      
      drawInteraction = new Draw({
        source: measureVectorSource,
        type: 'LineString',
        style: new Style({
          stroke: new Stroke({
            color: '#00f7ff',
            width: 3,
            lineDash: [5, 5]
          }),
          image: new Circle({
            radius: 7,
            fill: new Fill({
              color: '#00f7ff'
            }),
            stroke: new Stroke({
              color: '#fff',
              width: 2
            })
          })
        })
      })
      
      map.addInteraction(drawInteraction)
      
      // 绘制开始时
      drawInteraction.on('drawstart', (event) => {
        measureSketch = event.feature
        
        // 实时显示距离
        measureListener = measureSketch.getGeometry().on('change', (evt) => {
          const geom = evt.target
          if (geom instanceof LineString) {
            const length = getLength(geom, { projection: 'EPSG:3857' })
            const lengthKm = (length / 1000).toFixed(2)
            
            const coordinates = geom.getCoordinates()
            if (coordinates.length > 0) {
              const lastCoord = coordinates[coordinates.length - 1]
              const pixel = map.getPixelFromCoordinate(lastCoord)
              
              measureResult.value = {
                distance: lengthKm,
                isFinal: false
              }
              
              measureResultStyle.value = {
                left: (pixel[0] + 10) + 'px',
                top: (pixel[1] - 10) + 'px',
                transform: 'translateY(-100%)'
              }
            }
          }
        })
      })
      
      // 绘制结束时（双击完成）
      drawInteraction.on('drawend', (event) => {
        const feature = event.feature
        const geometry = feature.getGeometry()
        
        // 计算总距离
        const length = getLength(geometry, { projection: 'EPSG:3857' })
        const lengthKm = (length / 1000).toFixed(2)
        
        // 在终点添加距离标注
        const coordinates = geometry.getCoordinates()
        const lastCoord = coordinates[coordinates.length - 1]
        
        const labelFeature = new Feature({
          geometry: new Point(lastCoord)
        })
        
        labelFeature.setStyle(new Style({
          text: new Text({
            text: `${lengthKm} km`,
            font: 'bold 14px Arial, sans-serif',
            fill: new Fill({
              color: '#00f7ff'
            }),
            stroke: new Stroke({
              color: '#0a0f19',
              width: 3
            }),
            offsetY: -20,
            backgroundFill: new Fill({
              color: 'rgba(10, 15, 25, 0.8)'
            }),
            padding: [4, 8],
            backgroundStroke: new Stroke({
              color: '#00f7ff',
              width: 1
            })
          })
        }))
        
        measureVectorSource.addFeature(labelFeature)
        
        // 显示最终结果
        measureResult.value = {
          distance: lengthKm,
          isFinal: true
        }
        
        // 完成绘制后，自动暂停（等待用户决定继续或退出）
        setTimeout(() => {
          pauseMeasuring()
        }, 100)
      })
    }
    
    const handleMapDoubleClick = (event) => {
      if (!isMeasuring.value || !drawInteraction) return
      
      // 阻止默认的双击缩放行为
      event.preventDefault()
      event.stopPropagation()
      
      // 暂停测距
      pauseMeasuring()
    }
    
    const pauseMeasuring = () => {
      if (!isMeasuring.value) return
      
      isPaused.value = true
      
      if (drawInteraction) {
        map.removeInteraction(drawInteraction)
        drawInteraction = null
      }
      
      if (measureListener) {
        measureListener.unlisten()
        measureListener = null
      }
      
      measureSketch = null
    }
    
    const resumeMeasuring = () => {
      if (!isMeasuring.value || !isPaused.value) return
      
      isPaused.value = false
      startDrawInteraction()
    }
    
    const clearAllMeasurements = () => {
      // 清除所有测量内容和结果
      if (measureVectorSource) {
        measureVectorSource.clear()
      }
      measureResult.value = null
      
      // 如果处于测距模式，恢复绘制
      if (isMeasuring.value && isPaused.value) {
        resumeMeasuring()
      }
    }
    
    const updateMarkers = () => {
      if (!vectorSource) {
        console.warn('矢量数据源未初始化')
        return
      }
      
      vectorSource.clear()
      console.log('清除现有标记点')
      
      if (props.locations.length === 0) {
        console.log('没有位置数据可显示')
        return
      }
      
      props.locations.forEach(location => {
        try {
          const feature = new Feature({
            geometry: new Point(fromLonLat([location.lng, location.lat])),
            name: location.name,
            genre: location.genre,
            movies: location.movies,
            description: location.description,
            image: location.image
          })
          
          vectorSource.addFeature(feature)
        } catch (error) {
          console.error('创建标记点失败:', error, location)
        }
      })
      
      console.log(`成功添加 ${props.locations.length} 个标记点`)
      
      if (props.locations.length > 0 && map) {
        try {
          const extent = vectorSource.getExtent()
          map.getView().fit(extent, {
            padding: [50, 50, 50, 50],
            duration: 1000
          })
          console.log('地图视图调整完成')
        } catch (error) {
          console.error('调整地图视图失败:', error)
        }
      }
    }
    
    const handleMapClick = (event) => {
      // 如果正在测距，不处理标记点击
      if (isMeasuring.value) {
        // 如果已暂停，恢复绘制
        if (isPaused.value) {
          resumeMeasuring()
        }
        return
      }
      
      const feature = map.forEachFeatureAtPixel(event.pixel, (feature) => {
        return feature
      })
      
      if (feature) {
        const features = feature.get('features')
        let actualFeature = feature
        
        // 如果是聚合点，获取第一个要素的信息
        if (features && features.length > 0) {
          actualFeature = features[0]
        }
        
        const coordinates = event.coordinate
        const lonLat = toLonLat(coordinates)
        
        Object.assign(popupData, {
          name: actualFeature.get('name'),
          genre: actualFeature.get('genre'),
          movies: actualFeature.get('movies'),
          description: actualFeature.get('description'),
          image: actualFeature.get('image'),
          coordinates: lonLat
        })
        
        const pixel = map.getPixelFromCoordinate(coordinates)
        
        popupStyle.value = {
          left: (pixel[0] + 10) + 'px',
          top: (pixel[1] - 10) + 'px',
          transform: 'translateY(-100%)'
        }
        
        popupVisible.value = true
        
        setTimeout(() => {
          map.once('click', (e) => {
            if (!map.forEachFeatureAtPixel(e.pixel, () => true)) {
              closePopup()
            }
          })
        }, 100)
      } else {
        closePopup()
      }
    }
    
    const closePopup = () => {
      popupVisible.value = false
    }
    
    const zoomIn = () => {
      if (map) {
        const view = map.getView()
        const currentZoom = view.getZoom()
        view.animate({
          zoom: currentZoom + 1,
          duration: 250
        })
      }
    }
    
    const zoomOut = () => {
      if (map) {
        const view = map.getView()
        const currentZoom = view.getZoom()
        view.animate({
          zoom: currentZoom - 1,
          duration: 250
        })
      }
    }
    
    const toggleFullscreen = () => {
      if (!document.fullscreenElement) {
        mapContainer.value.requestFullscreen?.().catch(err => {
          console.error('全屏请求失败:', err)
        })
      } else {
        document.exitFullscreen?.()
      }
    }
    
    const handleFullscreenChange = () => {
      isFullscreen.value = !!document.fullscreenElement
    }
    
    const resetView = () => {
      if (map) {
        map.getView().animate({
          center: fromLonLat([104.0, 35.0]),
          zoom: 4,
          duration: 1000
        })
      }
    }
    
    // ESC键退出测距
    const handleKeyDown = (e) => {
      if (e.key === 'Escape' && isMeasuring.value) {
        exitMeasureMode()
      }
    }
    
    onMounted(() => {
      console.log('MapContainer 组件已挂载')
      
      nextTick(() => {
        setTimeout(() => {
          initMap()
        }, 300)
      })
      
      document.addEventListener('keydown', handleKeyDown)
    })
    
    watch(() => props.locations, (newLocations) => {
      console.log('位置数据变化，更新标记点:', newLocations.length)
      updateMarkers()
    }, { deep: true })
    
    onUnmounted(() => {
      if (map) {
        if (drawInteraction) {
          map.removeInteraction(drawInteraction)
        }
        map.setTarget(null)
        map = null
      }
      document.removeEventListener('fullscreenchange', handleFullscreenChange)
      document.removeEventListener('keydown', handleKeyDown)
    })
    
    return {
      mapContainer,
      mapStyles,
      currentStyle,
      popupVisible,
      popupData,
      popupStyle,
      isFullscreen,
      isMeasuring,
      isPaused,
      measureResult,
      measureResultStyle,
      getGenreName,
      changeMapStyle,
      zoomIn,
      zoomOut,
      toggleFullscreen,
      resetView,
      closePopup,
      toggleMeasure,
      clearAllMeasurements
    }
  }
}
</script>

<style scoped>
.map-container {
  position: relative;
  width: 100%;
  height: 100%;
}

#map {
  width: 100%;
  height: 100%;
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(135deg, #0a0f19 0%, #1a1f2e 100%);
}

/* 地图样式切换控件 */
.map-style-controls {
  position: absolute;
  top: 10px;
  right: 10px;
  z-index: 1000;
  display: flex;
  flex-direction: column;
  background: rgba(10, 15, 25, 0.9);
  border-radius: 6px;
  border: 1px solid rgba(0, 247, 255, 0.5);
  box-shadow: 
    0 0 15px rgba(0, 247, 255, 0.3),
    0 2px 5px rgba(0, 0, 0, 0.5);
  overflow: hidden;
  backdrop-filter: blur(5px);
}

.style-btn {
  background: transparent;
  border: none;
  color: #b0b8c0;
  font-size: 0.8rem;
  padding: 8px 12px;
  cursor: pointer;
  transition: all 0.3s ease;
  border-bottom: 1px solid rgba(0, 247, 255, 0.2);
  white-space: nowrap;
}

.style-btn:last-child {
  border-bottom: none;
}

.style-btn:hover {
  background-color: rgba(0, 247, 255, 0.1);
  color: #00f7ff;
}

.style-btn.active {
  background: linear-gradient(135deg, #00f7ff, #0099ff);
  color: #0a0f19;
  text-shadow: 0 0 5px rgba(0, 247, 255, 0.5);
  box-shadow: inset 0 0 8px rgba(0, 247, 255, 0.3);
}

/* 全局控件容器 */
.global-controls {
  position: absolute;
  top: 100px;
  right: 10px;
  z-index: 1000;
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.control-group {
  display: flex;
  flex-direction: column;
  background: rgba(10, 15, 25, 0.9);
  border-radius: 6px;
  border: 1px solid rgba(0, 247, 255, 0.5);
  box-shadow: 
    0 0 15px rgba(0, 247, 255, 0.3),
    0 2px 5px rgba(0, 0, 0, 0.5);
  overflow: hidden;
  backdrop-filter: blur(5px);
}

.control-btn {
  background: transparent;
  border: none;
  color: #b0b8c0;
  width: 40px;
  height: 40px;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: all 0.3s ease;
  position: relative;
}

.control-btn:hover {
  background-color: rgba(0, 247, 255, 0.1);
  color: #00f7ff;
}

.control-btn.active {
  background: linear-gradient(135deg, #00f7ff, #0099ff);
  color: #0a0f19;
  box-shadow: inset 0 0 8px rgba(0, 247, 255, 0.3);
}

/* 缩放控件特殊样式 */
.zoom-controls .control-btn {
  border-bottom: 1px solid rgba(0, 247, 255, 0.2);
}

.zoom-controls .control-btn:last-child {
  border-bottom: none;
}

/* 测量结果显示 */
.measure-result {
  position: absolute;
  z-index: 1001;
  background: rgba(10, 15, 25, 0.95);
  border: 1px solid rgba(0, 247, 255, 0.5);
  border-radius: 8px;
  box-shadow: 
    0 8px 25px rgba(0, 0, 0, 0.5),
    0 0 20px rgba(0, 247, 255, 0.3);
  min-width: 200px;
  animation: popupFadeIn 0.3s ease-out;
  backdrop-filter: blur(5px);
  pointer-events: auto;
}

.measure-content {
  position: relative;
  padding: 15px;
}

.measure-clear {
  position: absolute;
  top: 8px;
  right: 10px;
  background: linear-gradient(135deg, #ff7700, #ff3366);
  color: #ffffff;
  border: none;
  border-radius: 50%;
  width: 20px;
  height: 20px;
  font-size: 14px;
  line-height: 1;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s ease;
  box-shadow: 0 0 5px rgba(255, 51, 102, 0.5);
  z-index: 10;
}

.measure-clear:hover {
  background: linear-gradient(135deg, #ff8855, #ff0044);
  transform: scale(1.1);
  box-shadow: 0 0 8px rgba(255, 0, 68, 0.7);
}

.measure-content h4 {
  margin: 0 0 8px 0;
  color: #00f7ff;
  font-size: 0.9rem;
  border-bottom: 1px solid rgba(0, 247, 255, 0.3);
  padding-bottom: 5px;
  padding-right: 25px;
}

.measure-distance {
  margin: 5px 0;
  font-size: 1.2rem;
  font-weight: bold;
  color: #ffffff;
  text-shadow: 0 0 8px rgba(0, 247, 255, 0.5);
}

.measure-hint {
  margin: 5px 0 0 0;
  font-size: 0.75rem;
  color: #b0b8c0;
  font-style: italic;
  line-height: 1.3;
}

/* 自定义弹窗样式 */
.custom-popup {
  position: absolute;
  z-index: 1000;
  background: rgba(10, 15, 25, 0.95);
  border: 1px solid rgba(0, 247, 255, 0.5);
  border-radius: 8px;
  box-shadow: 
    0 8px 25px rgba(0, 0, 0, 0.5),
    0 0 20px rgba(0, 247, 255, 0.3);
  min-width: 300px;
  max-width: 400px;
  animation: popupFadeIn 0.3s ease-out;
  backdrop-filter: blur(5px);
}

@keyframes popupFadeIn {
  from {
    opacity: 0;
    transform: translateY(-20px) translateY(-100%);
  }
  to {
    opacity: 1;
    transform: translateY(0) translateY(-100%);
  }
}

.popup-content {
  position: relative;
  padding: 20px;
}

.popup-close {
  position: absolute;
  top: 10px;
  right: 10px;
  background: linear-gradient(135deg, #ff3366, #cc0044);
  color: #ffffff;
  border: none;
  border-radius: 50%;
  width: 24px;
  height: 24px;
  font-size: 14px;
  line-height: 1;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s ease;
  box-shadow: 0 0 8px rgba(255, 51, 102, 0.5);
}

.popup-close:hover {
  background: linear-gradient(135deg, #ff0044, #990033);
  transform: scale(1.1);
  box-shadow: 0 0 12px rgba(255, 0, 68, 0.7);
}

.popup-content h3 {
  margin: 0 0 15px 0;
  color: #00f7ff;
  font-size: 1.3rem;
  border-bottom: 2px solid rgba(0, 247, 255, 0.5);
  padding-bottom: 8px;
  text-shadow: 0 0 8px rgba(0, 247, 255, 0.3);
}

.popup-image {
  width: 100%;
  height: 200px;
  object-fit: cover;
  border-radius: 6px;
  margin-bottom: 15px;
  border: 1px solid rgba(0, 247, 255, 0.3);
  box-shadow: 0 0 10px rgba(0, 247, 255, 0.2);
}

.popup-details {
  color: #b0b8c0;
}

.popup-details p {
  margin: 8px 0;
  line-height: 1.5;
}

.popup-details strong {
  color: #00f7ff;
  text-shadow: 0 0 5px rgba(0, 247, 255, 0.3);
}

/* 测距模式下的鼠标样式 */
:deep(.ol-viewport) {
  cursor: default !important;
}

:deep(.measuring) {
  cursor: crosshair !important;
}

/* 响应式设计 */
@media (max-width: 768px) {
  .map-style-controls {
    flex-direction: row;
    top: auto;
    bottom: 10px;
    right: 10px;
  }
  
  .style-btn {
    border-bottom: none;
    border-right: 1px solid rgba(0, 247, 255, 0.2);
    font-size: 0.7rem;
    padding: 6px 10px;
  }
  
  .style-btn:last-child {
    border-right: none;
  }
  
  .global-controls {
    top: auto;
    bottom: 60px;
    right: 10px;
    flex-direction: row;
    flex-wrap: wrap;
    width: auto;
  }
  
  .control-group {
    flex-direction: row;
  }
  
  .measure-result {
    min-width: 150px;
    left: 5vw !important;
    right: 5vw;
    transform: none !important;
    top: 10px !important;
  }
  
  .custom-popup {
    min-width: 280px;
    max-width: 90vw;
    left: 5vw !important;
    right: 5vw;
    transform: none !important;
    top: 10px !important;
  }
  
  .popup-content {
    padding: 15px;
  }
  
  .popup-image {
    height: 150px;
  }
}
</style>
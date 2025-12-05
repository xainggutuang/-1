<template>
  <div class="cinema-search-page">
    <!-- 页面标题和搜索栏 -->
    <div class="search-header">
      <h1 class="page-title">影院搜索系统</h1>
      <p class="page-subtitle">查找电影院，在线选座购票</p>
      
      <div class="search-controls">
        <div class="search-input-container">
          <input
            type="text"
            v-model="searchKeyword"
            placeholder="输入城市名称搜索影院（如：北京、上海）..."
            class="search-input"
            @keyup.enter="searchCinemas"
          />
          <button class="search-btn" @click="searchCinemas">
            <i class="fa fa-search"></i>
            搜索
          </button>
        </div>
      </div>

      <!-- 搜索状态 -->
      <div v-if="searchStatus" class="search-status" :class="searchStatus.type">
        <i :class="searchStatus.icon"></i>
        {{ searchStatus.message }}
      </div>
    </div>

    <!-- 内容区域：地图 + 列表 -->
    <div class="search-content">
      <!-- 地图容器 -->
      <div class="map-container">
        <div id="cinema-map" ref="mapContainer"></div>
        
        <!-- 增强的地图控件 -->
        <div class="map-controls">
          <button class="map-btn zoom-in" @click="zoomIn" title="放大">
            <i class="fa fa-plus"></i>
          </button>
          <button class="map-btn zoom-out" @click="zoomOut" title="缩小">
            <i class="fa fa-minus"></i>
          </button>
          <button class="map-btn locate" @click="locateMe" title="定位我的位置">
            <i class="fa fa-location-arrow"></i>
          </button>
          <button class="map-btn reset" @click="resetView" title="重置视图">
            <i class="fa fa-home"></i>
          </button>
        </div>
        
        <div class="map-legend">
          <div class="legend-item">
            <div class="legend-color selected"></div>
            <span>已选中</span>
          </div>
          <div class="legend-item">
            <div class="legend-color hovered"></div>
            <span>悬停中</span>
          </div>
          <div class="legend-item">
            <div class="legend-color normal"></div>
            <span>电影院</span>
          </div>
        </div>
      </div>

      <!-- 搜索结果列表 -->
      <div class="results-container">
        <div class="results-header">
          <h3 class="results-title">
            搜索结果 ({{ cinemas.length }})
          </h3>
          
          <div class="search-stats" v-if="searchStats">
            <i class="fa fa-info-circle"></i>
            {{ searchStats }}
          </div>
        </div>
        
        <div class="cinema-list">
          <div 
            v-for="cinema in cinemas" 
            :key="cinema.id"
            class="cinema-item"
            @click="selectCinema(cinema)"
            @mouseenter="highlightCinema(cinema)"
            @mouseleave="unhighlightCinema"
            :class="{ 
              active: selectedCinema && selectedCinema.id === cinema.id,
              hovered: hoveredCinema && hoveredCinema.id === cinema.id
            }"
          >
            <div class="cinema-info">
              <div class="cinema-header">
                <h4 class="cinema-name">{{ cinema.name }}</h4>
              </div>
              <p class="cinema-address">
                <i class="fa fa-map-marker"></i>
                {{ cinema.address }}
              </p>
              <p class="cinema-tel" v-if="cinema.tel">
                <i class="fa fa-phone"></i>
                {{ cinema.tel }}
              </p>
              <div class="cinema-tags">
                <span class="tag rating-tag">
                  评分: {{ cinema.rating }}
                </span>
                <span class="tag price-tag">
                  {{ cinema.price }}
                </span>
                <span class="tag feature-tag" v-for="feature in cinema.features.slice(0, 2)" :key="feature">
                  {{ feature }}
                </span>
              </div>
              <div class="cinema-features">
                <span class="feature-item" v-for="feature in cinema.features.slice(2)" :key="feature">
                  {{ feature }}
                </span>
              </div>
            </div>
            <div class="cinema-actions">
              <button class="action-btn ticket-btn" @click.stop="showTicketSelection(cinema)">
                <i class="fa fa-ticket"></i>
                购票
              </button>
            </div>
          </div>
          
          <div v-if="cinemas.length === 0 && !isLoading" class="empty-state">
            <i class="fa fa-film"></i>
            <p>暂无搜索结果</p>
            <p class="empty-tip">试试搜索"北京"、"上海"等城市</p>
            <button class="demo-btn" @click="loadDemoData">
              <i class="fa fa-play-circle"></i>
              加载演示数据
            </button>
          </div>
        </div>
        
        <!-- 加载状态 -->
        <div v-if="isLoading" class="loading-state">
          <div class="loading-spinner"></div>
          <p>正在搜索影院...</p>
        </div>
      </div>
    </div>

    <!-- 选票弹窗 -->
    <div v-if="showTicketModal" class="modal-overlay" @click="closeTicketModal">
      <div class="modal-content ticket-modal" @click.stop>
        <div class="modal-header">
          <h3>{{ selectedCinema ? selectedCinema.name : '选座购票' }}</h3>
          <button class="btn-close" @click="closeTicketModal">
            <i class="fa fa-times"></i>
          </button>
        </div>
        <div class="modal-body">
          <div class="movie-selection">
            <h4>选择电影</h4>
            <div class="movie-list">
              <div 
                v-for="movie in movies" 
                :key="movie.id"
                class="movie-item"
                :class="{ active: selectedMovie && selectedMovie.id === movie.id }"
                @click="selectMovie(movie)"
              >
                <div class="movie-poster">
                  <i class="fa fa-film"></i>
                </div>
                <div class="movie-info">
                  <h5>{{ movie.name }}</h5>
                  <p class="movie-duration">{{ movie.duration }}</p>
                  <p class="movie-type">{{ movie.type }}</p>
                  <p class="movie-rating">
                    <i class="fa fa-star"></i>
                    {{ movie.rating }}
                  </p>
                </div>
              </div>
            </div>
          </div>

          <div v-if="selectedMovie" class="time-selection">
            <h4>选择场次</h4>
            <div class="time-list">
              <div 
                v-for="slot in timeSlots" 
                :key="slot.id"
                class="time-item"
                :class="{ active: selectedTime && selectedTime.id === slot.id }"
                @click="selectTime(slot)"
              >
                <div class="time-info">
                  <span class="time">{{ slot.time }}</span>
                  <span class="hall">{{ slot.hall }}</span>
                </div>
                <div class="price-info">
                  <span class="price">{{ slot.price }}</span>
                  <span class="language">{{ slot.language }}</span>
                </div>
              </div>
            </div>
          </div>

          <div v-if="selectedTime" class="seat-selection">
            <h4>选择座位</h4>
            <div class="screen">银幕方向</div>
            <div class="seats-container">
              <div v-for="row in seatRows" :key="row" class="seat-row">
                <span class="row-label">{{ row }}</span>
                <div 
                  v-for="col in seatCols" 
                  :key="col"
                  class="seat"
                  :class="getSeatClass(row, col)"
                  @click="toggleSeat(row, col)"
                >
                  {{ col }}
                </div>
              </div>
            </div>
            <div class="seat-legend">
              <div class="legend-item">
                <div class="seat-sample available"></div>
                <span>可选</span>
              </div>
              <div class="legend-item">
                <div class="seat-sample selected"></div>
                <span>已选</span>
              </div>
              <div class="legend-item">
                <div class="seat-sample sold"></div>
                <span>已售</span>
              </div>
              <div class="legend-item">
                <div class="seat-sample vip"></div>
                <span>VIP</span>
              </div>
            </div>
          </div>

          <div v-if="selectedSeats.length > 0" class="order-summary">
            <h4>订单摘要</h4>
            <div class="summary-details">
              <p>电影: <strong>{{ selectedMovie.name }}</strong></p>
              <p>场次: <strong>{{ selectedTime.time }} - {{ selectedTime.hall }}</strong></p>
              <p>座位: <strong>{{ selectedSeats.join(', ') }}</strong></p>
              <p>票数: <strong>{{ selectedSeats.length }}张</strong></p>
              <div class="total-price">
                总计: <span>¥{{ totalPrice }}</span>
              </div>
            </div>
          </div>

          <div class="modal-actions">
            <button class="btn btn-outline" @click="closeTicketModal">取消</button>
            <button 
              class="btn btn-primary" 
              @click="confirmOrder"
              :disabled="selectedSeats.length === 0 || !isLogin"
            >
              <i class="fa fa-shopping-cart"></i>
              {{ isLogin ? '确认购票' : '请先登录' }}
            </button>
          </div>
        </div>
      </div>
    </div>

    <!-- 支付弹窗 -->
    <div v-if="showPaymentModal" class="modal-overlay" @click="closePaymentModal">
      <div class="modal-content payment-modal" @click.stop>
        <div class="modal-header">
          <h3>支付订单</h3>
          <button class="btn-close" @click="closePaymentModal">
            <i class="fa fa-times"></i>
          </button>
        </div>
        <div class="modal-body">
          <div class="payment-info">
            <div class="qr-code">
              <div class="qr-placeholder">
                <div class="qr-grid">
                  <div v-for="i in 10" :key="i" class="qr-row">
                    <div v-for="j in 10" :key="j" class="qr-cell" :class="{black: (i+j)%2===0}"></div>
                  </div>
                </div>
                <div class="qr-center">
                  <i class="fa fa-qrcode"></i>
                </div>
              </div>
              <p class="qr-tip">请使用微信或支付宝扫码支付</p>
              <p class="amount">¥{{ totalPrice }}</p>
            </div>
            
            <div class="order-details">
              <h4>订单详情</h4>
              <div class="detail-item">
                <label>订单号:</label>
                <span>{{ orderNumber }}</span>
              </div>
              <div class="detail-item">
                <label>影院:</label>
                <span>{{ selectedCinema.name }}</span>
              </div>
              <div class="detail-item">
                <label>电影:</label>
                <span>{{ selectedMovie.name }}</span>
              </div>
              <div class="detail-item">
                <label>场次:</label>
                <span>{{ selectedTime.time }} {{ selectedTime.hall }}</span>
              </div>
              <div class="detail-item">
                <label>座位:</label>
                <span>{{ selectedSeats.join(', ') }}</span>
              </div>
              <div class="detail-item total">
                <label>总计:</label>
                <span class="amount">¥{{ totalPrice }}</span>
              </div>
              
              <div class="payment-timer">
                <i class="fa fa-clock"></i>
                支付倒计时: <span class="time-remaining">{{ minutes }}:{{ seconds.toString().padStart(2, '0') }}</span>
              </div>
            </div>
          </div>
          
          <div class="payment-actions">
            <button class="btn btn-outline" @click="closePaymentModal">取消支付</button>
            <button class="btn btn-success" @click="completePayment">
              <i class="fa fa-check-circle"></i>
              模拟支付成功
            </button>
          </div>
        </div>
      </div>
    </div>

    <!-- 成功弹窗 -->
    <div v-if="showSuccessModal" class="modal-overlay" @click="closeSuccessModal">
      <div class="modal-content success-modal" @click.stop>
        <div class="modal-body success-content">
          <i class="fa fa-check-circle"></i>
          <h4>购票成功！</h4>
          <p>请凭取票码前往影院取票观影</p>
          
          <div class="ticket-info">
            <div class="ticket-qr">
              <div class="ticket-qr-placeholder">
                <div class="qr-code-ticket">
                  <div class="qr-ticket-grid">
                    <div v-for="i in 8" :key="i" class="qr-ticket-row">
                      <div v-for="j in 8" :key="j" class="qr-ticket-cell" :class="{black: (i+j)%3===0}"></div>
                    </div>
                  </div>
                </div>
                <p class="ticket-number">{{ ticketNumber }}</p>
              </div>
            </div>
            
            <div class="ticket-details">
              <div class="ticket-header">
                <h5>电影票</h5>
                <span class="ticket-type">电子票</span>
              </div>
              <div class="ticket-body">
                <div class="ticket-item">
                  <label>影院:</label>
                  <span>{{ selectedCinema.name }}</span>
                </div>
                <div class="ticket-item">
                  <label>电影:</label>
                  <span>{{ selectedMovie.name }}</span>
                </div>
                <div class="ticket-item">
                  <label>场次:</label>
                  <span>{{ selectedTime.time }} {{ selectedTime.hall }}</span>
                </div>
                <div class="ticket-item">
                  <label>座位:</label>
                  <span>{{ selectedSeats.join(', ') }}</span>
                </div>
              </div>
              <div class="ticket-footer">
                <p class="ticket-note">请注意开场前30分钟取票</p>
              </div>
            </div>
          </div>
          
          <div class="modal-actions">
            <button class="btn btn-outline" @click="closeSuccessModal">关闭</button>
            <button class="btn btn-primary" @click="downloadTicket">
              <i class="fa fa-download"></i>
              下载电子票
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
// 异步加载高德地图API
function loadAMapScript() {
  return new Promise((resolve, reject) => {
    if (window.AMap) {
      resolve(window.AMap);
      return;
    }
    
    const script = document.createElement('script');
    script.src = `https://webapi.amap.com/maps?v=1.4.15&key=5e7fefef8e9703c90fe3f4f5ef46e668&plugin=AMap.ToolBar,AMap.Scale,AMap.HawkEye`;
    script.async = true;
    
    script.onload = () => {
      if (window.AMap) {
        resolve(window.AMap);
      } else {
        reject(new Error('高德地图加载失败'));
      }
    };
    
    script.onerror = reject;
    document.head.appendChild(script);
  });
}

export default {
  name: 'CinemaSearchWithMap',
  props: {
    isLogin: Boolean,
    currentUser: Object
  },
  data() {
    return {
      searchKeyword: '北京',
      cinemas: [],
      selectedCinema: null,
      hoveredCinema: null,
      isLoading: false,
      searchStats: null,
      searchStatus: null,
      
      // 地图相关
      map: null,
      markers: [],
      selectedMarker: null,
      hoveredMarker: null,
      currentPosition: null,
      userMarker: null,
      
      // 购票相关
      showTicketModal: false,
      showPaymentModal: false,
      showSuccessModal: false,
      movies: [],
      selectedMovie: null,
      timeSlots: [],
      selectedTime: null,
      seats: [],
      selectedSeats: [],
      ticketNumber: '',
      orderNumber: '',
      paymentTimer: null,
      minutes: 15,
      seconds: 0,
      
      // 座位配置
      seatRows: ['A', 'B', 'C', 'D', 'E', 'F', 'G', 'H'],
      seatCols: 10,
      soldSeats: [], // 已售座位
    };
  },
  computed: {
    totalPrice() {
      const basePrice = this.selectedTime ? parseInt(this.selectedTime.price.replace('¥', '')) : 45;
      return this.selectedSeats.length * basePrice;
    }
  },
  mounted() {
    console.log('CinemaSearchWithMap 组件已挂载');
    this.initMap();
    this.loadDemoData();
  },
  beforeDestroy() {
    // 清理地图资源
    if (this.map) {
      this.map.destroy();
    }
    if (this.paymentTimer) {
      clearInterval(this.paymentTimer);
    }
  },
  methods: {
    // 初始化地图
    async initMap() {
      try {
        const AMap = await loadAMapScript();
        
        // 创建地图实例
        this.map = new AMap.Map(this.$refs.mapContainer, {
          zoom: 12,
          center: [116.397428, 39.90923],
          viewMode: '2D',
          mapStyle: 'amap://styles/darkblue'
        });
        
        // 添加地图控件
        this.map.addControl(new AMap.ToolBar());
        this.map.addControl(new AMap.Scale());
        this.map.addControl(new AMap.HawkEye({ isOpen: false }));
        
        console.log('高德地图初始化成功');
      } catch (error) {
        console.error('地图初始化失败:', error);
        this.showSearchStatus('error', '地图加载失败，请刷新页面重试');
      }
    },
    
    // 在地图上添加标记
    addMarkers() {
      // 清除现有标记
      this.clearMarkers();
      
      if (!window.AMap) {
        console.error('高德地图API未加载');
        return;
      }
      
      this.cinemas.forEach(cinema => {
        const marker = new window.AMap.Marker({
          position: [cinema.lng, cinema.lat],
          title: cinema.name,
          map: this.map,
          zIndex: 10,
          extData: cinema,
          content: this.createMarkerContent(cinema, 'normal')
        });
        
        // 点击标记事件
        marker.on('click', () => {
          this.selectCinema(cinema);
          this.centerMapOnCinema(cinema);
        });
        
        // 鼠标悬停事件
        marker.on('mouseover', () => {
          if (this.selectedCinema && this.selectedCinema.id === cinema.id) return;
          this.highlightCinema(cinema);
        });
        
        // 鼠标离开事件
        marker.on('mouseout', () => {
          if (this.selectedCinema && this.selectedCinema.id === cinema.id) return;
          this.unhighlightCinema();
        });
        
        this.markers.push(marker);
      });
    },
    
    // 创建标记内容
    createMarkerContent(cinema, state = 'normal') {
      const colors = {
        normal: '#28a745',
        hovered: '#ff3366',
        selected: '#00f7ff'
      };
      
      const color = colors[state] || colors.normal;
      
      return `<div style="
        width: 24px;
        height: 24px;
        background: ${color};
        border-radius: 50%;
        border: 3px solid white;
        box-shadow: 0 0 10px ${color};
        display: flex;
        align-items: center;
        justify-content: center;
        cursor: pointer;
      ">
        <i class="fa fa-film" style="color: white; font-size: 10px;"></i>
      </div>`;
    },
    
    // 清除所有标记
    clearMarkers() {
      this.markers.forEach(marker => {
        marker.setMap(null);
      });
      this.markers = [];
      this.selectedMarker = null;
      this.hoveredMarker = null;
    },
    
    // 更新标记状态
    updateMarkerState(cinema, state) {
      const marker = this.markers.find(m => m.getExtData().id === cinema.id);
      if (marker) {
        marker.setContent(this.createMarkerContent(cinema, state));
        
        if (state === 'selected') {
          if (this.selectedMarker) {
            const prevCinema = this.selectedMarker.getExtData();
            this.selectedMarker.setContent(this.createMarkerContent(prevCinema, 'normal'));
          }
          this.selectedMarker = marker;
        } else if (state === 'hovered') {
          if (this.hoveredMarker && this.hoveredMarker !== this.selectedMarker) {
            const prevCinema = this.hoveredMarker.getExtData();
            this.hoveredMarker.setContent(this.createMarkerContent(prevCinema, 'normal'));
          }
          this.hoveredMarker = marker;
        }
      }
    },
    
    // 将地图中心定位到影院
    centerMapOnCinema(cinema) {
      if (this.map) {
        this.map.setCenter([cinema.lng, cinema.lat]);
        this.map.setZoom(15);
      }
    },
    
    // 地图控制函数
    zoomIn() {
      if (this.map) {
        this.map.zoomIn();
      }
    },
    
    zoomOut() {
      if (this.map) {
        this.map.zoomOut();
      }
    },
    
    // 定位我的位置
    locateMe() {
      if (!this.map) return;
      
      if (navigator.geolocation) {
        this.showSearchStatus('info', '正在获取位置...');
        
        navigator.geolocation.getCurrentPosition(
          (position) => {
            this.currentPosition = [position.coords.longitude, position.coords.latitude];
            
            // 清除旧的位置标记
            if (this.userMarker) {
              this.userMarker.setMap(null);
            }
            
            // 添加当前位置标记
            this.userMarker = new window.AMap.Marker({
              position: this.currentPosition,
              map: this.map,
              content: `<div style="
                width: 20px;
                height: 20px;
                background: #007bff;
                border-radius: 50%;
                border: 3px solid white;
                box-shadow: 0 0 10px #007bff;
              "></div>`,
              zIndex: 100
            });
            
            this.map.setCenter(this.currentPosition);
            this.map.setZoom(15);
            
            this.showSearchStatus('success', '已定位到您的位置');
          },
          (error) => {
            console.error('定位失败:', error);
            let message = '定位失败';
            switch(error.code) {
              case 1:
                message = '用户拒绝了定位请求';
                break;
              case 2:
                message = '位置信息不可用';
                break;
              case 3:
                message = '定位请求超时';
                break;
            }
            this.showSearchStatus('error', message);
          }
        );
      } else {
        this.showSearchStatus('error', '您的浏览器不支持定位功能');
      }
    },
    
    // 重置视图
    resetView() {
      if (this.map && this.cinemas.length > 0) {
        this.map.setCenter([this.cinemas[0].lng, this.cinemas[0].lat]);
        this.map.setZoom(12);
      }
    },
    
    // 搜索影院
    async searchCinemas() {
      if (!this.searchKeyword.trim()) {
        this.showSearchStatus('error', '请输入搜索关键词');
        return;
      }

      this.isLoading = true;
      this.cinemas = [];
      this.selectedCinema = null;
      this.clearMarkers();
      this.showSearchStatus('info', '正在搜索影院...');

      try {
        // 模拟搜索延迟
        await new Promise(resolve => setTimeout(resolve, 1500));
        
        // 使用模拟数据
        this.loadDemoData(this.searchKeyword);
        
        this.showSearchStatus('success', `在"${this.searchKeyword}"找到 ${this.cinemas.length} 家影院`);
        
      } catch (error) {
        console.error('搜索影院失败：', error);
        this.showSearchStatus('error', '搜索失败，请重试');
        this.loadDemoData();
      } finally {
        this.isLoading = false;
      }
    },
    
    // 加载演示数据
    loadDemoData(city = '北京') {
      const demoCinemas = [
        {
          id: '1',
          name: `${city}万达影城(CBD店)`,
          address: `${city}市朝阳区建国路93号万达广场B座3层`,
          tel: '010-12345678',
          rating: '4.5',
          price: '¥45起',
          features: ['IMAX', '3D', '杜比全景声', '免费停车'],
          lat: 39.90923,
          lng: 116.452
        },
        {
          id: '2',
          name: `UME影城(${city}中心店)`,
          address: `${city}市商业区购物中心5-6层`,
          tel: '010-87654321',
          rating: '4.3',
          price: '¥42起',
          features: ['4DX', '3D', '巨幕厅', '会员优惠'],
          lat: 39.914,
          lng: 116.407
        },
        {
          id: '3',
          name: `CGV影城(${city}旗舰店)`,
          address: `${city}市繁华区商业中心L3`,
          tel: '010-23456789',
          rating: '4.6',
          price: '¥48起',
          features: ['IMAX', '4D', '黄金位置', '餐饮服务'],
          lat: 39.905,
          lng: 116.427
        },
        {
          id: '4',
          name: `金逸影城(${city}影城店)`,
          address: `${city}市购物区大悦城8层`,
          tel: '010-34567890',
          rating: '4.4',
          price: '¥40起',
          features: ['3D', '情侣座', '儿童优惠', '商场停车'],
          lat: 39.917,
          lng: 116.432
        },
        {
          id: '5',
          name: `博纳国际影城(${city}店)`,
          address: `${city}市商业区ID MALL 5层`,
          tel: '010-56789012',
          rating: '4.2',
          price: '¥38起',
          features: ['激光厅', '3D', '会员日', '免费WIFI'],
          lat: 39.911,
          lng: 116.445
        },
        {
          id: '6',
          name: `卢米埃影城(${city}天街店)`,
          address: `${city}市天街购物中心西区4层`,
          tel: '010-67890123',
          rating: '4.7',
          price: '¥50起',
          features: ['IMAX', '4D', '贵宾厅', '专属停车'],
          lat: 39.901,
          lng: 116.462
        }
      ];
      
      this.cinemas = demoCinemas;
      this.searchStats = `在"${city}"找到 ${this.cinemas.length} 家影院`;
      
      // 在地图上添加标记
      this.$nextTick(() => {
        this.addMarkers();
      });
    },
    
    // 显示搜索状态
    showSearchStatus(type, message) {
      this.searchStatus = {
        type,
        message,
        icon: type === 'success' ? 'fa fa-check-circle' : 
              type === 'error' ? 'fa fa-exclamation-circle' : 'fa fa-info-circle'
      };
      
      setTimeout(() => {
        this.searchStatus = null;
      }, 5000);
    },
    
    // 选择影院
    selectCinema(cinema) {
      this.selectedCinema = cinema;
      this.hoveredCinema = null;
      this.updateMarkerState(cinema, 'selected');
      this.centerMapOnCinema(cinema);
    },
    
    // 悬停影院
    highlightCinema(cinema) {
      this.hoveredCinema = cinema;
      this.updateMarkerState(cinema, 'hovered');
    },
    
    // 取消悬停
    unhighlightCinema() {
      this.hoveredCinema = null;
      if (this.hoveredMarker && this.hoveredMarker !== this.selectedMarker) {
        const cinema = this.hoveredMarker.getExtData();
        this.hoveredMarker.setContent(this.createMarkerContent(cinema, 'normal'));
        this.hoveredMarker = null;
      }
    },
    
    // 购票功能完整实现
    showTicketSelection(cinema) {
      if (!this.isLogin) {
        this.$emit('needLogin');
        return;
      }
      
      this.selectedCinema = cinema;
      this.loadMovies();
      this.showTicketModal = true;
      this.resetTicketSelection();
    },
    
    resetTicketSelection() {
      this.selectedMovie = null;
      this.selectedTime = null;
      this.selectedSeats = [];
      this.soldSeats = this.generateSoldSeats();
    },
    
    generateSoldSeats() {
      // 随机生成一些已售座位
      const sold = [];
      for (let i = 0; i < 15; i++) {
        const row = String.fromCharCode(65 + Math.floor(Math.random() * 8));
        const col = Math.floor(Math.random() * 10) + 1;
        sold.push(`${row}${col}`);
      }
      return sold;
    },
    
    loadMovies() {
      this.movies = [
        {
          id: 1,
          name: '沙丘2',
          duration: '166分钟',
          type: '科幻/冒险',
          rating: '9.2'
        },
        {
          id: 2,
          name: '热辣滚烫',
          duration: '129分钟',
          type: '喜剧/剧情',
          rating: '8.7'
        },
        {
          id: 3,
          name: '第二十条',
          duration: '141分钟',
          type: '剧情/喜剧',
          rating: '8.9'
        }
      ];
    },
    
    selectMovie(movie) {
      this.selectedMovie = movie;
      this.selectedTime = null;
      this.selectedSeats = [];
      this.loadTimeSlots();
    },
    
    loadTimeSlots() {
      this.timeSlots = [
        {
          id: 1,
          time: '14:30',
          hall: '1号激光厅',
          price: '¥45',
          language: '国语2D'
        },
        {
          id: 2,
          time: '16:45',
          hall: '2号IMAX厅',
          price: '¥65',
          language: '英语IMAX'
        },
        {
          id: 3,
          time: '19:20',
          hall: '3号杜比厅',
          price: '¥55',
          language: '国语杜比'
        }
      ];
    },
    
    selectTime(slot) {
      this.selectedTime = slot;
      this.selectedSeats = [];
      this.soldSeats = this.generateSoldSeats();
    },
    
    getSeatClass(row, col) {
      const seatId = `${row}${col}`;
      if (this.selectedSeats.includes(seatId)) return 'selected';
      if (this.soldSeats.includes(seatId)) return 'sold';
      if (['A', 'B'].includes(row)) return 'vip';
      return 'available';
    },
    
    toggleSeat(row, col) {
      const seatId = `${row}${col}`;
      if (this.soldSeats.includes(seatId)) return;
      
      const index = this.selectedSeats.indexOf(seatId);
      if (index > -1) {
        this.selectedSeats.splice(index, 1);
      } else {
        this.selectedSeats.push(seatId);
      }
    },
    
    confirmOrder() {
      if (!this.isLogin) {
        this.$emit('needLogin');
        return;
      }
      
      if (this.selectedSeats.length === 0) {
        alert('请选择座位');
        return;
      }
      
      this.orderNumber = 'CM' + Date.now();
      this.ticketNumber = 'TK' + Math.random().toString(36).substr(2, 8).toUpperCase();
      this.showTicketModal = false;
      this.showPaymentModal = true;
      this.startPaymentTimer();
    },
    
    startPaymentTimer() {
      this.minutes = 15;
      this.seconds = 0;
      
      if (this.paymentTimer) {
        clearInterval(this.paymentTimer);
      }
      
      this.paymentTimer = setInterval(() => {
        if (this.seconds > 0) {
          this.seconds--;
        } else if (this.minutes > 0) {
          this.minutes--;
          this.seconds = 59;
        } else {
          clearInterval(this.paymentTimer);
          this.closePaymentModal();
          alert('支付超时，订单已取消');
        }
      }, 1000);
    },
    
    closePaymentModal() {
      this.showPaymentModal = false;
      if (this.paymentTimer) {
        clearInterval(this.paymentTimer);
      }
    },
    
    completePayment() {
      this.closePaymentModal();
      this.showSuccessModal = true;
    },
    
    closeSuccessModal() {
      this.showSuccessModal = false;
      this.resetTicketSelection();
    },
    
    downloadTicket() {
      const ticketData = {
        cinema: this.selectedCinema.name,
        movie: this.selectedMovie.name,
        time: this.selectedTime.time,
        hall: this.selectedTime.hall,
        seats: this.selectedSeats.join(', '),
        ticketNumber: this.ticketNumber,
        orderNumber: this.orderNumber,
        totalPrice: this.totalPrice,
        purchaseTime: new Date().toLocaleString()
      };
      
      const content = `
电影票信息
========================
影院: ${ticketData.cinema}
电影: ${ticketData.movie}
场次: ${ticketData.time} ${ticketData.hall}
座位: ${ticketData.seats}
票号: ${ticketData.ticketNumber}
订单号: ${ticketData.orderNumber}
总价: ¥${ticketData.totalPrice}
购票时间: ${ticketData.purchaseTime}
      `;
      
      const blob = new Blob([content], { type: 'text/plain;charset=utf-8' });
      const url = window.URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = `电影票_${ticketData.ticketNumber}.txt`;
      a.click();
      window.URL.revokeObjectURL(url);
      
      this.closeSuccessModal();
    },
    
    closeTicketModal() {
      this.showTicketModal = false;
      this.resetTicketSelection();
    }
  }
};
</script>
<style scoped>
/* ========== 基础样式 ========== */
.cinema-search-page {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
  padding: 2rem;
  background: linear-gradient(135deg, #0a0f19 0%, #1a1f2e 100%);
  color: #e0e0e0;
  overflow-x: hidden;
}

.search-header {
  max-width: 1600px;
  margin: 0 auto 2rem;
  width: 100%;
  text-align: center;
}

.page-title {
  font-size: 2.5rem;
  color: #00f7ff;
  margin-bottom: 0.5rem;
  text-shadow: 0 0 10px rgba(0, 247, 255, 0.5);
}

.page-subtitle {
  color: #b0b8c0;
  margin-bottom: 1.5rem;
  font-size: 1.1rem;
}

.search-controls {
  display: flex;
  justify-content: center;
  margin-bottom: 1.5rem;
}

.search-input-container {
  display: flex;
  background: rgba(10, 15, 25, 0.8);
  border: 1px solid rgba(0, 247, 255, 0.3);
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 0 15px rgba(0, 247, 255, 0.1);
  max-width: 600px;
  width: 100%;
}

.search-input {
  flex: 1;
  padding: 1rem 1.5rem;
  background: transparent;
  border: none;
  color: #e0e0e0;
  font-size: 1rem;
  outline: none;
}

.search-input::placeholder {
  color: #8d9ba8;
}

.search-btn {
  background: linear-gradient(90deg, #00f7ff, #00a8b0);
  color: #0a0f19;
  border: none;
  padding: 0 2rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  font-size: 1rem;
}

.search-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 0 20px rgba(0, 247, 255, 0.4);
}

.search-status {
  padding: 1rem;
  border-radius: 8px;
  margin-top: 1rem;
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  font-weight: 500;
  animation: fadeIn 0.3s ease;
}

.search-status.success {
  background: rgba(40, 167, 69, 0.1);
  color: #28a745;
  border: 1px solid rgba(40, 167, 69, 0.3);
}

.search-status.error {
  background: rgba(220, 53, 69, 0.1);
  color: #dc3545;
  border: 1px solid rgba(220, 53, 69, 0.3);
}

.search-status.info {
  background: rgba(0, 247, 255, 0.1);
  color: #00f7ff;
  border: 1px solid rgba(0, 247, 255, 0.3);
}

@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}

/* ========== 地图和结果容器布局 - 地图更宽 ========== */
.search-content {
  display: flex;
  flex: 1;
  gap: 1.5rem;
  max-width: 1600px;
  margin: 0 auto;
  width: 100%;
}

/* ========== 地图容器样式 - 更宽 ========== */
.map-container {
  flex: 2; /* 从1.2增加到2，使地图更宽 */
  min-width: 0;
  background: rgba(10, 15, 25, 0.8);
  border-radius: 12px;
  overflow: hidden;
  border: 1px solid rgba(0, 247, 255, 0.3);
  box-shadow: 0 0 25px rgba(0, 0, 0, 0.5);
  position: relative;
}

#cinema-map {
  width: 100%;
  height: 100%;
  min-height: 650px; /* 增加最小高度 */
  border-radius: 12px;
}

/* ========== 增强的地图控件样式 - 微透明带图标 ========== */
.map-controls {
  position: absolute;
  top: 1.5rem;
  right: 1.5rem;
  z-index: 1000;
  display: flex;
  flex-direction: column;
  gap: 0.8rem;
}

.map-btn {
  width: 52px; /* 增大按钮 */
  height: 52px;
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: all 0.3s ease;
  font-size: 1.4rem;
  border: none;
  color: white;
  font-weight: bold;
  position: relative;
  overflow: hidden;
  
  /* 微透明毛玻璃效果 */
  background: rgba(16, 22, 36, 0.7);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  border: 1px solid rgba(0, 247, 255, 0.4);
  box-shadow: 0 0 15px rgba(0, 0, 0, 0.4);
}

/* Font Awesome图标样式 */
.map-btn i {
  font-size: 1.2rem;
  filter: drop-shadow(0 0 5px currentColor);
  transition: transform 0.3s ease;
}

.map-btn:hover i {
  transform: scale(1.2);
}

/* 机甲组装点击动画 */
.map-btn:active {
  animation: mechAssemble 0.6s ease-out;
}

@keyframes mechAssemble {
  0% {
    transform: scale(1) rotate(0deg);
    box-shadow: 0 0 15px rgba(0, 0, 0, 0.4);
  }
  20% {
    transform: scale(0.85) rotate(-5deg);
    box-shadow: 0 0 30px rgba(0, 247, 255, 0.8);
    filter: brightness(1.5);
  }
  40% {
    transform: scale(1.15) rotate(5deg);
    box-shadow: 0 0 40px rgba(0, 247, 255, 1);
    filter: brightness(2);
  }
  60% {
    transform: scale(0.95) rotate(-2deg);
    box-shadow: 0 0 50px rgba(0, 247, 255, 1), 0 0 60px rgba(0, 247, 255, 0.8);
    filter: brightness(1.8);
  }
  80% {
    transform: scale(1.05) rotate(2deg);
    box-shadow: 0 0 35px rgba(0, 247, 255, 0.9);
    filter: brightness(1.3);
  }
  100% {
    transform: scale(1) rotate(0deg);
    box-shadow: 0 0 15px rgba(0, 0, 0, 0.4);
    filter: brightness(1);
  }
}

/* 按钮悬停效果 - 发光 */
.map-btn:hover {
  transform: translateY(-3px) scale(1.05);
  filter: brightness(1.3);
  box-shadow: 0 0 25px currentColor;
}

/* 不同按钮的颜色 */
.map-btn.zoom-in {
  color: #00f7ff;
}

.map-btn.zoom-out {
  color: #ff3366;
}

.map-btn.locate {
  color: #28a745;
}

.map-btn.reset {
  color: #ffc107;
}

/* 光效 */
.map-btn::before {
  content: '';
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.4), transparent);
  transition: left 0.6s;
}

.map-btn:hover::before {
  left: 100%;
}

/* ========== 图例 ========== */
.map-legend {
  position: absolute;
  bottom: 1.5rem;
  left: 1.5rem;
  background: rgba(10, 15, 25, 0.9);
  border: 1px solid rgba(0, 247, 255, 0.3);
  border-radius: 10px;
  padding: 1rem;
  z-index: 1000;
  font-size: 0.9rem;
}

.legend-item {
  display: flex;
  align-items: center;
  gap: 0.8rem;
  margin-bottom: 0.5rem;
  color: #e0e0e0;
}

.legend-color {
  width: 16px;
  height: 16px;
  border-radius: 50%;
}

.legend-color.selected {
  background: #00f7ff;
  box-shadow: 0 0 8px rgba(0, 247, 255, 0.8);
}

.legend-color.hovered {
  background: #ff3366;
  box-shadow: 0 0 8px rgba(255, 51, 102, 0.8);
}

.legend-color.normal {
  background: #28a745;
  box-shadow: 0 0 8px rgba(40, 167, 69, 0.8);
}

/* ========== 结果容器样式 ========== */
.results-container {
  flex: 0.6; /* 从0.8调整到0.6，让地图更突出 */
  min-width: 0;
  background: rgba(10, 15, 25, 0.8);
  border-radius: 12px;
  border: 1px solid rgba(0, 247, 255, 0.3);
  overflow: hidden;
  box-shadow: 0 0 25px rgba(0, 0, 0, 0.5);
  min-height: 650px;
  display: flex;
  flex-direction: column;
}

.results-header {
  padding: 1.5rem;
  background: rgba(0, 247, 255, 0.1);
  border-bottom: 1px solid rgba(0, 247, 255, 0.3);
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.results-title {
  color: #00f7ff;
  margin: 0;
  font-size: 1.3rem;
}

.search-stats {
  color: #00f7ff;
  font-size: 0.9rem;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.cinema-list {
  flex: 1;
  overflow-y: auto;
  padding: 1.5rem;
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.cinema-item {
  background: rgba(18, 26, 43, 0.8);
  border: 1px solid rgba(0, 247, 255, 0.2);
  border-radius: 10px;
  padding: 1.5rem;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
}

.cinema-item:hover {
  border-color: rgba(0, 247, 255, 0.5);
  transform: translateY(-3px);
  box-shadow: 0 8px 20px rgba(0, 247, 255, 0.2);
  background: rgba(0, 247, 255, 0.05);
}

.cinema-item.active {
  border-color: #00f7ff;
  background: rgba(0, 247, 255, 0.1);
  box-shadow: 0 0 15px rgba(0, 247, 255, 0.3);
}

.cinema-item.hovered {
  border-color: #ff3366;
  background: rgba(255, 51, 102, 0.05);
}

.cinema-info {
  flex: 1;
}

.cinema-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
}

.cinema-name {
  color: #00f7ff;
  margin: 0;
  font-size: 1.2rem;
  flex: 1;
}

.cinema-address,
.cinema-tel {
  color: #b0b8c0;
  font-size: 0.9rem;
  margin-bottom: 0.8rem;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.cinema-tags {
  display: flex;
  gap: 0.5rem;
  margin: 1rem 0;
  flex-wrap: wrap;
}

.tag {
  padding: 0.3rem 0.8rem;
  border-radius: 6px;
  font-size: 0.8rem;
  border: 1px solid;
  display: inline-flex;
  align-items: center;
  gap: 0.3rem;
}

.rating-tag {
  background: rgba(255, 193, 7, 0.15);
  color: #ffc107;
  border-color: rgba(255, 193, 7, 0.3);
}

.price-tag {
  background: rgba(40, 167, 69, 0.15);
  color: #28a745;
  border-color: rgba(40, 167, 69, 0.3);
}

.feature-tag {
  background: rgba(255, 51, 102, 0.15);
  color: #ff3366;
  border-color: rgba(255, 51, 102, 0.3);
}

.cinema-features {
  display: flex;
  gap: 0.5rem;
  margin-top: 0.8rem;
  flex-wrap: wrap;
}

.cinema-features .feature-item {
  background: rgba(0, 247, 255, 0.1);
  color: #00f7ff;
  padding: 0.2rem 0.6rem;
  border-radius: 4px;
  font-size: 0.75rem;
  border: 1px solid rgba(0, 247, 255, 0.2);
}

.cinema-actions {
  display: flex;
  flex-direction: column;
  gap: 0.8rem;
  margin-left: 1rem;
}

.action-btn {
  background: rgba(0, 247, 255, 0.1);
  color: #00f7ff;
  border: 1px solid rgba(0, 247, 255, 0.3);
  padding: 0.6rem 1.2rem;
  border-radius: 6px;
  font-size: 0.9rem;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  justify-content: center;
  min-width: 80px;
}

.action-btn:hover {
  background: rgba(0, 247, 255, 0.2);
  border-color: rgba(0, 247, 255, 0.6);
  transform: translateY(-2px);
}

.ticket-btn {
  background: rgba(255, 193, 7, 0.2);
  color: #ffc107;
  border-color: rgba(255, 193, 7, 0.3);
}

.ticket-btn:hover {
  background: rgba(255, 193, 7, 0.3);
  border-color: rgba(255, 193, 7, 0.6);
}

.empty-state,
.loading-state {
  text-align: center;
  padding: 3rem 1rem;
  color: #8d9ba8;
  flex: 1;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
}

.empty-state i {
  font-size: 3rem;
  margin-bottom: 1rem;
  color: rgba(0, 247, 255, 0.5);
}

.empty-tip {
  font-size: 0.9rem;
  margin-bottom: 1.5rem;
  color: #b0b8c0;
}

.demo-btn {
  background: linear-gradient(90deg, #00f7ff, #00a8b0);
  color: #0a0f19;
  border: none;
  padding: 0.75rem 1.5rem;
  border-radius: 8px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
}

.demo-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 0 15px rgba(0, 247, 255, 0.4);
}

.loading-state .loading-spinner {
  width: 40px;
  height: 40px;
  border: 4px solid rgba(0, 247, 255, 0.3);
  border-top: 4px solid #00f7ff;
  border-radius: 50%;
  animation: spin 1s linear infinite;
  margin: 0 auto 1.5rem;
}

@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}

/* ========== 弹窗样式 ========== */
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.95);
  backdrop-filter: blur(8px);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 2000;
  padding: 2rem;
  animation: fadeIn 0.3s ease;
}

.modal-content {
  background: #121a2b;
  border-radius: 16px;
  width: 100%;
  max-width: 850px;
  max-height: 90vh;
  overflow-y: auto;
  border: 1px solid rgba(0, 247, 255, 0.4);
  box-shadow: 0 0 60px rgba(0, 247, 255, 0.3);
  animation: modalSlideIn 0.3s ease;
}

@keyframes modalSlideIn {
  from { opacity: 0; transform: translateY(30px); }
  to { opacity: 1; transform: translateY(0); }
}

.modal-header {
  padding: 1.5rem 2rem;
  background: linear-gradient(90deg, #0a0f19, #1a1f2e);
  border-bottom: 2px solid rgba(0, 247, 255, 0.3);
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.modal-header h3 {
  margin: 0;
  color: #00f7ff;
  font-size: 1.5rem;
}

.btn-close {
  background: transparent;
  border: none;
  color: #b0b8c0;
  font-size: 1.3rem;
  cursor: pointer;
  transition: all 0.3s ease;
  padding: 0.5rem;
  border-radius: 6px;
}

.btn-close:hover {
  color: #ff3366;
  background: rgba(255, 51, 102, 0.1);
  transform: rotate(90deg);
}

.modal-body {
  padding: 2rem;
}

/* ========== 电影选择 ========== */
.movie-selection h4 {
  color: #00f7ff;
  margin-bottom: 1.5rem;
  font-size: 1.3rem;
}

.movie-list {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: 1.2rem;
  margin-bottom: 2rem;
}

.movie-item {
  background: rgba(18, 26, 43, 0.8);
  border: 1px solid rgba(0, 247, 255, 0.2);
  border-radius: 12px;
  padding: 1.2rem;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
}

.movie-item:hover {
  border-color: rgba(0, 247, 255, 0.5);
  transform: translateY(-5px);
  box-shadow: 0 10px 25px rgba(0, 247, 255, 0.2);
}

.movie-item.active {
  border-color: #00f7ff;
  background: rgba(0, 247, 255, 0.1);
  box-shadow: 0 0 20px rgba(0, 247, 255, 0.3);
}

.movie-poster {
  width: 100%;
  height: 220px;
  border-radius: 8px;
  background: linear-gradient(135deg, #1a1f2e, #0a0f19);
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 1rem;
  color: #00f7ff;
  font-size: 3rem;
  border: 2px solid rgba(0, 247, 255, 0.3);
}

.movie-info h5 {
  color: #e0e0e0;
  margin: 0 0 0.8rem 0;
  font-size: 1.1rem;
}

.movie-duration,
.movie-type,
.movie-rating {
  color: #b0b8c0;
  font-size: 0.9rem;
  margin: 0.3rem 0;
}

.movie-rating {
  color: #ffc107;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.3rem;
  margin-top: 0.5rem;
}

/* ========== 场次选择 ========== */
.time-selection h4 {
  color: #00f7ff;
  margin-bottom: 1.5rem;
  font-size: 1.3rem;
}

.time-list {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(180px, 1fr));
  gap: 1rem;
  margin-bottom: 2rem;
}

.time-item {
  background: rgba(18, 26, 43, 0.8);
  border: 1px solid rgba(0, 247, 255, 0.2);
  border-radius: 10px;
  padding: 1.2rem;
  cursor: pointer;
  transition: all 0.3s ease;
}

.time-item:hover {
  border-color: rgba(0, 247, 255, 0.5);
  transform: translateY(-3px);
  box-shadow: 0 8px 20px rgba(0, 247, 255, 0.2);
}

.time-item.active {
  border-color: #00f7ff;
  background: rgba(0, 247, 255, 0.1);
  box-shadow: 0 0 15px rgba(0, 247, 255, 0.3);
}

.time-info {
  margin-bottom: 1rem;
}

.time {
  display: block;
  font-size: 1.3rem;
  font-weight: bold;
  color: #00f7ff;
  margin-bottom: 0.5rem;
}

.hall {
  display: block;
  color: #b0b8c0;
  font-size: 0.9rem;
  margin-bottom: 0.5rem;
}

.price-info .price {
  color: #ffc107;
  font-weight: bold;
  font-size: 1.2rem;
}

.language {
  color: #b0b8c0;
  font-size: 0.8rem;
}

/* ========== 座位选择 ========== */
.seat-selection h4 {
  color: #00f7ff;
  margin-bottom: 1.5rem;
  font-size: 1.3rem;
}

.screen {
  text-align: center;
  padding: 1.5rem;
  background: linear-gradient(to bottom, rgba(0, 247, 255, 0.1), rgba(0, 247, 255, 0.05));
  border-radius: 12px;
  margin-bottom: 2rem;
  color: #00f7ff;
  font-weight: bold;
  font-size: 1.2rem;
  border: 1px solid rgba(0, 247, 255, 0.3);
  box-shadow: 0 0 10px rgba(0, 247, 255, 0.2);
}

.seats-container {
  padding: 2rem;
  background: rgba(10, 15, 25, 0.6);
  border-radius: 12px;
  margin-bottom: 2rem;
  border: 1px solid rgba(0, 247, 255, 0.2);
}

.seat-row {
  display: flex;
  align-items: center;
  gap: 0.6rem;
  margin-bottom: 1.2rem;
  justify-content: center;
}

.row-label {
  width: 30px;
  text-align: center;
  color: #b0b8c0;
  font-size: 0.9rem;
  font-weight: bold;
}

.seat {
  width: 40px;
  height: 40px;
  border-radius: 8px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 0.9rem;
  cursor: pointer;
  transition: all 0.3s ease;
  border: 2px solid;
  font-weight: bold;
  color: #0a0f19;
}

.seat.available {
  background: rgba(40, 167, 69, 0.4);
  border-color: rgba(40, 167, 69, 0.7);
  color: #28a745;
}

.seat.selected {
  background: rgba(0, 247, 255, 0.4);
  border-color: rgba(0, 247, 255, 0.8);
  color: #00f7ff;
  transform: scale(1.1);
  box-shadow: 0 0 10px rgba(0, 247, 255, 0.5);
}

.seat.sold {
  background: rgba(108, 117, 125, 0.4);
  border-color: rgba(108, 117, 125, 0.7);
  color: #6c757d;
  cursor: not-allowed;
}

.seat.vip {
  background: rgba(255, 193, 7, 0.4);
  border-color: rgba(255, 193, 7, 0.8);
  color: #ffc107;
}

.seat-legend {
  display: flex;
  justify-content: center;
  gap: 2rem;
  margin-bottom: 2rem;
  padding: 1.2rem;
  background: rgba(0, 247, 255, 0.05);
  border-radius: 10px;
  border: 1px solid rgba(0, 247, 255, 0.2);
  flex-wrap: wrap;
}

.seat-legend .legend-item {
  display: flex;
  align-items: center;
  gap: 0.8rem;
  color: #e0e0e0;
  font-size: 0.9rem;
}

.seat-sample {
  width: 24px;
  height: 24px;
  border-radius: 6px;
  border: 2px solid;
}

.seat-sample.available {
  background: rgba(40, 167, 69, 0.4);
  border-color: rgba(40, 167, 69, 0.7);
}

.seat-sample.selected {
  background: rgba(0, 247, 255, 0.4);
  border-color: rgba(0, 247, 255, 0.8);
}

.seat-sample.sold {
  background: rgba(108, 117, 125, 0.4);
  border-color: rgba(108, 117, 125, 0.7);
}

.seat-sample.vip {
  background: rgba(255, 193, 7, 0.4);
  border-color: rgba(255, 193, 7, 0.8);
}

/* ========== 订单摘要 ========== */
.order-summary {
  background: rgba(0, 247, 255, 0.05);
  padding: 1.8rem;
  border-radius: 12px;
  margin-bottom: 2rem;
  border: 1px solid rgba(0, 247, 255, 0.2);
}

.order-summary h4 {
  color: #00f7ff;
  margin-bottom: 1.5rem;
  font-size: 1.3rem;
}

.summary-details p {
  margin: 0.8rem 0;
  color: #e0e0e0;
  font-size: 1rem;
}

.summary-details strong {
  color: #00f7ff;
}

.total-price {
  margin-top: 1rem;
  padding-top: 1rem;
  border-top: 2px solid rgba(0, 247, 255, 0.3);
  font-weight: bold;
  color: #ffc107;
  font-size: 1.5rem;
}

.total-price span {
  color: #ffc107;
}

.modal-actions {
  display: flex;
  gap: 1rem;
  justify-content: flex-end;
}

.btn {
  padding: 0.8rem 1.8rem;
  border-radius: 8px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  border: none;
  font-size: 0.9rem;
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
}

.btn-outline {
  background: transparent;
  color: #b0b8c0;
  border: 1px solid rgba(0, 247, 255, 0.3);
}

.btn-outline:hover {
  border-color: rgba(0, 247, 255, 0.6);
  color: #00f7ff;
  transform: translateY(-2px);
}

.btn-primary {
  background: linear-gradient(90deg, #00f7ff, #00a8b0);
  color: #0a0f19;
  border: none;
}

.btn-primary:hover {
  transform: translateY(-2px);
  box-shadow: 0 0 20px rgba(0, 247, 255, 0.4);
}

.btn-primary:disabled {
  opacity: 0.6;
  cursor: not-allowed;
  transform: none;
  box-shadow: none;
}

.btn-success {
  background: linear-gradient(90deg, #28a745, #20c997);
  color: white;
  border: none;
}

.btn-success:hover {
  transform: translateY(-2px);
  box-shadow: 0 0 15px rgba(40, 167, 69, 0.4);
}

/* ========== 支付弹窗 ========== */
.payment-info {
  display: flex;
  gap: 2rem;
  margin-bottom: 2rem;
}

.qr-code {
  flex: 1;
  text-align: center;
}

.qr-placeholder {
  width: 220px;
  height: 220px;
  margin: 0 auto 1.5rem;
  position: relative;
  background: white;
  border-radius: 12px;
  overflow: hidden;
  padding: 12px;
  box-shadow: 0 0 20px rgba(0, 247, 255, 0.3);
}

.qr-grid {
  display: flex;
  flex-direction: column;
  gap: 1px;
  height: 100%;
}

.qr-row {
  display: flex;
  gap: 1px;
  flex: 1;
}

.qr-cell {
  flex: 1;
  background: white;
}

.qr-cell.black {
  background: black;
}

.qr-center {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  font-size: 2.5rem;
  color: #0a0f19;
}

.qr-tip {
  color: #b0b8c0;
  font-size: 0.9rem;
  margin-bottom: 0.5rem;
}

.amount {
  color: #ffc107;
  font-weight: bold;
  font-size: 1.5rem;
}

.order-details {
  flex: 1;
}

.order-details h4 {
  color: #00f7ff;
  margin-bottom: 1.5rem;
  font-size: 1.2rem;
}

.detail-item {
  display: flex;
  margin-bottom: 1rem;
  padding-bottom: 1rem;
  border-bottom: 1px solid rgba(0, 247, 255, 0.1);
}

.detail-item:last-child {
  border-bottom: none;
}

.detail-item label {
  width: 80px;
  color: #b0b8c0;
  font-size: 0.9rem;
}

.detail-item span {
  flex: 1;
  color: #e0e0e0;
  font-size: 0.9rem;
}

.detail-item.total {
  border-bottom: none;
  font-weight: bold;
  margin-top: 1rem;
}

.detail-item.total .amount {
  color: #ffc107;
  font-size: 1.5rem;
}

.payment-timer {
  margin-top: 1.5rem;
  padding: 1rem;
  background: rgba(220, 53, 69, 0.1);
  border-radius: 8px;
  border: 1px solid rgba(220, 53, 69, 0.3);
  color: #dc3545;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.9rem;
}

.time-remaining {
  font-weight: bold;
  font-size: 1.2rem;
}

.payment-actions {
  display: flex;
  gap: 1rem;
  justify-content: flex-end;
}

/* ========== 成功弹窗 ========== */
.success-content {
  text-align: center;
  margin-bottom: 2rem;
}

.success-content i {
  font-size: 4rem;
  color: #28a745;
  margin-bottom: 1rem;
}

.success-content h4 {
  color: #28a745;
  margin-bottom: 0.5rem;
  font-size: 1.8rem;
}

.success-content p {
  color: #b0b8c0;
  margin-bottom: 2rem;
  font-size: 1.1rem;
}

.ticket-info {
  display: flex;
  gap: 2rem;
  background: rgba(0, 247, 255, 0.05);
  border-radius: 12px;
  padding: 1.5rem;
  border: 1px solid rgba(0, 247, 255, 0.2);
  text-align: left;
}

.ticket-qr {
  flex-shrink: 0;
}

.ticket-qr-placeholder {
  background: white;
  border-radius: 8px;
  padding: 1.5rem;
  text-align: center;
  min-width: 180px;
}

.qr-code-ticket {
  width: 120px;
  height: 120px;
  margin: 0 auto 1rem;
  background: white;
  border-radius: 4px;
  overflow: hidden;
  padding: 5px;
}

.qr-ticket-grid {
  display: flex;
  flex-direction: column;
  gap: 1px;
  height: 100%;
}

.qr-ticket-row {
  display: flex;
  gap: 1px;
  flex: 1;
}

.qr-ticket-cell {
  flex: 1;
  background: white;
}

.qr-ticket-cell.black {
  background: black;
}

.ticket-number {
  color: #0a0f19;
  font-weight: bold;
  font-size: 1.1rem;
  letter-spacing: 1px;
}

.ticket-details {
  flex: 1;
}

.ticket-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
  padding-bottom: 1rem;
  border-bottom: 1px solid rgba(0, 247, 255, 0.2);
}

.ticket-header h5 {
  color: #00f7ff;
  margin: 0;
  font-size: 1.2rem;
}

.ticket-type {
  background: rgba(255, 51, 102, 0.2);
  color: #ff3366;
  padding: 0.3rem 0.6rem;
  border-radius: 4px;
  font-size: 0.8rem;
  border: 1px solid rgba(255, 51, 102, 0.3);
}

.ticket-body {
  display: flex;
  flex-direction: column;
  gap: 0.8rem;
  margin-bottom: 1rem;
}

.ticket-item {
  display: flex;
}

.ticket-item label {
  width: 60px;
  color: #b0b8c0;
  font-size: 0.9rem;
}

.ticket-item span {
  flex: 1;
  color: #e0e0e0;
  font-size: 0.9rem;
}

.ticket-footer .ticket-note {
  color: #8d9ba8;
  font-size: 0.8rem;
  font-style: italic;
  margin: 0;
}

/* ========== 响应式设计 ========== */
@media (max-width: 1100px) {
  .search-content {
    flex-direction: column;
  }
  
  .map-container, .results-container {
    flex: 1;
    min-height: 500px;
  }
}

@media (max-width: 768px) {
  .cinema-search-page {
    padding: 1rem;
  }
  
  .page-title {
    font-size: 2rem;
  }
  
  .search-input-container {
    flex-direction: column;
  }
  
  .search-input {
    min-width: auto;
  }
  
  .search-btn {
    padding: 1rem;
  }
  
  .cinema-list {
    padding: 1rem;
  }
  
  .cinema-item {
    flex-direction: column;
  }
  
  .cinema-actions {
    margin-left: 0;
    margin-top: 1rem;
    width: 100%;
  }
  
  .map-controls {
    top: 1rem;
    right: 1rem;
  }
  
  .map-legend {
    bottom: 1rem;
    left: 1rem;
    padding: 0.6rem;
    font-size: 0.75rem;
  }
  
  .modal-content {
    max-height: 80vh;
  }
  
  .modal-body {
    padding: 1.5rem;
  }
  
  .payment-info {
    flex-direction: column;
  }
  
  .ticket-info {
    flex-direction: column;
  }
}

@media (max-width: 480px) {
  .page-title {
    font-size: 1.8rem;
  }
  
  .page-subtitle {
    font-size: 1rem;
  }
  
  .modal-content {
    margin: 1rem;
  }
  
  .cinema-header {
    flex-direction: column;
    align-items: flex-start;
    gap: 0.5rem;
  }
  
  .map-btn {
    width: 44px;
    height: 44px;
  }
  
  .map-btn i {
    font-size: 1rem;
  }
  
  .seat {
    width: 32px; /* 缩小座位尺寸 */
    height: 32px;
    font-size: 0.8rem;
  }
}
</style>

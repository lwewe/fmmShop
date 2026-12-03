<template>
  <div class="location">
    <NProgress v-if="loadingflag"/>
    <!--    top-->
    <div class="topBack">
      <div class="shopTop">
        <div class="leftBox">
          <div class="shopIcon" v-if="pf=='mdl'||pf=='kfc'||pf == 'bsk' || pf == 'tas'"> 
            <img class="img" src="../../assets/order/h1.png" alt="">
          </div>
          <div class="shopIcon" v-if="pf=='xbk'|| pf == 'nx'">
            <img class="img" src="../../assets/order/lv2.png" alt="">
          </div>
          <div class="shopName">{{ orderShow.storeName }}</div>
          <div style="padding-top: 6px;margin-left: -2px">
            <van-icon name="arrow"/>
          </div>
        </div>
         
      </div>
      <!--      订单-->
           <!--      订单-->
      <div style="padding-bottom: 30px">
        <!-- 兼容：type 为 3 的情况 -->
        <div class="shopCenter" v-if="types == 3" v-for="(item, index) in getOrderGoodsList(orderShow, 3)" :key="index">
          <div class="shopImg">
            <img class="img" style="border-radius: 5px;" :src="getOrderImgUrl(item)" @error="onImgError" alt="">
          </div>
          <div class="shopInfo">
            <div class="shopTitle">{{ getOrderGoodsName(item) }}</div>
            <div class="filmName startTime">{{ getOrderGoodsSpec(item) }}</div>
            <div class="priceBox">
              <div>{{ item.quantity || item.num || item.count || 1 }}份</div>
              <div class="price">￥<span>{{ getOrderPrice(item) }}</span></div>
            </div>
          </div>
        </div>

        <!-- 兼容：type 不为 3 的情况（新老数据，包含 type 4） -->
        <div class="shopCenter" v-if="types != 3" v-for="(item, index) in getOrderGoodsList(orderShow, types)" :key="index">
          <div class="shopImg">
            <img class="img" style="border-radius: 5px;" :src="getOrderImgUrl(item)" @error="onImgError" alt="">
          </div>
          <div class="shopInfo">
            <div class="shopTitle">{{ getOrderGoodsName(item) }}</div>
            <div class="filmName startTime">{{ getOrderGoodsSpec(item) }}</div>
            <div class="priceBox">
              <div>{{ item.num || item.count || item.quantity || 1 }}份</div>
              <div class="price">￥<span>{{ getOrderPrice(item) }}</span></div>
            </div>
          </div>
        </div>
      </div>
      <div class="line">
        <div class="fullLeft"></div>
        <div class="fullLeft fullRight"></div>
      </div>
      <!--      合计-->
      <div class="full">
        合计
        <span>￥</span>
        <span class="fullMoney">{{ orderShow.zongji }}</span>
      </div>
    </div>
    <!--    v-if="orderShow.takeCode"-->
        <!-- 取餐信息区域 - 同时显示取餐码和二维码 -->
    <div class="orderCenter deliveryCode"
      v-if="(order.takeCode || order.codes || (takeCodes && takeCodes.length)) || qrCodes"
      style="display: block;">
      
      <div v-if="order.takeCode || order.codes || (takeCodes && takeCodes.length)" class="code-section">
        <div class="oederInfoText" style="padding: 0px;border: none;white-space: nowrap">取餐码</div>
        <div class="code-value">
          <span v-for="item in order.takeCode" :key="item" class="code-item">{{ item }}</span>
          <span v-if="order.codes && !order.takeCode">{{ order.codes }}</span>
          <span v-if="!order.takeCode && !order.codes && takeCodes && takeCodes.length">
            <span v-for="(item, idx) in takeCodes" :key="'t' + idx" class="code-item">{{ item }}</span>
          </span>
        </div>
      </div>

      <!-- 二维码部分 -->
      <div v-if="qrCodes" class="qrcode-section">
        <div class="qrcode-wrapper">
          <!-- 单个二维码展示 -->
          <div class="qrcode" v-if="qrCodeType === 'single'">
            <canvas id="QRCode_header" class="img"></canvas>
          </div>
          <!-- 多个二维码展示 -->
          <div class="qrcode-multiple" v-if="qrCodes && qrCodes.includes(' ')">
            <div v-for="(code, idx) in qrCodes.split(' ')" :key="idx" class="qrcode-item">
              <canvas :id="'QRCode_header_' + idx" class="img"></canvas>
            </div>
          </div>
        </div>
      </div>
    </div>
    <div class="orderCenter deliveryCode" v-if="order.delivery">
      <div class="oederInfoText" style="padding: 0px;border: none">配送状态</div>
      <div>
        <div @click="see">査看</div>
      </div>
    </div>
    <!--    center-->
    <div class="orderCenter">
      <div class="oederInfoText">订单信息</div>
      <div>
        <div class="status" v-for="item in orderInfo" :key="item.id" :style="{border:item.id==7?'none':''}">
          <div class="statusText">{{ item.text }}</div>
          <div class="copyBox">
            <div class="address">{{ item.content }}</div>
            <!--            <div class="copy" v-if="item.id==5" @click="copyText">-->
            <!--              <img class="img" src="../../assets/order/cp.png" alt="">-->
            <!--            </div>-->
          </div>
        </div>
      </div>
    </div>

    <!--    footer-->
    <div class="button">
      <!--      <div class="cancel">取消订单</div>-->
      <div class="cancel" @click="toKefu">在线客服</div>
      <div class="cancel toPay" @click="toPay" v-if="orderShow.status==0&&orderShow.packFlag != 2">去支付</div>
      <!--      <div class="cancel toPay xing">再来一单</div>-->
    </div>
  </div>
</template>
<script>
// getOderlist


// import clipboard from 'clipboard'
import {addcollect, getCateringdetail, getOderdetail,getOderdetails,getNewOrderDetail} from "@/api/mine";
import QRCode from "qrcode";
export default {
  name: "OrderDetail",
  data() {
    return { 
      qrCodes: "",
qrCodeType: "single",
takeCodes: [],
      types:'',
      orderInfo: [
        {
          id: 1,
          text: "订单状态",
          content: ""
        },
        {
          id: 2,
          text: "取餐门店",
          content: ""
        },
        {
          id: 3,
          text: "取餐位置",
          content: ""
        },
        {
          id: 4,
          text: "就餐方式",
          content: ""
        },
        {
          id: 5,
          text: "订单号",
          content: ""
        },
        {
          id: 6,
          text: "下单时间",
          content: ""
        },
        {
          id: 7,
          text: "联系方式",
          content: ""
        },

      ],
      isCollect: false,
      orderShow: {},
      order: {},
      loadingflag: true,
      pf: '',
      storeId: "",
      collectFlag: "",
      type:""
    }
  },
    computed: {
    qrCodeList() {
      if (this.qrCodes && this.qrCodes.includes(' ')) {
        return this.qrCodes.split(' ').filter(item => item.trim());
      }
      return [];
    }
  },
  watch: {
    qrCodes: {
      handler(newVal) {
        if (newVal && newVal.includes(' ')) {
          this.qrCodeType = 'multiple';
        } else {
          this.qrCodeType = 'single';
        }
      },
      immediate: true
    }
  },
  methods: {
        // ================= 增量：新增的兼容渲染方法 =================
    getOrderGoodsList(orderShow, type) {
      let raw = type == 3 ? orderShow.products : orderShow.goods;
      if (!raw) return [];
      if (Array.isArray(raw)) return raw;
      try {
        const parsed = JSON.parse(raw);
        return Array.isArray(parsed) ? parsed : [];
      } catch (e) {
        return [];
      }
    },
    getOrderImgUrl(item) {
      let url = item.imageUrl || item.goodImg || item.itemImage || item.goodsImage || item.productImage || '';
      if (!url) return 'https://yxfmm.bjyxfl.com/imgs/default-image.png';
      url = url.replace(/^http:\/\//, 'https://');
      url = url.split('!')[0];
      return url;
    },
    onImgError(e) {
      const fallback = 'https://yxfmm.bjyxfl.com/imgs/default-image.png';
      if (e.target.src !== fallback) e.target.src = fallback;
    },
    getOrderGoodsName(item) {
      return item.nameCn || item.goodName || item.itemName || item.productName || item.goodsName || item.name || ''
    },
    getOrderGoodsSpec(item) {
      return item.config || item.listname || item.goodlistname || item.memo || item.skuCode || '';
    },
    getOrderPrice(item) {
      let price = item.oPrice || item.sellPrice || item.amount || item.sumprice || item.totalAmount || 0
      if (typeof price === 'number') {
        return price.toFixed(2);
      }
      return price;
    },
    getQRCode() {
      let opts = {
        errorCorrectionLevel: "H", type: "image/png", quality: 0.3, margin: 0, width: 150, height: 150,
        color: { dark: "#000000", light: "#fff" },
      }
      if (this.qrCodeType === 'single') {
        let canvas = document.getElementById("QRCode_header");
        if (canvas && this.qrCodes) {
          QRCode.toCanvas(canvas, this.qrCodes, opts, (error) => {
            if (error) console.log("二维码加载失败", error);
          });
        }
      } else if (this.qrCodeType === 'multiple') {
        this.qrCodeList.forEach((code, index) => {
          let canvas = document.getElementById("QRCode_header_" + index);
          if (canvas && code) {
            QRCode.toCanvas(canvas, code, opts, (error) => {
              if (error) console.log(`二维码${index + 1}加载失败`, error);
            });
          }
        });
      }
    },
     getNewOrderDetailMethod(id, type) {
      this.takeCodes = []
      this.qrCodes = ''
      getNewOrderDetail({
        token: localStorage.getItem("token"),
        id: id
      }).then(res => {
        this.loadingflag = false
        if (res.code == 200) {
          this.orderShow = res.data.order_show
          this.order = res.data.order || {}
          this.collectFlag = res.data.collect_flag || ""
          this.types = this.orderShow.type

          this.orderInfo[0].content = this.orderShow.statusstr
          this.orderInfo[1].content = this.orderShow.storeName
          this.orderInfo[2].content = this.orderShow.storeAddress
          this.orderInfo[3].content = this.orderShow.packFlag == 0 ? "店内用餐" : this.orderShow.packFlag == 1 ? "打包" : this.orderShow.packFlag == 2 ? "外送" : ""
          this.orderInfo[4].content = this.orderShow.orderid

          if (this.orderShow.add_time) {
            this.orderInfo[5].content = this.timestampToTime(this.orderShow.add_time)
          }
          this.orderInfo[6].content = this.orderShow.phone

          // ===== 原有 takeCode 逻辑保留 =====
          if (this.orderShow.takeCode && this.orderShow.takeCode.length > 0) {
            this.qrCodes = this.orderShow.takeCode.length === 1 ? this.orderShow.takeCode[0] : this.orderShow.takeCode.join(' ')
          }

          // ===== 新增：兼容 takeInfoList（type 4 等） =====
          const takeInfoList = this.orderShow.takeInfoList || []
          if (takeInfoList.length > 0) {
            // 取餐码
            this.takeCodes = takeInfoList.map(i => i.takeInfo).filter(Boolean)
            // 二维码：仅当原有 takeCode 未产出 qrCodes 时才用 qrData 补
            if (!this.qrCodes) {
              const qrList = takeInfoList.map(i => i.qrData).filter(Boolean)
              if (qrList.length > 0) {
                this.qrCodes = qrList.length === 1 ? qrList[0] : qrList.join(' ')
              }
            }
          }

          // ===== 原有生成二维码逻辑保留 =====
          if (this.qrCodes) {
            this.$nextTick(() => {
              this.getQRCode()
            })
          }
        }
      })
    },
    
    toPay() {
      //     num1: this.num1,
      //     num2: this.num2,
      //     type: this.type,
      //     shopName: this.$route.query.shopName,
      //     orderid: res.data.orderid
      let num1 = 0
      let num2 = 0
      if (this.orderShow.pf == 'mdl') {
        num1 = 1
        num2 = 1
      } else if (this.orderShow.pf == 'kfc') {
        num1 = 2
        num2 = 1
      } else if (this.orderShow.pf == 'bsk') {
        num1 = 3
        num2 = 1
      } else if (this.orderShow.pf == 'xbk') {
        num1 = 4
        num2 = 2
      } else if (this.orderShow.pf == 'nx') {
        num1 = 5
        num2 = 2
      } else if (this.orderShow.pf == 'rxkf') {
        num1 = 6
        num2 = 2
      } else if (this.orderShow.pf == 'kd') {
        num1 = 7
        num2 = 1
      }
      window.location.href = this.$store.state.cakeUrl + "/checkstand?orderid=" + this.orderShow.id + "&type=" + this.orderShow.pf + "&shopName=" + this.orderShow.storeName + "&num1=" + num1 + "&num2=" + num2 + "&shop=" + 1
    },
    see() {
      if (this.order.courierLocationH5) {
        window.location.href = this.order.courierLocationH5
      }
    },
    toKefu() {
      window.location.href = localStorage.getItem("kefu")
    },
    getorderdetails(id, type) {
      getOderdetails({
        token: localStorage.getItem("token"),
        type,
        id
      }).then(res => {
        // console.log(res);
        this.loadingflag = false
        if (res.code == 200) {
          this.orderShow = res.data.order_show;
          this.types = res.data.order_show.type;
          this.order = res.data.order
          this.collectFlag = res.data.collect_flag
          // 订单状态：0、待付款 1、已付款待出餐 2、出餐中 3、出餐成功 4、确认收货（含部分退款）5、出餐失败退款 10 订单关闭
          this.orderInfo[0].content = this.orderShow.statusstr
          // this.order.status == 0 ? "待付款" : this.order.status == 1 ? "已付款待出餐" : this.order.status == 2 ? "出餐中" : this.order.status == 3 ? "出餐成功" : this.order.status == 4 ? "确认收货（含部分退款）" : this.order.status == 5 ? "出餐失败退款" : this.order.status == 10 ? "订单关闭" : ''
          this.orderInfo[1].content = this.order.storeName || this.order.shopName
          this.orderInfo[2].content = this.orderShow.storeAddress;
          // 取餐方式 0-堂食 1-打包 2-外送
          this.orderInfo[3].content = this.orderShow.packFlag == 0 ? "店内用餐" : this.orderShow.packFlag == 1 ? "打包" : this.orderShow.packFlag == 2 ? " " : ""
          this.orderInfo[4].content = this.orderShow.orderid
          if (this.order.paymentTime) {

          //  this.orderInfo[5].content = this.timestampToTime(this.order.createdtime)
         // } else {
            this.orderInfo[5].content = this.order.paymentTime;
           }
          this.orderInfo[6].content = this.orderShow.phone

        }
      })
    },
    getorderdetail(id, type) {
      getOderdetail({
        token: localStorage.getItem("token"),
        type,
        id
      }).then(res => {
        // console.log(res);
        this.loadingflag = false
        if (res.code == 200) {
          this.orderShow = res.data.order_show
          this.order = res.data.order
          this.collectFlag = res.data.collect_flag
          // 订单状态：0、待付款 1、已付款待出餐 2、出餐中 3、出餐成功 4、确认收货（含部分退款）5、出餐失败退款 10 订单关闭
          this.orderInfo[0].content = this.orderShow.statusstr
          // this.order.status == 0 ? "待付款" : this.order.status == 1 ? "已付款待出餐" : this.order.status == 2 ? "出餐中" : this.order.status == 3 ? "出餐成功" : this.order.status == 4 ? "确认收货（含部分退款）" : this.order.status == 5 ? "出餐失败退款" : this.order.status == 10 ? "订单关闭" : ''
          this.orderInfo[1].content = this.order.storeName || this.order.shopName
          this.orderInfo[2].content = this.order.storeAddress || this.order.address
          // 取餐方式 0-堂食 1-打包 2-外送
          this.orderInfo[3].content = this.orderShow.packFlag == 0 ? "店内用餐" : this.orderShow.packFlag == 1 ? "打包" : this.orderShow.packFlag == 2 ? "外送" : ""
          this.orderInfo[4].content = this.orderShow.orderid
          if (this.order.createdtime) {

            this.orderInfo[5].content = this.timestampToTime(this.order.createdtime)
          } else {
            this.orderInfo[5].content = this.order.createTime.split("T").join(" ")
          }
          this.orderInfo[6].content = this.orderShow.phone

        }
      })
    },
    getCateringdetail(id, type) {
      getCateringdetail({
        token: localStorage.getItem("token"),
        type,
        id
      }).then(res => {
        // console.log(res);
        this.loadingflag = false
        if (res.code == 200) {
          this.orderShow = res.data.order_show
          this.order = res.data.order
          this.collectFlag = res.data.collect_flag
          // 订单状态：0、待付款 1、已付款待出餐 2、出餐中 3、出餐成功 4、确认收货（含部分退款）5、出餐失败退款 10 订单关闭
          this.orderInfo[0].content = this.orderShow.statusstr
          // this.order.status == 0 ? "待付款" : this.order.status == 1 ? "已付款待出餐" : this.order.status == 2 ? "出餐中" : this.order.status == 3 ? "出餐成功" : this.order.status == 4 ? "确认收货（含部分退款）" : this.order.status == 5 ? "出餐失败退款" : this.order.status == 10 ? "订单关闭" : ''
          this.orderInfo[1].content = this.order.storeName || this.order.shopName
          this.orderInfo[2].content = this.order.storeAddress || this.order.address
          // 取餐方式 0-堂食 1-打包 2-外送
          this.orderInfo[3].content = this.orderShow.packFlag == 0 ? "店内用餐" : this.orderShow.packFlag == 1 ? "打包" : this.orderShow.packFlag == 2 ? "外送" : ""
          this.orderInfo[4].content = this.orderShow.orderid
          if (this.order.createdtime) {

            this.orderInfo[5].content = this.timestampToTime(this.order.createdtime)
          } else {
            this.orderInfo[5].content = this.order.createTime.split("T").join(" ")
          }
          this.orderInfo[6].content = this.orderShow.phone

        }
      })
    },
    changeCollect() {
      // this.isCollect = !this.isCollect
      addcollect({
        type: this.pf,
        storeCode: this.storeId
      }).then(res => {
        // console.log(res)
        this.getorderdetail(this.$route.query.id, this.$route.query.pf)
      })
    },
    timestampToTime(time) {
      // 时间戳为10位需*1000，时间戳为13位的话不需乘1000
      var date = new Date(time * 1000)
      let y = date.getFullYear()
      let MM = date.getMonth() + 1
      MM = MM < 10 ? ('0' + MM) : MM
      let d = date.getDate()
      d = d < 10 ? ('0' + d) : d
      let h = date.getHours()
      h = h < 10 ? ('0' + h) : h
      let m = date.getMinutes()
      m = m < 10 ? ('0' + m) : m
      let s = date.getSeconds()
      s = s < 10 ? ('0' + s) : s
      return y + '-' + MM + '-' + d + " " + h + ":" + m + ":" + s
    },
    copyText() {
      //   let text = this.orderInfo[4].content;
      //   clipboard.writeText(text);
      //   alert('已复制到剪贴板！');
    }
  },
  created() {
    this.pf = this.$route.query.pf
    this.storeId = this.$route.query.storeId
    this.type = this.$route.query.type

     if (this.$route.query.isNew == 1) {
      this.getNewOrderDetailMethod(this.$route.query.id, this.$route.query.pf)
    }


    if(this.type == 1){
      this.getCateringdetail(this.$route.query.id, this.$route.query.pf)
    }else if(this.type==2){
      this.getorderdetail(this.$route.query.id, this.$route.query.pf)
    }else if(this.type==3){
      this.getorderdetails(this.$route.query.id, this.$route.query.pf)
    }else if (this.type == 4) {

      this.getNewOrderDetailMethod(this.$route.query.id, this.$route.query.pf)
    }
  }
}
</script>
<style scoped lang="less">
.location {
  background-color: #F0F0F0;
  min-height: 100vh;
  box-sizing: border-box;
  padding: 12px;
  padding-bottom: 78px;
}

.topBack {
  background-color: white;
  border-radius: 8px;
  padding: 15px;

  .shopTop {
    display: flex;
    align-items: center;
    justify-content: space-between;

    .leftBox {
      display: flex;
      align-items: center;
      gap: 5px;

      .shopName {
        font-size: 15px;
        font-weight: bold;
      }

      .shopIcon {
        width: 20px;
        padding-top: 2px;
      }
    }

    .collectIcon {
      width: 16px;
      padding-top: 1px;
    }

    .collect {
      font-size: 14px;
    }
  }

  .shopCenter {
    display: flex;
    align-items: flex-start;
    gap: 10px;
    margin-top: 18px;

    .shopImg {
      width: 75px;
    }

    .shopInfo {
      width: calc(100% - 85px);
    }

    .shopTitle {
      //font-weight: bold;
    }

    .dishes {
      font-size: 10px;
      color: #8E8E8E;
      margin-top: 10px;
    }

    .dishes div {
      margin-top: 4px;
    }

    .priceBox {
      display: flex;
      align-items: center;
      justify-content: space-between;
      //font-weight: bold;
      font-size: 15px;
      margin-top: 15px;

      .price {
        font-size: 10px;
      }

      .price span {
        font-size: 18px;
      }
    }
  }

  .line {
    position: relative;
    border-top: 2px dotted #EEEEEE;
    width: 90%;
    margin: auto;
  }

  .full {
    text-align: end;
    padding: 20px 0px 0px;
    font-size: 14px;
    font-weight: bold;

    .fullMoney {
      font-size: 20px;
    }
  }

  .fullLeft {
    width: 20px;
    height: 20px;
    background-color: #F0F0F0;
    position: absolute;
    top: -10px;
    left: calc(-24px - 6%);
    border-radius: 50%;
  }

  .fullRight {
    position: absolute;
    top: -10px;
    right: calc(-24px - 6%);
    left: inherit;
  }
}

.orderCenter {
  background-color: white;
  border-radius: 8px;
  padding: 20px 15px 5px;
  margin-top: 10px;

  .oederInfoText {
    font-weight: bold;
    padding-bottom: 20px;
    border-bottom: 1px solid #F6F6F6;
  }

  .status {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 20px;
    padding: 17px 0px;
    border-bottom: 1px solid #F6F6F6;
    font-size: 15px;

    .statusText {
      color: #747474;
      white-space: nowrap;
    }

    .address {

    }

    .copy {
      width: 14px;
    }

    .copyBox {
      display: flex;
      align-items: center;
      gap: 5px;
    }
  }
}

.button {
  display: flex;
  align-items: center;
  gap: 10px;
  background-color: white;
  position: fixed;
  left: 0;
  bottom: 0;
  width: 100%;
  box-sizing: border-box;
  padding: 18px 15px;
  justify-content: flex-end;

  .cancel {
    color: #949393;
    border-radius: 30px;
    border: 1px solid #949393;
    text-align: center;
    width: 85px;
    height: 28px;
    line-height: 28px;
    font-size: 14px;
  }

  .toPay {
    color: white;
    background-color: #ED3036;
    border: 1px solid #ED3036;
  }

  .xing {
    background-color: #0E6941;
    border: 1px solid #0E6941;
  }
}

.deliveryCode {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding-bottom: 20px;
  gap: 15px;
}

.filmName {
  font-size: 14px;
  //font-weight: bold;
  margin-top: 3px;
  display: -webkit-box;
  -webkit-box-orient: vertical;
  overflow: hidden;
  -webkit-line-clamp: 2; /* 显示两行 */
}

.startTime {
  font-size: 12px;
  color: #818080;
}
//

.code-section,
.qrcode-section {
  display: flex;
  align-items: center;
  justify-content: space-between;
  width: 100%;
  gap: 15px;
}

.code-value {
  font-size: 16px;
  font-weight: bold;
  color: #333;
}

.code-item {
  margin-right: 5px;
}

.qrcode-wrapper {
  display: flex;
  margin: 10px auto;
  justify-content: center;
}

.qrcode-item {
  margin: 10px auto;
}
</style>
<script setup>
  import { ref, onMounted } from 'vue';
  import axios from 'axios';

  // 簡化後續呼叫 api 用的共同設定
  const API_URL = 'https://ec-course-api.hexschool.io/v2';
  const API_PATH = 'chris3';
  const axiosInstance = axios.create({
      baseURL: API_URL,
  });

  // 隨輸入輸入變化的使用者資料
  const formData = ref({
      username: '',
      password: '',
  });

  // 授權布林
  const isAuthorized = ref(false);
  // 產品列表
  const productList = ref([]);
  // 暫時的產品
  const tempProduct = ref(null);


  // 登入用 api
  const apiSignin = async () => {
      // return await axiosInstance.post('/admin/signin', formData.value); 
      try {
          const response = await axiosInstance.post('/admin/signin', formData.value);
          // 拿 token 和有效期限
          const { token, expired } = response.data;
          // 存到 cookie 裡面
          // 轉換有效期限的格式 (GMT格式的日期字串)
          document.cookie = `hexToken=${token}; path=/; expires=${new Date(expired).toUTCString()};`;
          // 把 token 設定到 axios header
          axiosInstance.defaults.headers.common.Authorization = token;
          // 拿到即將要渲染產品列表的資料
          await getProductList();
          // 通過授權
          isAuthorized.value = true;
      } catch (error) {
          alert(`1 登入失敗${error.response?.data?.message} \n`);
      }
  };

  // 取得產品列表 api
  const getProductList = async () => {
    try {
        const response = await axiosInstance.get(`/api/${API_PATH}/admin/products`);
        productList.value = response.data.products;
    } catch (error) {
        alert(`2 登入失敗${error.response?.data?.message}\n `);
    }
  };

  // 登入驗證 api
  // 去 cookie 檢查 token
  // token 對 => 顯示產品列表
  // token 錯或沒有 => 顯示登入失敗
  // token 是 hexToken= 開頭
  // 找到 hexToken= 開頭的陣列項，以'='左右切成新陣列
  // 回傳 第 2 項
  const checkLogin = async () => {
    const token = document.cookie
      .split('; ')
      .find((row) => row.startsWith('hexToken='))
      ?.split('=')[1];
    if(!token) return;

    // 找到 token ，幫 axios 裝上去
    axiosInstance.defaults.headers.common.Authorization = token;

    // 試著呼叫登入驗證 api
    try {
      await axiosInstance.post('/api/user/check')
      // 呼叫產品列表 api
      await getProductList();
      isAuthorized.value = true;
    } catch (error) {
      alert(`3 登入失敗${error.response?.data?.message}\n`);
    }
  };

  // 渲染元件之後checkLogin
  onMounted(() => {
    checkLogin();
  });

  const setTempProduct = (item) => {
    tempProduct.value = item;
  };
</script>

<template>
    <div v-if="isAuthorized" class="container">
      <div class="row py-3">
        <div class="col-md-6">
          <h2>產品列表</h2>
          <table class="table table-hover mt-4">
            <thead>
              <tr>
                <th width="150">產品名稱</th>
                <th width="120">
                  原價
                </th>
                <th width="120">
                  售價
                </th>
                <th width="150">
                  是否啟用
                </th>
                <th width="120">
                  查看細節
                </th>
              </tr>
            </thead>

            <!-- 要讓 <tr> 依照資料筆數重複呈現 -->
            <!-- 使用 v-for 達到迴圈的效果 -->
            <!-- v-bind 綁屬性(attribute) -->
            <!-- :key 參考唯一不變值 -->
            <!-- {{ }} 讓 ref() 參考的物件屬性值得已呈現-->
            <!-- v-if v-else 成對相鄰出現，依照判斷的物件屬性值決定哪個<span>要呈現 -->
            <!-- v-on:click 綁定一個要觸發的自訂 function 事件 -->
            <!-- 這個 function  SetTempProduct(item) 會改變 tempProduct 的 value-->
            <tbody>
              <tr v-for="item in productList" v-bind:key="item.id">
                <td width="150">{{ item.title }}</td>
                <td width="120">
                  {{ item.origin_price }}
                </td>
                <td width="120">
                  {{ item.price }}
                </td>
                <td width="150">
                  <span class="text-success" v-if="item.is_enabled">啟用</span>
                  <span v-else>未啟用</span>
                </td>
                <td width="120">
                  <button type="button" class="btn btn-primary"
                    v-on:click="setTempProduct(item)"
                    >查看細節</button>
                </td>
              </tr>
            </tbody>
          </table>
          <p>目前有 <span>{{ productList.length }}</span> 項產品</p>
        </div>


        <!-- 呈現 <img> 重點是 src 屬性要指定到對應的 url -->
        <!-- 綁定屬性，想到 v-bind -->
        <!-- 物件屬性值是複數的 url 陣列，想要每張圖都顯示-->
        <!-- 也是使用 v-for 搭配對應的物件屬性來呈現 -->
        
        <div class="col-md-6">
          <h2>單一產品細節</h2>
          <template v-if="tempProduct">
            <div class="card mb-3">
              <img v-bind:src="tempProduct.imageUrl" 
                   class="card-img-top primary-image" 
                   alt="主圖">
              <div class="card-body">
                <h5 class="card-title">
                  {{ tempProduct.title }}
                  <span class="badge bg-primary ms-2">{{ tempProduct.category }}</span>
                </h5>
                <p class="card-text">商品描述：{{ tempProduct.description }}</p>
                <p class="card-text">商品內容：{{ tempProduct.content }}</p>
                <div class="d-flex">
                  <p class="card-text me-2">{{ tempProduct.price }}</p>
                  <p class="card-text text-secondary"><del>{{ tempProduct.origin_price }}</del></p>
                  元 / {{ tempProduct.unit }}
                </div>
              </div>
            </div>
            <!-- 補上控制圖片顯示尺寸的 bootstrap class -->
            <template v-for="imgUrl in tempProduct.imagesUrl" :key="imgUrl">
              <img v-bind:src="imgUrl" alt="商品系列圖" 
              class="images m-2 col-10 col-sm-6 col-md-4 col-lg-3">
            </template>
          </template>
          <p class="text-secondary" v-if="!tempProduct">請選擇一個商品查看</p>
        </div>
        </div>
    </div>
    <div v-else class="container d-flex flex-column justify-content-center align-items-center min-vh-100">
      <div class="row justify-content-center w-100">
        <div class="col-10 col-sm-6 col-md-4 col-lg-3">
          <h1 class="h3 mb-3 font-weight-normal text-center">
            請先登入
          </h1>
          <form @submit.prevent="apiSignin"
                id="form"
                class="form-signin">
          <div class="form-floating mb-3">
            <input v-model="formData.username"
                   type="email"
                   class="form-control"
                   id="username"
                   placeholder="name@example.com"
                   required
                   autofocus/>
            <label for="username">Email address</label>
         </div>
         <div class="form-floating">
            <input v-model="formData.password"
                   type="password"
                   class="form-control"
                   id="password"
                   placeholder="Password"
                   required/>
            <label for="password">Password</label>
        </div>
        <button class="btn btn-lg btn-primary w-100 mt-3" type="submit">
          登入
        </button>
      </form>
    </div>
  </div>
  <p class="mt-5 mb-3 text-muted">
    &copy; 2021~∞ - 六角學院
  </p>
</div>

</template>
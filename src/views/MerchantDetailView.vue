<script setup lang="ts">
import { computed, ref } from 'vue';
import { useRoute, useRouter } from 'vue-router';
import { ElMessage } from 'element-plus';
import { ArrowLeft, Location, Phone, Star } from '@element-plus/icons-vue';
import { getMerchant } from '@/api/merchant';
import { addFavorite } from '@/api/user';
import { errText } from '@/api/http';
import { useAuthStore } from '@/stores/auth';
import { useAsyncData } from '@/lib/useAsyncData';
import { formatDate, formatDateTime } from '@/lib/format';
import CoverImage from '@/components/CoverImage.vue';
import StatusTag from '@/components/StatusTag.vue';

const route = useRoute();
const router = useRouter();
const auth = useAuthStore();

const merchantId = computed(() => Number(route.params.id));
const { data: merchant, loading, error, reload } = useAsyncData(
  () => getMerchant(merchantId.value),
  [merchantId],
);

const favoriteBusy = ref(false);
const favorited = ref(false);

async function favoriteShop() {
  if (!merchant.value) return;
  if (!auth.user) {
    ElMessage.info('登录后才能收藏店铺');
    router.push({ name: 'login', query: { redirect: route.fullPath } });
    return;
  }
  if (favorited.value) return;
  favoriteBusy.value = true;
  try {
    await addFavorite({ targetId: merchant.value.id, targetType: 2 });
    favorited.value = true;
    ElMessage.success('已收藏店铺');
  } catch (err) {
    ElMessage.error(errText(err));
  } finally {
    favoriteBusy.value = false;
  }
}

function goArea() {
  if (!merchant.value?.campusArea) {
    router.push('/');
    return;
  }
  router.push({ name: 'home', query: { area: merchant.value.campusArea } });
}
</script>

<template>
  <div class="page">
    <button type="button" class="back-link" @click="router.push('/merchants')">
      <el-icon><ArrowLeft /></el-icon>
      校园店铺
    </button>

    <div v-if="loading" class="card loading-block">
      <span class="spinner" />
      正在加载店铺…
    </div>

    <div v-else-if="error" class="card empty-card">
      <el-empty :description="errText(error)">
        <el-button type="primary" @click="reload">重新加载</el-button>
      </el-empty>
    </div>

    <div v-else-if="!merchant" class="card empty-card">
      <el-empty description="店铺不存在，可能还没通过审核或已经停业">
        <el-button type="primary" @click="router.push('/merchants')">回店铺列表</el-button>
      </el-empty>
    </div>

    <template v-else>
      <section class="card card--pad shop-profile">
        <div class="shop-profile__logo">
          <CoverImage :src="merchant.logoUrl" :alt="merchant.shopName" :seed="merchant.id" />
        </div>
        <div class="shop-profile__main">
          <h1>{{ merchant.shopName }}</h1>
          <p>
            <el-icon><Location /></el-icon>
            {{ merchant.campusArea || '校园内' }}
            <template v-if="merchant.address"> · {{ merchant.address }}</template>
          </p>
          <div class="shop-profile__tags">
            <StatusTag kind="shop" :value="merchant.status" />
            <StatusTag kind="audit" :value="merchant.auditStatus" />
            <el-tag v-if="merchant.campusArea" type="warning" effect="plain" round size="small">
              {{ merchant.campusArea }}
            </el-tag>
          </div>
        </div>
        <el-button type="primary" :icon="Star" :loading="favoriteBusy" @click="favoriteShop">
          {{ favorited ? '已收藏' : '收藏店铺' }}
        </el-button>
        <el-button type="primary" plain @click="goArea">看看这一带的美食</el-button>
      </section>

      <section class="card card--pad" style="margin-top: 18px">
        <el-descriptions :column="2" border>
          <el-descriptions-item label="店铺介绍" :span="2">
            {{ merchant.description || '这家店还没有写介绍。' }}
          </el-descriptions-item>
          <el-descriptions-item label="所在区域">
            {{ merchant.campusArea || '—' }}
          </el-descriptions-item>
          <el-descriptions-item label="详细地址">{{ merchant.address || '—' }}</el-descriptions-item>
          <el-descriptions-item label="联系电话">
            <a v-if="merchant.contactPhone" :href="`tel:${merchant.contactPhone}`" class="text-link">
              <el-icon><Phone /></el-icon>
              {{ merchant.contactPhone }}
            </a>
            <span v-else>—</span>
          </el-descriptions-item>
          <el-descriptions-item label="入驻时间">
            {{ merchant.settledAt ? formatDate(merchant.settledAt) : '—' }}
          </el-descriptions-item>
          <el-descriptions-item label="审核时间">
            {{ merchant.auditedAt ? formatDateTime(merchant.auditedAt) : '—' }}
          </el-descriptions-item>
          <el-descriptions-item label="更新时间">
            {{ merchant.updatedAt ? formatDateTime(merchant.updatedAt) : '—' }}
          </el-descriptions-item>
        </el-descriptions>
      </section>

      <el-alert
        type="info"
        :closable="false"
        show-icon
        title="店铺菜品列表接口暂未开放"
        description="可以按店铺所在区域去首页筛选这一带的美食；菜品详情可从首页或搜索结果进入。"
        style="margin-top: 18px"
      />
    </template>
  </div>
</template>

<style scoped>
.shop-profile__main p {
  display: flex;
  align-items: center;
  gap: 4px;
}
</style>

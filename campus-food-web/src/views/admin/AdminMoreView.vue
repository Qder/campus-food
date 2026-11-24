<script setup lang="ts">
import { TopRight } from '@element-plus/icons-vue';
import PageHeader from '@/components/PageHeader.vue';

const features = [
  {
    emoji: '🧾',
    title: '内容审核',
    desc: '审核评价、回复、动态和商家信息，处理违规内容。',
    api: 'GET /admin/contents',
  },
  {
    emoji: '📣',
    title: '公告管理',
    desc: '发布平台公告和活动推荐，用户端同步展示。',
    api: 'GET/POST /admin/notices',
  },
  {
    emoji: '📊',
    title: '数据统计与导出',
    desc: '用户数、订单量、交易额等报表，以及 CSV 导出。',
    api: 'GET /admin/stats/overview',
  },
  {
    emoji: '🚫',
    title: '用户封禁 / 恢复',
    desc: '对恶意评价、发布不良信息的账号进行封禁或恢复。',
    api: 'PUT /admin/users/{id}/status',
  },
  {
    emoji: '💬',
    title: '商家回复评价',
    desc: '商家查看菜品评价并回复，维护店铺形象。',
    api: 'POST /merchant/foods/{id}/reviews/{reviewId}/reply',
  },
  {
    emoji: '🎫',
    title: '营销活动',
    desc: '折扣、满减、团购活动的创建与下线，查看活动效果。',
    api: 'POST /merchant/campaigns',
  },
  {
    emoji: '👥',
    title: '群聊',
    desc: '在现有会话上扩展 sessionType=2，不做群主转让那一套。',
    api: 'POST /social/sessions',
  },
  {
    emoji: '🖼️',
    title: '首页轮播',
    desc: '首页 banner 图与跳转配置。',
    api: 'GET /food/banners',
  },
  {
    emoji: '📤',
    title: '图片上传',
    desc: '头像、评价、菜品、执照等图片统一上传，返回 URL。',
    api: 'POST /user/upload',
  },
  {
    emoji: '🔐',
    title: '验证码 / 第三方登录',
    desc: '手机号、邮箱验证码，微信 / QQ 授权登录。',
    api: 'POST /auth/code',
  },
  {
    emoji: '🤖',
    title: 'AI 视觉识别',
    desc: '分析用户上传的菜品图片，识别菜品并推荐相似美食（课设可选项）。',
    api: '可选',
  },
];

const techPoints = [
  { title: '网关', desc: '前端只请求 8080 网关，Vite 代理 /api' },
  { title: '注册中心', desc: 'Eureka 控制台，答辩时展示服务注册' },
  { title: '推荐', desc: '协同过滤 + MLP，无行为时回退口味规则或热门' },
  { title: '缓存', desc: 'Redis 缓存热门美食、搜索结果、浏览历史' },
  { title: '存储', desc: '业务数据 MongoDB，聊天记录独立存储' },
  { title: '容错', desc: 'Feign + Hystrix 熔断，fallback 保底' },
];
</script>

<template>
  <div class="page">
    <PageHeader
      eyebrow="ADMIN"
      title="待接入功能"
      description="以下接口在接口文档里标注「还没做」，前端先做占位，不发起真实请求。"
    />

    <div class="more-grid">
      <article v-for="feature in features" :key="feature.title" class="more-card card card--pad">
        <div class="more-card__icon" aria-hidden="true">{{ feature.emoji }}</div>
        <h3>{{ feature.title }}</h3>
        <p>{{ feature.desc }}</p>
        <div class="more-card__foot">
          <el-tag type="info" effect="light" round size="small">还没做</el-tag>
          <span class="more-card__api">{{ feature.api }}</span>
        </div>
      </article>
    </div>

    <section class="card card--pad tech-card">
      <h3>技术点速查</h3>
      <p>
        系统监控答辩看 Eureka
        <a class="text-link" href="http://localhost:8761" target="_blank" rel="noreferrer">
          http://localhost:8761 <el-icon :size="11"><TopRight /></el-icon>
        </a>
        ，不需要单独的监控业务接口。
      </p>
      <ul class="tech-list">
        <li v-for="point in techPoints" :key="point.title">
          <strong>{{ point.title }}</strong> · {{ point.desc }}
        </li>
      </ul>
    </section>
  </div>
</template>

<template>
  <div class="home-container">
    <!-- Приветствие -->
    <header class="hero">
      <h1 class="fade-in">Добро пожаловать в civoshnik, {{ userName }} 🎬</h1>
      <p class="fade-in-delay">Учись видеомонтажу и создавай шедевры</p>
      <el-button type="primary" size="large" class="cta-btn bounce" @click="$router.push('/courses')">
        🚀 Начать обучение
      </el-button>
    </header>

    <!-- Рекомендуемые курсы -->
    <section class="courses">
      <h2 align="center" style="margin-bottom: 30px;">🔥 Популярные курсы</h2>
      <div class="course-grid">
        <el-card v-for="course in courses" :key="course.id" class="course-card zoom-on-hover">
          <img :src="course.thumbnail" class="thumb" />
          <h3>{{ course.title }}</h3>
          <p>{{ course.description }}</p>
          <el-button type="success" @click="$router.push('/courses/' + course.id)">Подробнее</el-button>
        </el-card>
      </div>
    </section>

    <!-- Советы -->
    <section class="tips">
      <div class="text-center">
      <h2>🎥 Советы по монтажу</h2>
      <ul>
        <li class="slide-in">✂️ Используй быстрые склейки для динамики</li>
        <li class="slide-in">🎶 Музыка задаёт настроение — подбирай тщательно</li>
        <li class="slide-in">💡 Цветокоррекция делает видео профессиональным</li>
      </ul>
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
import { onMounted, ref } from 'vue'
import authService from '../../services/authService'

onMounted(async () => {
  const userId = localStorage.getItem('userId');
  console.log(userId);
  if (userId) {
    const user = await authService.getUser(userId);
    console.log('Пользователь:', user);
    userName.value = user.firstName;
  }

})

const courses = ref([
  { id: 1, title: 'Основы Premiere Pro', description: 'Монтаж для начинающих', thumbnail: '/img/premiere.jpg' },
  { id: 2, title: 'After Effects Motion', description: 'Анимация и эффекты', thumbnail: '/img/aftereffects.jpg' },
  { id: 3, title: 'Цветокоррекция DaVinci', description: 'Прокачай цвет и стиль', thumbnail: '/img/davinci.jpg' }
])

const userName = ref("");
</script>

<style scoped>
.home-container {
  background: linear-gradient(135deg, #1f1c2c, #928dab);
  min-height: 100vh;
  color: #fff;
  padding: 40px;
  animation: fadeIn 1s ease;
  width: 100vw;
}

.tips {
  display: flex;
  justify-content: center;   /* горизонтально */
  align-items: center;       /* вертикально */
  flex-direction: column;    /* чтобы заголовок и список шли столбиком */
  text-align: center;        /* текст по центру */
  margin: 40px 0;
}
.tips h2 {
  margin-bottom: 20px;
}
.tips ul {
  list-style: none;
  padding: 0;
}
.tips li {
  margin: 10px 0;
}

.hero {
  text-align: center;
  margin-bottom: 60px;
}
.cta-btn {
  margin-top: 20px;
}

/* Курсы */
.course-grid {
  display: flex;
  gap: 20px;
  flex-wrap: wrap;
  justify-content: center;
}
.course-card {
  width: 280px;
  background: rgba(255,255,255,0.1);
  border-radius: 15px;
  overflow: hidden;
  transition: transform 0.3s ease;
}
.course-card .thumb {
  width: 100%;
  height: 160px;
  object-fit: cover;
  border-bottom: 2px solid rgba(255,255,255,0.2);
}
.zoom-on-hover:hover {
  transform: scale(1.05);
}

/* Советы */
.tips ul {
  list-style: none;
  padding: 0;
}
.tips li {
  margin: 15px 0;
  font-size: 18px;
  opacity: 0;
  animation: slideIn 0.8s forwards;
}
.tips li:nth-child(1) { animation-delay: 0.2s; }
.tips li:nth-child(2) { animation-delay: 0.4s; }
.tips li:nth-child(3) { animation-delay: 0.6s; }

/* Анимации */
@keyframes fadeIn { from {opacity:0;} to {opacity:1;} }
@keyframes slideIn { from {transform:translateX(-50px); opacity:0;} to {transform:translateX(0); opacity:1;} }
@keyframes bounce { 0%,100%{transform:translateY(0);} 50%{transform:translateY(-5px);} }

.bounce { animation: bounce 2s infinite; }
.fade-in { animation: fadeIn 1s ease forwards; }
.fade-in-delay { animation: fadeIn 1.5s ease forwards; }
</style>

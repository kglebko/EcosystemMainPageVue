<script setup lang="ts">
import { computed, onMounted, onUnmounted, ref } from 'vue'

interface NewsItem {
  id: number
  title: string
  date: string
  image?: string | null
  link?: string | null
}

interface EventItem {
  id: number
  title: string
  date: string
  link?: string | null
}

const now = ref(new Date())

const timeString = computed(() => {
  const hours = now.value.getHours().toString().padStart(2, '0')
  const minutes = now.value.getMinutes().toString().padStart(2, '0')
  return `${hours}:${minutes}`
})

const dateString = computed(() => {
  const days = ['Воскресенье','Понедельник','Вторник','Среда','Четверг','Пятница','Суббота']
  const months = [
    'января','февраля','марта','апреля','мая','июня',
    'июля','августа','сентября','октября','ноября','декабря',
  ]

  const dayOfWeek = days[now.value.getDay()] ?? ''
  const day = now.value.getDate()
  const month = months[now.value.getMonth()] ?? ''

  return `${dayOfWeek}, ${day} ${month}`
})

const NEWS_PLACEHOLDER = '/design/custommg/images/polls.png'

const newsItems = ref<NewsItem[]>([
  { id: 1, title: 'Добро пожаловать в экосистему ГК', date: '01.03.2025', image: null, link: '/news' },
  { id: 2, title: 'Запуск нового благотворительного проекта «ПАДТРЫМКА»', date: '15.02.2025', image: null, link: '/news' },
  { id: 3, title: 'Тестовый опрос', date: '01.02.2025', image: null, link: '/news' },
  { id: 4, title: 'Тестовый опрос', date: '15.01.2025', image: null, link: '/news' },
  { id: 5, title: 'Чемпионат по футболу «MOSTRACHAMP» — регистрация открыта', date: '01.01.2025', image: null, link: '/news' },
])

const displayedNews = computed(() => newsItems.value.slice(0, 5))

function splitEventDate(str: string) {
  if (!str) return { day: '', month: '' }

  const m = str.match(/^(\d{1,2})\s+([А-Яа-яЁё]+)/)
  if (m) {
    return { day: m[1] ?? '', month: m[2] ?? '' }
  }

  const m2 = str.match(/^(\d{1,2})\.(\d{1,2})\.(\d{2,4})/)
  if (m2) {
    const monthsMap: Record<number, string> = {
      1:'января',2:'февраля',3:'марта',4:'апреля',5:'мая',6:'июня',
      7:'июля',8:'августа',9:'сентября',10:'октября',11:'ноября',12:'декабря',
    }

    const num = parseInt(m2[2] ?? '0', 10)
    return { day: m2[1] ?? '', month: monthsMap[num] ?? '' }
  }

  return { day: '', month: str }
}

const eventItems = ref<EventItem[]>([
  { id: 1, title: 'Командная встреча руководителей подразделений', date: '10 марта', link: '/calendar' },
  { id: 2, title: 'Обучающий вебинар по экосистеме ГК', date: '15 марта', link: '/calendar' },
  { id: 3, title: 'Корпоративное мероприятие для сотрудников', date: '20 марта', link: '/calendar' },
])

const displayedEvents = computed(() => eventItems.value.slice(0, 5))

function isToday(dateStr: string): boolean {
  if (!dateStr) return false

  const today = new Date()
  const todayDay = today.getDate()
  const todayMonth = today.getMonth()

  const m1 = dateStr.match(/^(\d{1,2})\s+([А-Яа-яЁё]+)/)
  if (m1) {
    const day = parseInt(m1[1] ?? '0', 10)

    const monthsMap: Record<string, number> = {
      января:0, февраля:1, марта:2, апреля:3, мая:4, июня:5,
      июля:6, августа:7, сентября:8, октября:9, ноября:10, декабря:11,
    }

    const month = monthsMap[m1[2] ?? ''] ?? -1
    return day === todayDay && month === todayMonth
  }

  const m2 = dateStr.match(/^(\d{1,2})\.(\d{1,2})\.(\d{2,4})/)
  if (m2) {
    const day = parseInt(m2[1] ?? '0', 10)
    const month = parseInt(m2[2] ?? '0', 10) - 1
    return day === todayDay && month === todayMonth
  }

  return false
}

const todayEventsCount = computed(
  () => eventItems.value.filter((e) => isToday(e.date)).length,
)

const notificationNewTasks = ref(0)
const notificationNewDocuments = ref(0)
const notificationUnreadOutlook = ref(0)
const notificationUnreadMessages = ref(0)

let timer: number | null = null

onMounted(() => {
  timer = window.setInterval(() => {
    now.value = new Date()
  }, 10000)
})

onUnmounted(() => {
  if (timer !== null) {
    window.clearInterval(timer)
  }
})
</script>

<template>
  <main class="ecosystem-main-page">

    <div class="content-container">

        <div class="page-grid">
    
          <div class="banner-main-block" />
    
          <div class="right-column">
    
            <div class="date-time-block">
              <div class="time">
                {{ timeString }}
              </div>
    
              <div class="text-tx date">
                {{ dateString }}
              </div>
    
              <a
                id="calendar-link"
                class="calendar-link"
                href="/vchat/event">
                Перейти в мой календарь →
              </a>
            </div>
    
            <div class="outlook-block">
                <img class="outlook-logo" src="/design/custommg/images/outlook-logo.svg" alt="Outlook" />
                <a href="#">Быстрый доступ →</a>
            </div>
    
          </div>
    
          <div class="sky-block notification-block">
    
            <div class="notification-header">
              <div class="notification-icon" />
              <div class="notification-text">
                Уведомления
              </div>
            </div>
    
            <div class="notification-list">
    
              <div class="notification-item">
                <span class="dot red" />
                {{ notificationUnreadMessages }} новых сообщений WorkSpace
              </div>
    
              <div class="notification-item">
                <span class="dot blue" />
                {{ notificationUnreadOutlook }} непрочитанных писем Outlook
              </div>
    
              <div class="notification-item">
                <span class="dot green" />
                {{ notificationNewTasks }} новых задач
              </div>
    
              <div class="notification-item">
                <span class="dot dark" />
                {{ todayEventsCount }} мероприятия на сегодня
              </div>
    
              <div class="notification-item">
                <span class="dot orange" />
                <a href="/newpersons">Новые сотрудники месяца</a>
              </div>
    
              <div class="notification-item">
                <span class="dot yellow" />
                Новые документы
              </div>
    
            </div>
    
            <button class="notification-button-all">
              Все уведомления
            </button>
    
          </div>
        </div>
    
        <div class="services-block">
            <div class="service-card">
                <div class="service-header">
                    <div class="service-icon project-task-icon" />
                    <div class="service-text">Проекты и задачи</div>
                </div>
                <a class="service-link" href="/projects">Все проекты →</a>
            </div>
    
            <div class="service-card">
                <div class="service-header">
                    <div class="service-icon help-desk-icon" />
                    <div class="service-text">HelpDesk</div>
                </div>
                <a class="service-link" href="/helpdesk">HelpDesk →</a>
            </div>
    
            <div class="service-card">
                <div class="service-header">
                    <div class="service-icon work-space-icon" />
                    <div class="service-text">WorkSpace</div>
                </div>
                <a class="service-link" href="/vchat/">WorkSpace →</a>
            </div>
        </div>

        <div class="content-blocks">
            <div class="block news-block">
                <div class="block-header">
                <div class="block-icon news-icon"></div>
                <div class="block-title">Новости</div>
                <a class="block-link" href="/news">Все новости →</a>
                </div>

                <div class="block-cards">
                    <div v-for="item in displayedNews" :key="item.id" class="card news-card">
                        <img class="card-image" :src="item.image || NEWS_PLACEHOLDER" alt="" />

                        <div class="card-divider"></div>

                        <div class="card-content">
                            <div class="card-title">{{ item.title }}</div>
                            <div class="card-date">{{ item.date }}</div>
                        </div>

                        <a v-if="item.link" class="card-button" :href="item.link">Подробнее</a>
                    </div>
                </div>
            </div>

            <div class="block event-block">
                <div class="block-header">
                <div class="block-icon event-icon">
                    <img src="/design/custommg/images/event-icon.svg" alt="">
                </div>
                <div class="block-title">События</div>
                <a class="block-link" href="/calendar">Все события →</a>
                </div>

                <div class="block-cards">
                <div v-for="event in displayedEvents" :key="event.id" class="card event-card">
                    <div class="event-date">
                    <div class="event-day">{{ splitEventDate(event.date).day }}</div>
                    <div class="event-month">{{ splitEventDate(event.date).month }}</div>
                    </div>

                    <div class="card-divider"></div>

                    <div class="event-info">
                    <div class="card-title">{{ event.title }}</div>
                    <a v-if="event.link" class="card-button">Участвовать</a>
                    </div>
                </div>
                </div>
            </div>
        </div>

        <div class="blocks-wrapper">

          <div class="vacancies-block">
            <div class="vacancies-img"></div>

            <div class="block-name">
              <div class="vacancies-icon"></div>
              <div class="vacancies-text">Вакансии ГК</div>
            </div>

            <a class="vacancies-link" href="/vacancys">Перейти →</a>
          </div>

          <div class="culture-block">
            <div class="culture-img"></div>

            <div class="block-name">
              <div class="corporate-culture-icon"></div>
              <div class="culture-text">Корпоративная культура</div>
            </div>

            <a class="culture-link" href="/corporate-culture">Перейти →</a>
          </div>

          <div class="pedm-block">
            <div class="pedm-img"></div>

            <div class="block-name">
              <div class="pedm-icon"></div>
              <div class="pedm-text">КЭДО</div>
            </div>

            <a class="pedm-link" href="/kedo">Перейти →</a>
          </div>

        </div>

        <div class="banner">
          <img src="/design/custommg/images/banner.png" alt="">
        </div>

        <div class="projects-wrapper">

          <div class="project-block">
            <div class="project-logo" style="background-image: url('/design/custommg/images/charity-icon.svg');"></div>
            <div class="project-text">Благотворительный проект «ПАДТРЫМКА»</div>
            <a href="/" class="project-link blue-link">Перейти →</a>
          </div>

          <div class="project-block">
            <div class="project-logo" style="background-image: url('/design/custommg/images/ecosystem-logo.svg');"></div>
            <div class="project-text">Проект <br> «ЭКОСИСТЕМА ГК»</div>
            <a href="/" class="project-link blue-link">Перейти →</a>
          </div>

          <div class="project-block">
            <div class="project-logo" style="background-image: url('/design/custommg/images/mostrachamp.svg');"></div>
            <div class="project-text">Чемпионат по футболу <br> «MOSTRACHAMP»</div>
            <a href="/" class="project-link blue-link">Перейти →</a>
          </div>

        </div>

    </div>

  </main>
</template>

<style scoped>

.ecosystem-main-page {
  padding: 20px;
  font-family: 'Inter', sans-serif;
  display: flex;
  line-height: 1.2;
  justify-content: center;
}

.content-container {
  width: 100%;
  max-width: 1200px;
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.text-tx{
  font-style: normal;
  font-weight: 600;
  font-size: 12px;
  line-height: 15px;
  color: white
}

a{
  color: white;
  text-decoration: none;
  font-size: 12px;
  font-style: normal;
  font-weight: 600;
}

.page-grid {
  display: grid;
  grid-template-columns: 2fr 1fr 1fr;
  gap: 20px;
}

.banner-main-block {
  background-image: url('/design/custommg/images/welcome-to-gk.png');
  background-size: cover;
  background-position: center;
  border-radius: 10px;
  aspect-ratio: 16 / 9;
}

.right-column {
  display: flex;
  flex-direction: column;
  gap: 20px;
  min-height: 360px;
}

.date-time-block {
  background: linear-gradient(0, #000f49, #045ec0);
  border-radius: 10px;
  padding: 20px;
  min-height: 170px;

  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 8px;
}

.time {
  font-family: 'Inter', sans-serif; 
  font-size: 40px;
  font-weight: 600;
  color: white;  
}

.date {
  font-size: 14px;
}

.calendar-link{
  margin-top: 12px;
}

.outlook-block {
  background: linear-gradient(0, #000f49, #045ec0);
  border-radius: 10px;
  min-height: 170px;
  padding: 20px;

  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 16px;
}

.outlook-logo {
  width: 100%;
  max-width: 168px;
  height: auto;
}

.sky-block{
  border-radius: 10px;
  padding: 20px;

  border: 2px solid transparent;

  background:
    linear-gradient(#e2ebff, #e2ebff) padding-box,
    linear-gradient(90deg, #f26522 0%, #ffde17 50%, #f26522 100%) border-box;
}

.notification-block {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.notification-header {
  display: flex;
  align-items: center;
  gap: 10px;
}

.notification-text {
  font-size: 20px;
  font-weight: 600;
  color: #03327d;
}

.notification-icon {
  width: 14px;
  height: 19px;
  background-image: url('/design/custommg/images/notification-icon.svg');
}

.notification-list {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.notification-item {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 13px;
  font-weight: 600;
  color: #03327d;
}

.notification-item a{
  color: inherit;
  font-size: 13px;
}

.dot {
  width: 6px;
  height: 6px;
  border-radius: 50%;
}

.red { background:#ff534d; }
.blue { background:#4d85ff; }
.green { background:#6bff4d; }
.dark { background:#0036ab; }
.orange { background:#e46300; }
.yellow { background:#ffd64d; }

.notification-button-all {
  margin: auto 10% 0;
  background: linear-gradient(90deg, #ffa320 0%, #e26900 100%);
  border: none;
  font-size: 12px;
  color: white;
  font-weight: 600;
  padding: 10px;
  border-radius: 10px;
  cursor: pointer;
}

.services-block {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
  justify-content: center;
}

.service-card {
  flex: 1 1 calc(33.333% - 13.33px);
  max-width: calc(33.333% - 13.33px);
  min-height: 160px;
  background: linear-gradient(0, #000f49, #045ec0);
  border-radius: 10px;
  padding: 20px;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  gap: 16px;
  box-sizing: border-box;
}

.service-header {
  display: flex;
  align-items: center;
  gap: 12px;
}

.service-icon {
  width: 28px;
  height: 28px;
  background-repeat: no-repeat;
  background-size: contain;
  background-position: center;
}

.project-task-icon {
  background-image: url('/design/custommg/images/project-task-icon.svg');
}

.help-desk-icon {
  background-image: url('/design/custommg/images/help-desk-icon.svg');
}

.work-space-icon {
  background-image: url('/design/custommg/images/work-space-icon.svg');
}

.service-text {
  font-style: normal;
  font-weight: 600;
  font-size: 22px;
  color: #ffffff;
  text-align: center;
}

.service-link {
  font-style: normal;
  font-weight: 600;
  font-size: 12px;
  color: #ffffff;
  text-decoration: none;
}

.content-blocks {
  display: flex;
  gap: 20px;
  flex-wrap: wrap;
  justify-content: center;
}

.block {
  flex: 1 1 calc((100% - 20px)/2);
  max-width: calc((100% - 20px)/2);
  display: flex;
  flex-direction: column;
  gap: 16px;
  padding: 20px;
  border-radius: 10px;
  background:
    linear-gradient(#e2ebff, #e2ebff) padding-box,
    linear-gradient(90deg, #f26522 0%, #ffde17 50%, #f26522 100%) border-box;
  border: 2px solid transparent;
}

.block-header {
  display: flex;
  align-items: center;
  justify-content: flex-start;
  gap: 12px;
}

.block-icon {
  width: 28px;
  height: 28px;
}

.news-icon {
  background-image: url('/design/custommg/images/news-icon.svg');
  background-size: contain;
  background-position: center;
  background-repeat: no-repeat;
}

.block-title {
  font-size: 22px;
  font-weight: 600;
  color: #03327d;
}

.block-link {
  margin-left: auto;
  font-size: 12px;
  font-weight: 600;
  color: #03327d;
  text-decoration: none;
}

.block-cards {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.card {
  display: flex;
  align-items: stretch;
  border-radius: 10px;
  background: #ffffff;
  padding: 12px;
  transition: all 0.3s ease;
  min-height: 92px;
}

.card:hover {
  background: linear-gradient(90deg, #ffa320 0%, #e26900 100%);
}

.card:hover .card-title,
.card:hover .card-date,
.card:hover .event-day,
.card:hover .event-month {
  color: white;
}

.card-divider {
  width: 1px;
  align-self: stretch;
  background: linear-gradient(180deg, #f26522 0%, #ffde17 50%, #f26522 100%);
  margin: 0 12px;
}

.news-card .card-image {
  width: 87px;
  height: 68px;
  border-radius: 10px;
  object-fit: cover;
}

.card-content {
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  flex: 1;
}

.card-title {
  font-weight: 600;
  font-size: 14px;
  color: #03327d;
  line-height: 1.3;
}

.card-date {
  font-weight: 400;
  font-size: 12px;
  color: rgba(3, 50, 125, 0.6);
}

.card-button {
  margin-left: auto;
  padding: 12px 24px;
  border-radius: 10px;
  background: linear-gradient(90deg, #ffa320 0%, #e26900 100%);
  color: #fff;
  font-weight: 600;
  font-size: 12px;
  text-decoration: none;
  display: flex;
  align-self: center;
  justify-content: center;
}

.card:hover .card-button {
  background: white;
  color: #03327d;
}

.card:hover .card-divider {
  background: linear-gradient(180deg, white 0%, #ffde17 50%, white 100%);
}

.event-card {
  display: flex;
  align-items: center;
}

.event-date {
  display: flex;
  flex-direction: column;
  align-items: center;
  width: 54px;
}

.event-day {
  font-size: 28px;
  font-weight: 600;
  color: #03327d;
}

.event-month {
  font-size: 12px;
  font-weight: 600;
  color: #03327d;
}

.event-info {
  flex: 1;
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 14px;
}

.blocks-wrapper{
  width:100%;
  display:flex;
  gap:20px;
}

.vacancies-block,
.culture-block,
.pedm-block{
  flex:1;
  min-height:220px;

  position:relative;
  border-radius:10px;
  overflow:hidden;

  display:flex;
  flex-direction:column;
  justify-content:center;
  align-items:center;
}

.vacancies-img,
.culture-img,
.pedm-img{
  position:absolute;
  inset:0;
  background-size:cover;
  background-position:center;
}

.vacancies-img{
  background-image:url('/design/custommg/images/vacancies-pedm.svg');
}

.culture-img{
  background-image:url('/design/custommg/images/corporate-culture.svg');
}

.pedm-img{
  background-image:url('/design/custommg/images/vacancies-pedm.svg');
}

.vacancies-img::after,
.pedm-img::after{
  content:"";
  position:absolute;
  inset:0;
  background:linear-gradient(0deg,#045ec0 0%,#000f49 100%);
  opacity:.6;
}

.culture-img::after{
  content:"";
  position:absolute;
  inset:0;
  background:linear-gradient(0deg,#FFA320 0%,#E26900 100%);
  opacity:.6;
}

.block-name{
  position:relative;
  z-index:2;

  display:flex;
  align-items:center;
  gap:12px;

  margin-bottom:12px;
}

.vacancies-icon,
.corporate-culture-icon,
.pedm-icon{
  width:28px;
  height:28px;
  background-size:contain;
  background-repeat:no-repeat;
}

.vacancies-icon{
  background-image:url('/design/custommg/images/vacancys-icon.svg');
}

.corporate-culture-icon{
  background-image:url('/design/custommg/images/corporate-culture-icon.svg');
}

.pedm-icon{
  background-image:url('/design/custommg/images/pedm-icon.svg');
}

.vacancies-text,
.culture-text,
.pedm-text{
  font-weight:600;
  font-size:22px;
  color:#fff;
}

.vacancies-link,
.culture-link,
.pedm-link{
  position:relative;
  z-index:2;

  font-weight:600;
  font-size:13px;
  color:#fff;
  text-decoration:none;
}

.banner{
  width:100%;
}

.banner img{
  width:100%;
  height:auto;
  display:block;
  border-radius:10px;
}

.projects-wrapper {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 20px;
  justify-items: center;
  width: 100%;
  padding: 0;
  box-sizing: border-box;
}

.project-block {
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
  min-height: 245px;
  max-width: 380px;
  width: 100%;
  padding: 20px;
  border-radius: 10px;
  background:
    linear-gradient(#e2ebff, #e2ebff) padding-box,
    linear-gradient(90deg, #f26522 0%, #ffde17 50%, #f26522 100%) border-box;
  border: 2px solid transparent;
  box-sizing: border-box;
  color: #03327d;
}

.project-logo {
  width: 56px;
  height: 56px;
  background-size: contain;
  background-repeat: no-repeat;
  background-position: center;
  margin-bottom: 16px;
}

.charity-logo {
  background-image: url('/design/custommg/images/charity-icon.svg');
}

.ecosystem-logo {
  background-image: url('/design/custommg/images/ecosystem-logo.svg');
}

.mostracamp-logo {
  background-image: url('/design/custommg/images/mostrachamp.svg');
}

.project-text {
  font-weight: 600;
  font-size: 20px;
  line-height: 22px;
  margin-bottom: 16px;
  display: flex;
  justify-content: center;
  align-items: center;
  text-align: center;
}

.project-link {
  font-size: 13px;
  text-decoration: none;
  color: #03327d;
}

@media (max-width: 1000px){

  .page-grid{
    grid-template-columns: 1fr;
  }

  .right-column{
    flex-direction: row;
    min-height: 170px;
  }

  .outlook-logo {
    width: 160px;
    height: auto;
    object-fit: cover;
  }

  .notification-block{
    align-items: center;
  }

  .notification-header{
    justify-content: center;
  }

  .notification-button-all {
    margin: 0 20%;
  }

  .date-time-block,
  .outlook-block{
    flex:1;
  }

  .services-block {
    flex-direction: column;
    align-items: center;
  }

  .service-card {
    flex: none;
    width: 100%;
    max-width: 100%;
    min-height: 100px;
    padding: 12px 16px;
  }

  .content-blocks{
    display: flex;
    flex-direction: column;
    flex-wrap: nowrap;
    gap: 16px;
    align-items: stretch;
  }

  .block{
    flex: none;
    width: 100%;
    max-width: 100%;
  }

  .news-card .card-image {
    width: 64px;
    min-height: 72px;
  }

  .card {
    min-height: 72px;
    padding: 10px;
    gap: 4px;
  }

  .card-button{
    padding: 8px 16px;
  }

  .card-title {
    font-size: 13px;
  }

  .event-day {
    font-size: 22px;
  }

  .event-card {
    align-items: center;
  }

  .event-info {
    gap: 4px;
    font-size: 13px;
  }

  .blocks-wrapper{
    gap: 8px;
  }

  .block-name{
    display:flex;
    flex-direction: column;
    justify-content: center;
    align-items:center;
  }

  .vacancies-block,
  .culture-block,
  .pedm-block{
    flex:1 1 calc((100% - 20px)/2);
  }

  .vacancies-text,
  .culture-text,
  .pedm-text{
    font-weight:600;
    font-size:13px;
    color:#fff;
    text-align: center;
  }

  .project-block {
    flex: 1 1 100%;
    max-width: 100%;
    min-height: 160px;
    padding: 16px;
  }

  .project-text {
    font-size: 16px;
    line-height: 20px;
    margin-bottom: 12px;
  }

  .project-logo {
    width: 48px;
    height: 48px;
    margin-bottom: 12px;
  }

}


</style>
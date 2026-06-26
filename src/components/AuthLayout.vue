<template>
    <div class="auth-layout">
        <div class="left-session">
            <div class="content">
                <h2 class="title">心理AI助手</h2>
                <p class="text">每个深夜，每个焦虑的时候，我们都在这里，不必独自承受，让心与心的连接温暖您的每一天</p>
                <div class="robot">
                    <el-image style="width:90px;height:90px" :src="iconurl"></el-image>
                </div>
            </div>
        </div>
        <div class="right-session">
            <router-view></router-view>
        </div>
    </div>
</template>

<script setup>

const iconurl = new URL('../assets/images/robot-fill.png', import.meta.url).href
</script>

<style lang="scss" scoped>
.auth-layout {
    display: flex;
    width: 100%;
    height: 100vh;
    overflow: hidden;

    .left-session {
        flex: 1;
        width: 50%;
        background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        display: flex;
        align-items: center;
        justify-content: center;

        .content {
            text-align: center;
            color: #fff;
            padding: 40px;

            .title {
                font-size: 32px;
                margin-bottom: 20px;
                color: #fff;
            }

            .text {
                font-size: 16px;
                line-height: 1.8;
                margin-bottom: 40px;
                color: rgba(255, 255, 255, 0.9);
            }

            .robot {
                display: flex;
                justify-content: center;
                align-items: center;

                img {
                    width: 90px;
                    height: 90px;
                }
            }
        }
    }

    .right-session {
        flex: 1;
        width: 50%;
        display: flex;
        align-items: center;
        justify-content: center;
        background: #fff;
    }
}
</style>

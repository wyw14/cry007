<script setup lang="ts">const modules = ["反向代理", "可信客户端识别", "令牌桶", "策略热更新和指标审计"]</script>
<template><main><h1>API 限流网关与策略管理平台</h1><ul><li v-for="item in modules" :key="item">{{ item }}</li></ul></main></template>
<style>body{font-family:system-ui;background:#f5f7fb}main{max-width:900px;margin:3rem auto;background:white;padding:2rem;border-radius:16px}</style>

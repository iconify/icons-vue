<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b368kcbks.css';
import '../../css/v/v-4ig6aev.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="b368kcbks"/><path class="v-4ig6aev"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:package-01-duo-stroke" /></template>

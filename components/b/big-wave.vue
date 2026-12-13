<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/goq25_vzm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="goq25_vzm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide:big-wave" /></template>

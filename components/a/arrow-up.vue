<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hj_9hwbwm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hj_9hwbwm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-up" /></template>

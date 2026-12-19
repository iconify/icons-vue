<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hc2xk08sw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hc2xk08sw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-chevron-triangle-up" /></template>

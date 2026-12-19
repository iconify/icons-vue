<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fb5yjhbou.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fb5yjhbou"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chart-pie-5" /></template>

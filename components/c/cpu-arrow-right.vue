<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/saqd5lbao.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="saqd5lbao"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:cpu-arrow-right" /></template>

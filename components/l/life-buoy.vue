<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/adxtn5deq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="adxtn5deq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:life-buoy" /></template>

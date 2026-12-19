<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wqf8wubjt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wqf8wubjt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:refresh-2-ccw" /></template>

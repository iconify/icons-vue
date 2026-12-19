<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zv88p2bbq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zv88p2bbq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shooting-star" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zhkwuv_cs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zhkwuv_cs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:layout-right-bar-3" /></template>

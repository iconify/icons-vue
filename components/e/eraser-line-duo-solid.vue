<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qh9saab-r.css';
import '../../css/b/bfzk8ih3q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qh9saab-r"/><path class="bfzk8ih3q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:eraser-line-duo-solid" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zheo48bbw.css';
import '../../css/w/w0ls_nbuy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zheo48bbw"/><path class="w0ls_nbuy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:crown-winner-king-duo-solid" /></template>

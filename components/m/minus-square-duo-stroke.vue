<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lkfgyab7i.css';
import '../../css/y/yeynieo-m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lkfgyab7i"/><path class="yeynieo-m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:minus-square-duo-stroke" /></template>

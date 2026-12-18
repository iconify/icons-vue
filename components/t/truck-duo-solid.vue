<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/waek4bbtw.css';
import '../../css/x/xby5hj1lu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="waek4bbtw"/><path class="xby5hj1lu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:truck-duo-solid" /></template>

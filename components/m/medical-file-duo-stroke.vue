<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xr9s8gbag.css';
import '../../css/y/yiww8n5na.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xr9s8gbag"/><path class="yiww8n5na"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:medical-file-duo-stroke" /></template>

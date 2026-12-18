<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xh-1wdoen.css';
import '../../css/c/cqqurwxaa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xh-1wdoen"/><path class="cqqurwxaa"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:external-link-square-duo-stroke" /></template>

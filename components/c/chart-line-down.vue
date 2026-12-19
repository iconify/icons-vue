<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g_-es-bee.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g_-es-bee"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chart-line-down" /></template>

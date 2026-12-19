<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qp0ub0bry.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qp0ub0bry"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chart-liquid-2" /></template>

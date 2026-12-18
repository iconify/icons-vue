<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/su_3xab2w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="su_3xab2w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:chart-pie-dollar" /></template>

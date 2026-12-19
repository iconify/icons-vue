<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/k1mgt7yfu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="k1mgt7yfu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chart-donut" /></template>

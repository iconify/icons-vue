<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lhh9dxbtr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lhh9dxbtr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chart-pie-7" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gl0bhcc_q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gl0bhcc_q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chart-gantt-fat-no-axes" /></template>

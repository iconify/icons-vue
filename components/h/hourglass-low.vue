<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xk_3w-b-q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xk_3w-b-q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:hourglass-low" /></template>

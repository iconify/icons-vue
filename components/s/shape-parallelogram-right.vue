<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pi1vf91bm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pi1vf91bm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shape-parallelogram-right" /></template>

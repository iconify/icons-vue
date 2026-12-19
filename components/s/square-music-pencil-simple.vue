<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qd1w1ccjq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qd1w1ccjq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-music-pencil-simple" /></template>

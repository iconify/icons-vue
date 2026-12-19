<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qyqb9lbsq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qyqb9lbsq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:computer-play" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zud-6tbmq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zud-6tbmq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-circle-vert-line" /></template>

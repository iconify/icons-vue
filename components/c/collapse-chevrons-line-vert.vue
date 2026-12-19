<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/frt8l7jxh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="frt8l7jxh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:collapse-chevrons-line-vert" /></template>

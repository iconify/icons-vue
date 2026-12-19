<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/plu8-gb4l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="plu8-gb4l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-element-vert-tr" /></template>

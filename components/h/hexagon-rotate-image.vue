<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z-4-l_agz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z-4-l_agz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:hexagon-rotate-image" /></template>

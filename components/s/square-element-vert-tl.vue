<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q95fkbbce.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q95fkbbce"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-element-vert-tl" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/orru29uyn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="orru29uyn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:hexagon-dashed" /></template>

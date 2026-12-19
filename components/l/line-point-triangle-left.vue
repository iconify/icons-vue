<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m5vd7cbhm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m5vd7cbhm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:line-point-triangle-left" /></template>

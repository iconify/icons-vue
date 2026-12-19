<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/myxf991ym.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="myxf991ym"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-arrow-in-down-left-s" /></template>

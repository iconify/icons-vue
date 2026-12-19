<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/su16p6bsp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="su16p6bsp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-bitcoin" /></template>

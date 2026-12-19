<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/woiwz54wb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="woiwz54wb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:quatrefoil-straight-off" /></template>

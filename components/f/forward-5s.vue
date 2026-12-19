<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wrf4bdcka.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wrf4bdcka"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:forward-5s" /></template>

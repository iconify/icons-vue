<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zpqp8ub3d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zpqp8ub3d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:window-glass" /></template>

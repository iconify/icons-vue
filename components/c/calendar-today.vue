<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dmzovi4qz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dmzovi4qz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:calendar-today" /></template>

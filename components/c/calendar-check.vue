<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/drag2sbbs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="drag2sbbs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:calendar-check" /></template>

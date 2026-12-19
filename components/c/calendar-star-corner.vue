<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e7_xk1b5k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e7_xk1b5k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:calendar-star-corner" /></template>

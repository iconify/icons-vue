<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vwtxy-bwf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vwtxy-bwf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:calendar-tomorrow" /></template>

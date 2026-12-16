<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m1d1t-3hc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m1d1t-3hc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:monitor-check-gloss" /></template>

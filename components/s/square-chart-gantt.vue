<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g6cvde06a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g6cvde06a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-chart-gantt" /></template>

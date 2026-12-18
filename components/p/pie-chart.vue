<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o_5cm8wax.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o_5cm8wax"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:pie-chart" /></template>

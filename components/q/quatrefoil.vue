<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qmxl1okgj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qmxl1okgj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:quatrefoil" /></template>

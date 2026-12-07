<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ol8_plwuk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ol8_plwuk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:carets-from-axis-horizontal" /></template>

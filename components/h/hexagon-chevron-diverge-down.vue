<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uq9jslbjk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uq9jslbjk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:hexagon-chevron-diverge-down" /></template>

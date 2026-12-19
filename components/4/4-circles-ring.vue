<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r2udqvkhw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r2udqvkhw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:4-circles-ring" /></template>

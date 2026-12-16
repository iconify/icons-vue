<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zkc371y5m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zkc371y5m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:mic-2-gloss" /></template>

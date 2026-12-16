<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x6d-m8kxi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wm-k x6d-m8kxi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:rat-gloss" /></template>

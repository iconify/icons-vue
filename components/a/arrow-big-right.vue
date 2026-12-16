<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vwf-bklio.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vwf-bklio"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-bauhaus:arrow-big-right" /></template>

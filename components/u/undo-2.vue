<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r6_ntobas.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r6_ntobas"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:undo-2" /></template>

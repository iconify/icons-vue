<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ow06jrbjc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ow06jrbjc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:text-cursor" /></template>

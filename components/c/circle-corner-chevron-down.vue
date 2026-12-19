<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/igfxkdtnc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="igfxkdtnc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-corner-chevron-down" /></template>

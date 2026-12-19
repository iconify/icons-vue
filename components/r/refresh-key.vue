<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/ropefl7ex.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ropefl7ex"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:refresh-key" /></template>

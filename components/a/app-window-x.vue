<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xaqlc_bwo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xaqlc_bwo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide:app-window-x" /></template>

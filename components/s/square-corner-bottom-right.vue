<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vbmz4_5ve.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vbmz4_5ve"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:square-corner-bottom-right" /></template>

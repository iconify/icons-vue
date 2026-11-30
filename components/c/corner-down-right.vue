<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p4ew0z-2g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p4ew0z-2g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:corner-down-right" /></template>

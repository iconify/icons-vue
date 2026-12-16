<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s2mt10adu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s2mt10adu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:move-diagonal-gloss" /></template>

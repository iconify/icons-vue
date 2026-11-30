<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sdi_boe4k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sdi_boe4k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:xyflow-logo" /></template>

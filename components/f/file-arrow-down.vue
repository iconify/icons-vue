<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/isl0nkb3d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="isl0nkb3d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:file-arrow-down" /></template>

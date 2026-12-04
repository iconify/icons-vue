<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ydl69zaxv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="ydl69zaxv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:sable-matrix-dark" /></template>

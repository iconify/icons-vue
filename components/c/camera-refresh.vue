<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nl13s6b4r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nl13s6b4r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:camera-refresh" /></template>

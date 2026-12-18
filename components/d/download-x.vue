<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wl7yhvb_a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wl7yhvb_a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:download-x" /></template>

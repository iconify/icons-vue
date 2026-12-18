<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f1bd6tb4h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f1bd6tb4h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:bookmark-share" /></template>

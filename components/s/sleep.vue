<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yrf8c-b7z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yrf8c-b7z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:sleep" /></template>

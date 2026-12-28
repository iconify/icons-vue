<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xl32ztict.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xl32ztict"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:square-text-align-bottom-left" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w3236ussi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w3236ussi wm-k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:keyboard-off-gloss" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c73sc9fpf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c73sc9fpf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:scan-qr-code-gloss" /></template>

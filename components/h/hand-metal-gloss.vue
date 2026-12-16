<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oce7a78sg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="oce7a78sg wm-k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:hand-metal-gloss" /></template>

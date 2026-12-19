<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/luk46vbpd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="luk46vbpd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-ellipse-vert-line" /></template>

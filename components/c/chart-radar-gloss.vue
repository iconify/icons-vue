<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/og74jzb3n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="og74jzb3n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:chart-radar-gloss" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n4fqk_b6o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n4fqk_b6o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:chart-histogram-gloss" /></template>

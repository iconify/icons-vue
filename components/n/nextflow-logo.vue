<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xgr40k-0q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xgr40k-0q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:nextflow-logo" /></template>

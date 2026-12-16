<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qc_mfwb1w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="qc_mfwb1w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:neutral-face-in-circle-outline" /></template>

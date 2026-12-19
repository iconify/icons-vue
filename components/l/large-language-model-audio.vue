<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n9r_1_bed.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n9r_1_bed"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:large-language-model-audio" /></template>

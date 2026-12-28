<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kglrpbbgs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kglrpbbgs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:square-dashed" /></template>

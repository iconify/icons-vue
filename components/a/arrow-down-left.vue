<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l_bv05b-l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l_bv05b-l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:arrow-down-left" /></template>

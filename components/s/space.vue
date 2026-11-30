<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l_mfnq39p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l_mfnq39p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:space" /></template>

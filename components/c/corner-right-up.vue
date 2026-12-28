<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rtor1cc2w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rtor1cc2w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:corner-right-up" /></template>

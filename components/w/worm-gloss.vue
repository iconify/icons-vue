<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z3bn3yf1z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wm-k z3bn3yf1z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:worm-gloss" /></template>

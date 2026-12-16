<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/ware4nbvx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ware4nbvx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:watermelon-gloss" /></template>

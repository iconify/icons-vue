<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s9l779bhj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s9l779bhj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:castle-gloss" /></template>

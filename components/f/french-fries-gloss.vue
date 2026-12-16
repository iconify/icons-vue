<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fnb91kb7g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fnb91kb7g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:french-fries-gloss" /></template>

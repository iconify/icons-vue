<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/osgljgmss.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="osgljgmss"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:peach-gloss" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dth7c-p0f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dth7c-p0f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:lungs-gloss" /></template>

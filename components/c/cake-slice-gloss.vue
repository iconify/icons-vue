<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g3d8azb4x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g3d8azb4x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:cake-slice-gloss" /></template>

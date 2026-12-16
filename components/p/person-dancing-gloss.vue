<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nxlk8bmfc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nxlk8bmfc wm-k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:person-dancing-gloss" /></template>

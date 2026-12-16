<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dx2-mibza.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dx2-mibza"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:screen-share-off-gloss" /></template>

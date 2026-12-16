<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xyeo0zbmv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xyeo0zbmv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:file-symlink-gloss" /></template>

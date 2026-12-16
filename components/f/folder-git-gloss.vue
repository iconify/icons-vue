<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bm0qgse3g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bm0qgse3g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:folder-git-gloss" /></template>

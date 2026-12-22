<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d3fze5_8m.css';
import '../../css/j/jaav0sbqu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="d3fze5_8m"/><path class="jaav0sbqu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:clipboard-paste-filled" /></template>

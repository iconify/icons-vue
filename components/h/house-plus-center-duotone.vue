<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/u/u9wh36b8p.css';
import '../../css/f/fleaembio.css';
import '../../css/b/byr-srd4f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="u9wh36b8p"/><path class="fleaembio"/><path class="byr-srd4f"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:house-plus-center-duotone" /></template>

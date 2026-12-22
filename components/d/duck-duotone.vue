<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/r/r7fbe7bww.css';
import '../../css/a/ajmnmebly.css';
import '../../css/p/pmkmrxbex.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="r7fbe7bww"/><path class="ajmnmebly"/><path class="pmkmrxbex"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:duck-duotone" /></template>

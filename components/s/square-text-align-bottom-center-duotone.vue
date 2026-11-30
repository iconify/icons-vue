<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/k/kw5asmg6l.css';
import '../../css/s/s6te4phsj.css';
import '../../css/u/ud-c6jm2s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="kw5asmg6l"/><path class="s6te4phsj"/><path class="ud-c6jm2s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:square-text-align-bottom-center-duotone" /></template>

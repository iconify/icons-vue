<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/b/bsldfolwb.css';
import '../../css/m/mlljlwbaw.css';
import '../../css/w/w-_wbdblr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="bsldfolwb"/><path class="mlljlwbaw"/><path clip-rule="evenodd" class="w-_wbdblr"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:card-sim-duotone" /></template>

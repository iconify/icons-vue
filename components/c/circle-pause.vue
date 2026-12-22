<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/f/fxyn1lntg.css';
import '../../css/p/pqeawkb4w.css';
import '../../css/v/v-jx8vi_s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="fxyn1lntg"/><path transform="matrix(.5 0 0 .5 6 6)" class="pqeawkb4w"/><path transform="matrix(.5 0 0 .5 6 6)" class="v-jx8vi_s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:circle-pause" /></template>

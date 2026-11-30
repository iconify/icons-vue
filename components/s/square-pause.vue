<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/e/eozz8yb6f.css';
import '../../css/p/pf6geuozi.css';
import '../../css/r/rcuvcnb_t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="eozz8yb6f"/><path transform="matrix(.5 0 0 .5 6 6)" class="pf6geuozi"/><path transform="matrix(.5 0 0 .5 6 6)" class="rcuvcnb_t"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:square-pause" /></template>

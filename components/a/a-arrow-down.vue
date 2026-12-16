<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sv7ay2bxn.css';
import '../../css/q/q3enxi26r.css';
import '../../css/a/a601jwkvg.css';
import '../../css/c/c-dsr8byf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="sv7ay2bxn"><path class="q3enxi26r wm-shadow"/><path class="a601jwkvg wm-shadow"/><path class="c-dsr8byf"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-brutal:a-arrow-down" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/hwnyug1tx.css';
import '../../css/e/ezsorxwvo.css';
import '../../css/r/rus8x7bib.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="hwnyug1tx"/><path class="ezsorxwvo"/><path class="rus8x7bib"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:document-like-broken" /></template>

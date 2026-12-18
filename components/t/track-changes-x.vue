<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/b/badi6cbxt.css';
import '../../css/d/dmfwd0vcz.css';
import '../../css/r/rzpg6dbgo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="badi6cbxt"/><path class="dmfwd0vcz"/><line x1="9.25" x2="11.25" y1="12.75" y2="14.75"/><path class="rzpg6dbgo"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:track-changes-x" /></template>

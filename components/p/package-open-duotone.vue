<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/p/pwu3ikbcy.css';
import '../../css/l/lowaa29tb.css';
import '../../css/g/g8np40cdm.css';
import '../../css/g/g6i-kkbvy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="pwu3ikbcy"/><path class="lowaa29tb"/><path class="g8np40cdm"/><path class="pwu3ikbcy"/><path class="g6i-kkbvy"/><path class="lowaa29tb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:package-open-duotone" /></template>

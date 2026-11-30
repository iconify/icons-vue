<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/s/s9bo3f1fw.css';
import '../../css/q/q3srlnbfr.css';
import '../../css/m/m6bwtccfj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="s9bo3f1fw"/><path class="q3srlnbfr"/><path class="m6bwtccfj"/><path class="s9bo3f1fw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:lamp-ceiling-duotone" /></template>

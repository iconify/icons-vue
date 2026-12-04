<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g83v6qa_e.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/x/x9fm2pb3j.css';
import '../../css/j/ju867_caf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g83v6qa_e secondary"/><g class="dt0cm9dhy primary"><path class="x9fm2pb3j"/><path class="ju867_caf"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:outlet-type-a-duo" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/s/sq0qj-baa.css';
import '../../css/m/mp_dgxbot.css';
import '../../css/z/z09_jkr6y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="sq0qj-baa"/><path class="mp_dgxbot"/><path class="z09_jkr6y"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:user-remove-bulk" /></template>

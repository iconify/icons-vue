<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m1be_5t2l.css';
import '../../css/s/sb6mvwbeu.css';
import '../../css/c/cywk83mth.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="m1be_5t2l"/><path class="sb6mvwbeu"/><path class="cywk83mth"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:cz-1x1" /></template>

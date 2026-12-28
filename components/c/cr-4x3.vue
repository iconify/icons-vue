<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lppcq15os.css';
import '../../css/x/x1uj7nbcg.css';
import '../../css/q/q3dy1vivt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":640,"height":480};
const content = `<path class="lppcq15os"/><path class="x1uj7nbcg"/><path class="q3dy1vivt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:cr-4x3" /></template>

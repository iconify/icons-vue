<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d2kvgvbvc.css';
import '../../css/v/vnmts-bar.css';
import '../../css/k/kmu6vebbo.css';
import '../../css/v/viarzs5ea.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":640,"height":480};
const content = `<g class="d2kvgvbvc"><path class="vnmts-bar"/><path class="kmu6vebbo"/><path class="viarzs5ea"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:ga-4x3" /></template>

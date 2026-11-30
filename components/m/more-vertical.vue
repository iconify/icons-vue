<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/c/cxjf4bc6z.css';
import '../../css/b/bv5jne_7b.css';
import '../../css/d/d57kqzbic.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="cxjf4bc6z"/><path class="bv5jne_7b"/><path class="d57kqzbic"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:more-vertical" /></template>

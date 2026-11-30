<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/k/kj7yn7brs.css';
import '../../css/h/he7cpnbxn.css';
import '../../css/b/b_6ez9u7f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="kj7yn7brs"/><path class="he7cpnbxn"/><path class="b_6ez9u7f"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:arrow-left-from-line" /></template>

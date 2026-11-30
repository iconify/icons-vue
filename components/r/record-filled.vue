<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/m/ms-wgzb1t.css';
import '../../css/d/dl__uubfj.css';
import '../../css/o/o_13kdmbd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ms-wgzb1t"/><path class="dl__uubfj"/><path class="o_13kdmbd"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:record-filled" /></template>

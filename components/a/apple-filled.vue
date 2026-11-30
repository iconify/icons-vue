<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/p/pf69p7bgo.css';
import '../../css/i/ihr-8rz9p.css';
import '../../css/w/wj1sciq_w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="pf69p7bgo"/><path class="ihr-8rz9p"/><path class="wj1sciq_w"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:apple-filled" /></template>

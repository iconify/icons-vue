<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/m/mdr0wco5b.css';
import '../../css/p/ptjgtotsi.css';
import '../../css/y/ylqmgynvb.css';
import '../../css/o/oynqodxrd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="mdr0wco5b"/><path class="ptjgtotsi wm-a"/><circle class="ylqmgynvb"/><path class="oynqodxrd wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:bird" /></template>

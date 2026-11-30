<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/c/c_2cr6bbe.css';
import '../../css/m/mmi20qblv.css';
import '../../css/o/oli8glbxe.css';
import '../../css/z/zpzcqdqhp.css';
import '../../css/h/h0olanbwb.css';
import '../../css/v/vy2fgy-hu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="c_2cr6bbe"/><path class="mmi20qblv"/><path class="oli8glbxe"/><path class="zpzcqdqhp"/><path class="h0olanbwb"/><path class="vy2fgy-hu"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:share-duotone" /></template>

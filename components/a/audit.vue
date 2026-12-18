<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/z/z_g145ynf.css';
import '../../css/q/qypz-tb5h.css';
import '../../css/u/uresj77hs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="z_g145ynf"/><line x1="7" x2="13" y1="7" y2="7"/><line x1="7" x2="10" y1="10.5" y2="10.5"/><circle class="qypz-tb5h"/><line x1="18.25" x2="20.75" y1="18.25" y2="20.75"/><path class="uresj77hs"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:audit" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/t/tydhg6btz.css';
import '../../css/o/o3pkuswyb.css';
import '../../css/n/nfws9pbjd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="tydhg6btz"/><line x1="7" x2="17" y1="9.5" y2="9.5"/><line x1="12" x2="12" y1="3.5" y2="5.75"/><path class="o3pkuswyb"/><circle class="nfws9pbjd"/><line x1="5.5" x2="18.5" y1="20.5" y2="20.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:fire-hydrant" /></template>

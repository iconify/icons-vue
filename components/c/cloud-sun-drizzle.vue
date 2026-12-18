<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/b/b7cmv874r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="b7cmv874r"/><line x1="5.07" x2="4.36" y1="11.43" y2="12.14"/><line x1="3.75" x2="2.75" y1="8.25" y2="8.25"/><line x1="5.07" x2="4.36" y1="5.07" y2="4.36"/><line x1="8.25" x2="8.25" y1="3.75" y2="2.75"/><line x1="11.43" x2="12.14" y1="5.07" y2="4.36"/><line x1="12.5" x2="12" y1="18" y2="19.5"/><line x1="16.5" x2="16" y1="18" y2="19.5"/><line x1="20.5" x2="20" y1="18" y2="19.5"/><line x1="14.5" x2="14.08" y1="20.25" y2="21.5"/><line x1="18.5" x2="18.08" y1="20.25" y2="21.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:cloud-sun-drizzle" /></template>

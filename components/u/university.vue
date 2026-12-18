<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/r9rijhyku.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="r9rijhyku"/><line x1="4" x2="20" y1="13" y2="13"/><line x1="6" x2="6" y1="13" y2="18.5"/><line x1="10" x2="10" y1="13" y2="18.5"/><line x1="14" x2="14" y1="13" y2="18.5"/><line x1="18" x2="18" y1="13" y2="18.5"/><line x1="3" x2="21" y1="20.75" y2="20.75"/><line x1="17.5" x2="17.5" y1="8.5" y2="10.75"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:university" /></template>

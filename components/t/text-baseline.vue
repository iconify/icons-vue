<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/z/zpvv_dbeh.css';
import '../../css/g/g83vgmbmg.css';
import '../../css/u/unatfhw4i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="zpvv_dbeh"/><line x1="5.25" x2="10.75" y1="12" y2="12"/><circle class="g83vgmbmg"/><path class="unatfhw4i"/><line x1="3.25" x2="20.75" y1="16.5" y2="16.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:text-baseline" /></template>

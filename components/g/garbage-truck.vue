<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/l4pl-5bme.css';
import '../../css/a/a5ka7xbbt.css';
import '../../css/v/vzyywyb7q.css';
import '../../css/o/ozg21jbka.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="l4pl-5bme"/><line x1="9" x2="14" y1="16.5" y2="16.5"/><circle class="a5ka7xbbt"/><circle class="vzyywyb7q"/><line x1="7.25" x2="11.25" y1="7.75" y2="7.75"/><path class="ozg21jbka"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:garbage-truck" /></template>

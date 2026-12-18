<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/c/ckdeowbwc.css';
import '../../css/b/by3f89o9l.css';
import '../../css/o/ojb8lqb3b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="ckdeowbwc"/><line x1="12" x2="13.5" y1="6" y2="4.5"/><path class="by3f89o9l"/><rect class="ojb8lqb3b"/><line x1="9" x2="9" y1="13.25" y2="21"/><line x1="15" x2="15" y1="13.25" y2="21"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:luggage-scale" /></template>

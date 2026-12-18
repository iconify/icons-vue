<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/lk48-olyu.css';
import '../../css/d/d-stlkbyz.css';
import '../../css/b/bbiaprpwj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="lk48-olyu"/><path class="d-stlkbyz"/><line x1="3.5" x2="3.5" y1="16.5" y2="20.5"/><line x1="20.5" x2="20.5" y1="16.5" y2="20.5"/><line x1="6" x2="18" y1="18.5" y2="18.5"/><path class="bbiaprpwj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:duration" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/k/kdh5ezb-a.css';
import '../../css/o/ons53cb4g.css';
import '../../css/e/ez-0vibuq.css';
import '../../css/h/hzts-rb0q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="kdh5ezb-a"/><circle class="ons53cb4g"/><circle class="ez-0vibuq"/><circle class="hzts-rb0q"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:banknote" /></template>

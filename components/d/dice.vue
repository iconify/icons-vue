<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/y/y-xl62bvr.css';
import '../../css/l/l5goj9tdn.css';
import '../../css/a/a-e-e4qem.css';
import '../../css/k/k5cuun4bu.css';
import '../../css/d/dlb0v1bxj.css';
import '../../css/j/j745dbb_f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="y-xl62bvr"/><circle class="l5goj9tdn"/><circle class="a-e-e4qem"/><circle class="k5cuun4bu"/><circle class="dlb0v1bxj"/><circle class="j745dbb_f"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:dice" /></template>

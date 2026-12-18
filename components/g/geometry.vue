<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/w/wutr2d8zx.css';
import '../../css/e/euy4dlb2u.css';
import '../../css/z/z9l0qbgpj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="wutr2d8zx"/><circle class="euy4dlb2u"/><rect class="z9l0qbgpj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:geometry" /></template>

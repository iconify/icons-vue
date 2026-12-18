<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/p/pp1jh9bup.css';
import '../../css/x/x2ao_gwjw.css';
import '../../css/d/d8uyrg-qy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="pp1jh9bup"/><rect class="x2ao_gwjw"/><path class="d8uyrg-qy"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:picture-frame" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/f4w-7hbpj.css';
import '../../css/z/z-l10bb-g.css';
import '../../css/n/nrd986bia.css';
import '../../css/y/yov_cfbbo.css';
import '../../css/u/u1vazhbdh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="f4w-7hbpj"/><line x1="6.75" x2="6.75" y1="3" y2="5.75"/><circle class="z-l10bb-g"/><line x1="17" x2="17" y1="15.75" y2="18.25"/><path class="nrd986bia"/><path class="yov_cfbbo"/><path class="u1vazhbdh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:trade" /></template>

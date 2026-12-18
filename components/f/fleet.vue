<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/c/cjxpa0bih.css';
import '../../css/b/bhu_2o7sz.css';
import '../../css/b/bp5th0_-t.css';
import '../../css/y/y4krdv2_h.css';
import '../../css/f/fjnrco94p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="cjxpa0bih"/><circle class="bhu_2o7sz"/><path class="bp5th0_-t"/><line x1="7.5" x2="13" y1="18.5" y2="18.5"/><circle class="y4krdv2_h"/><circle class="fjnrco94p"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:fleet" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/t/tnfiujkpj.css';
import '../../css/l/lldm9p3-m.css';
import '../../css/s/sg8kxys6c.css';
import '../../css/m/mmm3imb2l.css';
import '../../css/j/jfdnaug-c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="tnfiujkpj"/><path class="lldm9p3-m"/><circle class="sg8kxys6c"/><circle class="mmm3imb2l"/><path class="jfdnaug-c"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:dog" /></template>

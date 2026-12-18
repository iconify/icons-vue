<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/z/znao9qblf.css';
import '../../css/e/ec_xsy4gs.css';
import '../../css/b/bf9hqaclw.css';
import '../../css/e/exdp2xbfq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="znao9qblf"/><line x1="9" x2="15" y1="18" y2="18"/><circle class="ec_xsy4gs"/><circle class="bf9hqaclw"/><line x1="5.5" x2="18" y1="12.5" y2="12.5"/><line x1="11.5" x2="11.5" y1="8" y2="12.5"/><path class="exdp2xbfq"/><line x1="11.25" x2="11.25" y1="2.75" y2="3.5"/><line x1="7.75" x2="7" y1="4.5" y2="3.75"/><line x1="14.75" x2="15.5" y1="4.5" y2="3.75"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:police-car" /></template>

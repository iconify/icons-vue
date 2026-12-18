<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/p/p8ax-vapv.css';
import '../../css/g/gv72q41jc.css';
import '../../css/v/vr0qxbbvf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="p8ax-vapv"/><circle class="gv72q41jc"/><path class="vr0qxbbvf"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:red-eye" /></template>

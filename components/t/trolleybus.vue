<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/v/v_johsa9t.css';
import '../../css/g/gt8rbjk4z.css';
import '../../css/k/kvmvrrbqv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="v_johsa9t"/><line x1="8.75" x2="15.25" y1="17" y2="17"/><circle class="gt8rbjk4z"/><circle class="kvmvrrbqv"/><line x1="3" x2="21" y1="13.25" y2="13.25"/><line x1="2.75" x2="21.25" y1="3.5" y2="3.5"/><line x1="8" x2="14.5" y1="9.5" y2="3.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:trolleybus" /></template>

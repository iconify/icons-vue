<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/s/st5fz1hyq.css';
import '../../css/q/q0jc8obxd.css';
import '../../css/o/o26qfqbho.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="st5fz1hyq"/><circle class="q0jc8obxd"/><circle class="o26qfqbho"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:cart" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/c/cw36_6mco.css';
import '../../css/u/ujw7okbkd.css';
import '../../css/x/xxqnyfbjp.css';
import '../../css/b/bt7p5zbzt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="cw36_6mco"/><circle class="ujw7okbkd"/><circle class="xxqnyfbjp"/><circle class="bt7p5zbzt"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:chart-bubble" /></template>

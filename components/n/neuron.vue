<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/c/ct-hx0bqz.css';
import '../../css/l/l9gr05bcl.css';
import '../../css/g/g_ft5vbie.css';
import '../../css/b/bmyrl84rk.css';
import '../../css/i/io5oyfbdg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="ct-hx0bqz"/><circle class="l9gr05bcl"/><path class="g_ft5vbie"/><circle class="bmyrl84rk"/><circle class="io5oyfbdg"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:neuron" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/j/jl6z83j5x.css';
import '../../css/f/fxwrtzuep.css';
import '../../css/j/jbhgsbesg.css';
import '../../css/l/lz-8-nj8v.css';
import '../../css/b/bjx_ambbj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="jl6z83j5x"/><path class="fxwrtzuep"/><path class="jbhgsbesg"/><path class="lz-8-nj8v"/><path class="bjx_ambbj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:sort-a-z" /></template>

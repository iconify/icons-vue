<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/j/jl6z83j5x.css';
import '../../css/f/fxwrtzuep.css';
import '../../css/b/bewc4obpi.css';
import '../../css/p/pe_oa_bbr.css';
import '../../css/v/vpzi2_bkn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="jl6z83j5x"/><path class="fxwrtzuep"/><path class="bewc4obpi"/><path class="pe_oa_bbr"/><path class="vpzi2_bkn"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:sort-numbers-duotone" /></template>

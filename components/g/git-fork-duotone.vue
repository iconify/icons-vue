<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/f/fc5dx3bod.css';
import '../../css/z/z1_2f3d9v.css';
import '../../css/c/cz86owbqn.css';
import '../../css/m/m-cq36plb.css';
import '../../css/r/rrzohjbez.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="fc5dx3bod"/><path class="z1_2f3d9v"/><path class="cz86owbqn"/><path class="m-cq36plb"/><path class="rrzohjbez"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:git-fork-duotone" /></template>

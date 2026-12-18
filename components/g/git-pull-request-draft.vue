<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/f2hyaab2l.css';
import '../../css/i/iaji0abaq.css';
import '../../css/m/mhcz3692u.css';
import '../../css/c/cabb2rbgp.css';
import '../../css/m/m2mu8kt0n.css';
import '../../css/u/u5xg6ijaw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="f2hyaab2l"/><circle class="iaji0abaq"/><circle class="mhcz3692u"/><line x1="6.5" x2="6.5" y1="7.75" y2="16.25"/><circle class="cabb2rbgp"/><circle class="m2mu8kt0n"/><circle class="u5xg6ijaw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:git-pull-request-draft" /></template>

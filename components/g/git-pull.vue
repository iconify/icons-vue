<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/f2hyaab2l.css';
import '../../css/i/iaji0abaq.css';
import '../../css/m/mhcz3692u.css';
import '../../css/y/ys0dnibko.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="f2hyaab2l"/><circle class="iaji0abaq"/><line x1="6.5" x2="6.5" y1="7.75" y2="16.25"/><circle class="mhcz3692u"/><line x1="17.5" x2="17.5" y1="3.25" y2="13.5"/><path class="ys0dnibko"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:git-pull" /></template>

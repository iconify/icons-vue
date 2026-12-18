<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/v/vsk9uz8lw.css';
import '../../css/e/ery33ablr.css';
import '../../css/p/p3vlh0i5k.css';
import '../../css/b/b6_-ghbuj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="vsk9uz8lw"/><path class="ery33ablr"/><circle class="p3vlh0i5k"/><circle class="b6_-ghbuj"/><line x1="9.5" x2="14.5" y1="15.5" y2="15.5"/><line x1="9.5" x2="14.5" y1="18" y2="18"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:jukebox" /></template>

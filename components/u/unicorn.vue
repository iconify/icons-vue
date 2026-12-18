<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/u-kfg9muy.css';
import '../../css/r/r3m8dta_z.css';
import '../../css/f/fyhrnbgdw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="u-kfg9muy"/><path class="r3m8dta_z"/><circle class="fyhrnbgdw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:unicorn" /></template>

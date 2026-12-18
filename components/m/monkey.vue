<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/f_362pbxn.css';
import '../../css/t/t_xq5lbin.css';
import '../../css/e/e5gyttb1a.css';
import '../../css/u/uk7jj4bdp.css';
import '../../css/l/lru78wbkb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="f_362pbxn"/><path class="t_xq5lbin"/><circle class="e5gyttb1a"/><circle class="uk7jj4bdp"/><path class="lru78wbkb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:monkey" /></template>

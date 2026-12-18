<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/n/nle5sdbwf.css';
import '../../css/p/pm72gg10y.css';
import '../../css/y/y-md64m4m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="nle5sdbwf"/><path class="pm72gg10y"/><circle class="y-md64m4m"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:table-tennis" /></template>

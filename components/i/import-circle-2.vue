<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/hlv0crvyh.css';
import '../../css/t/tgy0iq4iw.css';
import '../../css/o/oab5dowjy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="hlv0crvyh"/><path class="tgy0iq4iw"/><path class="oab5dowjy"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:import-circle-2" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/ungkwibod.css';
import '../../css/g/g18m7um0o.css';
import '../../css/g/gte_chbla.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="ungkwibod"/><circle class="g18m7um0o"/><path class="gte_chbla"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:packing-tape" /></template>

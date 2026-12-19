<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/mhj7r0b7f.css';
import '../../css/w/wchhn9ojm.css';
import '../../css/k/km2oxtbjm.css';
import '../../css/o/om4lnzbpu.css';
import '../../css/o/oth6djvqp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="mhj7r0b7f"/><path class="wchhn9ojm"/><path class="km2oxtbjm"/><path class="om4lnzbpu"/><path class="oth6djvqp"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:check-broken" /></template>

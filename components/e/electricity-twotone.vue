<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/gouorhbpk.css';
import '../../css/s/sjnf2lbzb.css';
import '../../css/k/k0ahquc6m.css';
import '../../css/f/ftebvotus.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="gouorhbpk"/><path class="sjnf2lbzb"/><path class="k0ahquc6m"/><path class="ftebvotus"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:electricity-twotone" /></template>

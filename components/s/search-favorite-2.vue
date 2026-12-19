<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/k/k0_u3wkgb.css';
import '../../css/g/gj5j6cbpo.css';
import '../../css/k/kday3ubtm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="k0_u3wkgb"/><path class="gj5j6cbpo"/><path class="kday3ubtm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:search-favorite-2" /></template>

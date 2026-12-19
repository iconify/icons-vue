<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j7fmnlb4r.css';
import '../../css/r/r9da3qbvt.css';
import '../../css/z/z3393ccni.css';
import '../../css/z/zzf002bix.css';
import '../../css/m/mao-okdyv.css';
import '../../css/g/gqmipd94t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="r9da3qbvt"/><path class="z3393ccni"/><path class="zzf002bix"/><path class="mao-okdyv"/><path class="gqmipd94t"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:message-add-twotone" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/d/dpgj43pgm.css';
import '../../css/b/bv0a3_a2t.css';
import '../../css/x/xltv5l6oc.css';
import '../../css/a/arfq5cg_l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="dpgj43pgm"/><path class="bv0a3_a2t"/><path class="xltv5l6oc"/><path class="arfq5cg_l"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:profile-2user-twotone" /></template>

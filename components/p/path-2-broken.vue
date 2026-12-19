<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/iy0cyac9x.css';
import '../../css/x/xlm__27-b.css';
import '../../css/p/pb09u_b5h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="iy0cyac9x"/><path class="xlm__27-b"/><path class="pb09u_b5h"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:path-2-broken" /></template>

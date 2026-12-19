<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/q/qx1u7lcno.css';
import '../../css/s/sch-0lb-w.css';
import '../../css/z/zxx0megje.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="qx1u7lcno"/><path class="sch-0lb-w"/><path class="zxx0megje"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:search-zoom-out-2-twotone" /></template>

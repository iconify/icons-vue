<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/t/tbvrnsb2f.css';
import '../../css/z/zcg6b8__p.css';
import '../../css/j/jfqlykbcn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="tbvrnsb2f"/><path class="zcg6b8__p"/><path class="jfqlykbcn"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:like-broken" /></template>

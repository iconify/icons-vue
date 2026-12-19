<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/c/cbt_tpbtn.css';
import '../../css/g/gzul9vo4u.css';
import '../../css/f/fqq-bf3jy.css';
import '../../css/u/uhylgybmb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="cbt_tpbtn"/><path class="gzul9vo4u"/><path class="fqq-bf3jy"/><path class="uhylgybmb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:nebulas-nas-broken" /></template>

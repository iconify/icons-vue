<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/z/zcozpl5td.css';
import '../../css/k/kdb4z6b9l.css';
import '../../css/t/tpwp8ag3k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="zcozpl5td"/><path class="kdb4z6b9l"/><path class="tpwp8ag3k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:layer-broken" /></template>
